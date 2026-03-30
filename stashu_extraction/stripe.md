# Stripe Integration & Stashu Adaptation

This document details how to migrate the payment infrastructure of Stashu—currently built on the Lightning Network and Cashu ecash—over to Stripe for your `license-server` and `license-server-dashboard` platform. It also provides an overview of how the original Lightning Network integration worked.

## Part 1: How Stashu's Lightning Network Integration Worked

Stashu used a system of **Cashu (ecash)** and the **Lightning Network**. This system was "trust-minimized" but not entirely trustless (the server still held the tokens in escrow).

### The "Mint"
Cashu relies on a "Mint" (like `mint.minibits.cash/Bitcoin`), an external service that issues cryptographically blinded tokens (ecash) backed by Bitcoin on the Lightning Network.

### The Buyer Flow (Paying with Lightning)
1. **Quote Generation:** When a buyer clicked "Buy", the Stashu server (`server/src/routes/pay.ts`) asked the Mint for a "quote" for the stash's price in satoshis.
2. **Invoice:** The Mint returned a Lightning invoice (BOLT11 format) and a `quoteId`.
3. **Polling:** The client polled the Stashu server to check if the `quoteId` was paid (`checkPaymentStatus`).
4. **Minting:** Once the buyer paid the invoice with their Lightning wallet, the Stashu server instructed the Mint to issue new Cashu tokens (`mintAfterPayment`) representing the paid amount.

### The Escrow (Server Storage)
The Stashu server essentially functioned as an escrow agent.
1. The server swapped the newly minted tokens for fresh tokens to ensure they were valid and hadn't been double-spent (`verifyAndSwapToken`).
2. The server saved these tokens in the database, encrypted, associated with the seller's pubkey.

### The Seller Flow (Withdrawing to Lightning)
When a seller wanted to withdraw their earnings:
1. They provided their own Lightning invoice to the Stashu server.
2. The Stashu server "melted" the stored Cashu tokens (`meltWithRecovery`).
3. Melting means the server sent the ecash tokens back to the Mint, and instructed the Mint to pay the seller's Lightning invoice.
4. If successful, the tokens were destroyed, and the seller received Bitcoin in their wallet.

## Part 2: Migrating to Stripe

To replace this complex cryptographic escrow system with Stripe, you need to manage the distribution of documents and the payment split between you (the platform) and the client (the seller). You can achieve this without creating a complex new infrastructure by leveraging **Stripe Connect** and **Stripe Checkout**.

### Stripe Connect (Managing Seller Accounts)

Stripe Connect is designed precisely for multi-party marketplaces where a platform facilitates a transaction between a buyer and a seller, and takes a cut.

You will need to use **Stripe Connect Express** or **Custom** accounts. This allows sellers to onboard to Stripe via your dashboard, link their bank accounts, and receive automatic payouts.

1. **Onboarding (Dashboard):** In your Alpine.js/HTMX dashboard, provide a button: "Connect with Stripe".
2. **OAuth/Account Link:** This redirects the seller to Stripe's hosted onboarding flow.
3. **Linked Account ID:** Once completed, Stripe returns the seller to your application with their `stripe_account_id` (e.g., `acct_12345`). You must store this ID in your `users` or `sellers` table.

### Stripe Checkout (Managing Payments & Splits)

Instead of dealing with Cashu mint quotes, you will use Stripe Checkout Sessions. This is the simplest way to handle the buyer's payment flow securely.

When a buyer clicks "Buy Document" on a stash:

1. **Create Checkout Session:** Your server (`POST /api/checkout`) creates a Stripe Checkout Session.

```javascript
// Example Server Code (Node.js/Stripe SDK)
const session = await stripe.checkout.sessions.create({
  payment_method_types: ['card'],
  line_items: [{
    price_data: {
      currency: 'usd',
      product_data: {
        name: stash.title, // 'My Awesome Document'
        description: stash.description,
      },
      unit_amount: stash.price_cents, // e.g., 500 for $5.00
    },
    quantity: 1,
  }],
  mode: 'payment',
  success_url: `https://yourdomain.com/unlock?session_id={CHECKOUT_SESSION_ID}`,
  cancel_url: `https://yourdomain.com/stash/${stash.id}`,

  // THIS IS THE CRITICAL PART FOR ROUTING FUNDS
  payment_intent_data: {
    application_fee_amount: calculateYourPlatformFee(stash.price_cents), // Your percentage (e.g., 50 cents)
    transfer_data: {
      destination: seller.stripe_account_id, // The seller's connected account ID
    },
  },

  // Metadata helps you fulfill the order later
  metadata: {
    stash_id: stash.id,
  }
});

// Return the session URL to the frontend to redirect the user
return session.url;
```

**Why this is powerful:** Stripe automatically handles the math. The buyer pays $5.00. Stripe takes its processing fee (~2.9% + 30c). Stripe automatically routes your `application_fee_amount` (e.g., $0.50) to your platform's main Stripe account. Stripe automatically routes the remainder directly to the seller's connected account. You don't have to manage an escrow database or manually trigger payouts.

### Managing Document Distribution (Webhooks & Fulfillment)

In Stashu, unlocking the document relied on a "claim token" generated after a successful Lightning payment. With Stripe, you use Webhooks to reliably generate this token.

1. **The Webhook Endpoint:** Create an endpoint on your server (e.g., `POST /api/webhooks/stripe`) that listens for the `checkout.session.completed` event from Stripe.

```javascript
// Example Webhook Logic
app.post('/api/webhooks/stripe', bodyParser.raw({type: 'application/json'}), async (req, res) => {
  const event = constructStripeEvent(req.body, req.headers['stripe-signature'], STRIPE_WEBHOOK_SECRET);

  if (event.type === 'checkout.session.completed') {
    const session = event.data.object;
    const stashId = session.metadata.stash_id;
    const buyerEmail = session.customer_details.email; // Stripe collects this

    // 1. Generate a secure, one-time "claim token" (like Stashu's implementation)
    const claimToken = generateSecureToken();

    // 2. Save the payment to the database
    db.execute(`
      INSERT INTO payments (stash_id, buyer_email, stripe_session_id, claim_token, status)
      VALUES (?, ?, ?, ?, 'PAID')
    `, [stashId, buyerEmail, session.id, claimToken]);

    // 3. (Optional) Email the token to the buyer
    // sendEmail(buyerEmail, `Your unlock link: https://yourdomain.com/unlock/${stashId}?token=${claimToken}`);
  }

  res.json({received: true});
});
```

2. **The Unlock Page (Alpine.js):**
   - The buyer is redirected to `success_url: /unlock?session_id=...` after paying.
   - The Alpine.js component on this page pings your server: `GET /api/claim?session_id=...`
   - Your server checks the database. If the webhook has processed the payment, it returns the `claim_token`.
   - The client then uses the `claim_token` to call `POST /api/unlock` (exactly like Stashu's `server/src/routes/unlock.ts`), which returns the decrypted `secretKey` and the pre-signed S3 download URL (`blobUrl`).
   - Alpine.js decrypts the file and initiates the download.

### Summary of Differences

*   **Trust:** Stashu V1 held funds in escrow. Stripe Connect removes the escrow burden entirely; funds flow directly to the seller via Stripe.
*   **Payouts:** Stashu required sellers to manually request withdrawals. Stripe Connect handles payouts automatically to the seller's bank account.
*   **Fees:** Stashu had near-zero fees (Lightning routing). Stripe will charge standard credit card processing fees (~2.9% + 30c) on top of your platform fee.
*   **Identity:** Stashu was pseudonymous (Nostr keys). Stripe requires KYC (Know Your Customer) for the sellers during onboarding. Buyers just need an email and credit card.