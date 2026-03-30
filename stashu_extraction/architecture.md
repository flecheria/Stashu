# Architecture: BYOS3 Plugable Storage & Htmx/Alpine.js Migration

This document outlines the core architecture needed to recreate the functionality of Stashu within your `license-server` and `license-server-dashboard` application, which uses HTMX, Alpine.js, and a pre-existing session/login system. It also details the "BYOS3" (Bring Your Own S3) pluggable storage strategy.

## 1. HTMX & Alpine.js Frontend Architecture

Since you already have a session/login system, you won't need Stashu's Nostr NIP-98 based authentication. The core user flows will be driven by HTMX for server communication and Alpine.js for client-side state (like the encryption process).

### A. The Dashboard (Seller Flow)
- **HTMX:** Used for navigating the dashboard, fetching lists of "stashes" (documents), viewing earnings, and submitting form data (like the metadata for a new stash).
- **Alpine.js:** Used heavily in the "Create Stash" flow. Since you want to maintain client-side encryption (where the server never sees the raw file), you will need Alpine.js to:
  1. Catch the file input via `<input type="file">`.
  2. Generate a random encryption key (e.g., using `crypto.getRandomValues`).
  3. Encrypt the file chunks in the browser using the Web Crypto API or a library like `@noble/ciphers` (as seen in the extracted `crypto.ts`).
  4. Upload the encrypted chunks directly to the storage provider (S3) using a pre-signed URL (see BYOS3 section below).
  5. Once the upload finishes, submit the *encrypted* file metadata (Title, Description, File Name) and the `blobUrl` to the server via an HTMX `hx-post`.

### B. The Checkout & Unlock Page (Buyer Flow)
- **Alpine.js:** When a buyer accesses the unlock page after a successful payment:
  1. The server provides the encrypted `blobUrl` and the `secretKey` (via a claim token validation).
  2. Alpine.js fetches the encrypted blob from the S3 storage.
  3. It decrypts the blob in memory using the provided `secretKey`.
  4. It triggers a local download of the decrypted file using `URL.createObjectURL`.

## 2. Pluggable Storage: BYOS3 (Bring Your Own S3) & Cloudflare R2

Stashu uses Blossom (a specialized Nostr-ecosystem storage protocol). To replace this with a pluggable S3 architecture, the server must mediate the connection between the client and the storage provider using **Pre-signed URLs**.

### Core Flow:
1. **Request Upload URL:** When the seller selects a file, Alpine.js asks your server: *"I need to upload a file of X size."*
2. **Generate Pre-signed URL:** Your server generates a temporary, pre-signed S3 `PUT` URL. This URL is specific to the configured storage backend (User's own S3 or your Cloudflare R2).
3. **Direct Upload:** Alpine.js uses the pre-signed URL to `PUT` the encrypted file directly to the S3 bucket. *The file never touches your web server, saving massive bandwidth.*
4. **Finalize:** The seller submits the final stash metadata to your database, including the final `blobUrl`.

### Managing "BYOS3" vs. Managed R2

You need a configuration layer for each user's storage preference.

**Database Schema Addition (e.g., `user_storage_configs` table):**
- `user_id` (FK)
- `storage_type` (Enum: `MANAGED_R2`, `CUSTOM_S3`)
- `s3_endpoint` (Nullable)
- `s3_bucket` (Nullable)
- `s3_access_key` (Nullable - Encrypted at rest!)
- `s3_secret_key` (Nullable - Encrypted at rest!)

**Logic in the Pre-signed URL Endpoint:**
```javascript
// Pseudocode for your server
async function generateUploadUrl(userId, expectedSize) {
    const config = getStorageConfigForUser(userId);

    let s3Client;
    if (config.storage_type === 'CUSTOM_S3') {
        // Instantiate S3 client with the user's provided credentials
        s3Client = new S3Client({
            endpoint: config.s3_endpoint,
            credentials: { accessKeyId: config.s3_access_key, secretAccessKey: config.s3_secret_key }
        });
    } else {
        // Instantiate S3 client with your platform's Cloudflare R2 credentials
        s3Client = new S3Client({ endpoint: MY_R2_ENDPOINT, credentials: MY_R2_CREDS });
    }

    // Generate and return the pre-signed PUT URL
    return getSignedUrl(s3Client, new PutObjectCommand({ Bucket: config.s3_bucket, Key: generateUniqueKey() }));
}
```

## 3. Cost Management for Managed R2

If a user utilizes your Managed Cloudflare R2, you need a way to track their usage to pass on the costs (or deduct it from their earnings).

### Tracking Storage (GB/Month):
- You cannot easily query S3 for "total size of files tagged with user X" in a highly performant way for real-time dashboards.
- **Solution:** When a user creates a stash and the metadata is saved to your database, you must save the `file_size` (in bytes) to the database (Stashu already does this).
- Run a nightly cron job that aggregates the `file_size` of all active stashes per user. Multiply this by your cost-per-GB to calculate their storage tab.

### Tracking Bandwidth (Egress/Downloads):
- **Problem:** If buyers download directly from the `blobUrl`, your server has no idea the download occurred, so you can't track bandwidth.
- **Solution:** You must proxy the download or use Pre-signed `GET` URLs and track the requests.
  - When the buyer unlocks a file, they don't get the raw public R2 URL.
  - Instead, the server generates a **Pre-signed S3 GET URL** valid for only a few minutes.
  - *Crucially*, before returning this URL to the buyer, the server logs an "egress event" in the database: `INSERT INTO bandwidth_logs (user_id, bytes_downloaded) VALUES (?, stash.file_size)`.
  - Since the buyer has to ask the server for the decryption key anyway, this is the perfect moment to issue the download URL and log the bandwidth usage.
  - You can then aggregate these logs at the end of the month and bill the user (or deduct from their Stripe payouts).

*(Note: If the user is on `CUSTOM_S3`, you don't need to track costs, as the S3 provider bills them directly).*
