# Gentle Phone Center (GPC)

This is the new GPC frontend for **https://gpc.yefsatech.online**. The previous `build.test` site is separate and is not required by this deployment.

## Backend and Neon
- Uses the existing BMY API at `https://bmy-api.yefsatech.online`.
- GPC records are stored separately in the existing Neon database, in the `gpc_system` table.
- Deploy the BMY-GPC integrated backend first. Its idempotent migration creates the GPC storage table and registers the `/api/gpc/*` API.
- The original GPC data structure is retained inside Neon: owner, agents, stock, commission payments, receipts and next receipt number.

## Password security
- GPC owner and agent passwords use the same Werkzeug `generate_password_hash` and `check_password_hash` format as BMY user accounts.
- Passwords must contain at least 8 characters, matching BMY's password-setup minimum.
- Hashing and verification happen on the backend. The browser never creates, stores, or receives password hashes.
- Password resets from BMY Super Admin use the same password-hashing format.

## Deploy frontend
1. Publish the contents of this folder to the GitHub repository intended for the new GPC app.
2. Set GitHub Pages to deploy from the repository root (or the existing Pages workflow).
3. Keep the `CNAME` file containing `gpc.yefsatech.online`.
4. Keep the Cloudflare DNS and TLS configuration for the existing custom domain.

## Administration
BMY Super Admin manages GPC from **Platform → Gentle Phone Center**. It can view GPC status, agents, stock, commission payments and receipts, activate/deactivate GPC, reset owner/agent passwords, change agent status and delete receipts.

GPC requires an internet connection for authentication and Neon persistence.
