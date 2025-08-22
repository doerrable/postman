# Gift Card API Testing Collection (Portfolio Project)

This repository contains a **sanitized** Postman collection demonstrating gift-card workflows (activation, balance, redemption, refund, reload, and cancellations). It is designed for **portfolio/QA** use with faux data and environment variables.

## What this is
- A safe, non-production demo of API testing structure.
- Requests grouped by scenario (manual entry vs. Track 2).
- Tests in the **Scripts** → **Tests** tab to validate responses and parse printable receipts into the Postman Console.

## Compliance & Safety
- **No real secrets**: All collection-level variables are blank. Provide your own sandbox values via a Postman environment.
- **No real PAN/Track data**: Use clearly fake examples only. For Track 2, set a variable like:
  ```
  track2 = 4242424242424242=25122010000012345678
  ```
  Then the request uses `;{{track2}}?`.
- **Tokens/IDs**: Use environment variables (e.g., `ptxAccessTokenValid`, `merchantid`, `serialnumber`, `apipassword`, `BASE_URL`/`ip`). Never commit real values.
- **Endpoints**: Point to a sandbox host (e.g., `https://localhost:277` or your internal mock) via `{{ip}}`.

## Quick Start
1. Import `Paytronix Cert v2.4 GitHub (sanitized).postman_collection.json` into Postman.
2. Create a **Postman environment** and define variables:
   - `ip` → e.g., `localhost` (or sandbox host)
   - `ptxAccessTokenValid` → dummy/sandbox token
   - `ptxAccessTokenInvalid` → `INVALID_TOKEN` (for negative tests)
   - `merchantid`, `serialnumber`, `apipassword` → dummy values
   - `cardNum` → fake number, e.g., `4242424242424242`
   - `track2` → e.g., `4242424242424242=25122010000012345678`
   - `clerkId` → `1001`
   - `timeInv`, `corrId`, `timestamp` → define or let requests set dynamically
3. Run requests individually (watch the **Console** for receipt parsing) or execute as a collection.

## Notes
- Some requests include extra fields (hotel/additional charges) to show handling of richer payloads.
- A few examples intentionally use **invalid merchant/token** headers for negative testing.
- JSON bodies include comments in strings for readability—they don’t affect execution.

## Disclaimer
This project is for **educational and portfolio** purposes only. It does not connect to production systems and should not include real customer data, payment instruments, or credentials.
