# Privacy & Data Handling Policy — Seller Command Center

**Last updated: August 2, 2026**

Seller Command Center ("we") provides account-management and audit services for Amazon.eg sellers. This policy describes how we collect, process, store, use, share, and dispose of Amazon data.

## What we collect
When a seller authorizes our application through Amazon's official OAuth consent flow, we retrieve — via Amazon's Selling Partner API only — order data, financial events and settlement reports, FBA inventory and inventory-ledger data, returns, reimbursements, removals, and related operational reports for that seller's account. We collect nothing outside the Selling Partner API.

## How we use it
Each client's data is used **solely to provide the service back to that same client**: data synchronization, lost-money auditing (reimbursements, returns, damaged inventory), restock planning, profitability reporting, shipping-label generation for the client's own orders, and tax-compliant invoicing. We do not use one client's data for any other client's benefit.

## Storage & security
All data is stored on fully encrypted storage (XTS-AES full-disk encryption) with restrictive file permissions. Each client's data lives in a **separate, isolated database**; no query ever spans two clients. Every read/write operation is recorded in a per-client audit log. Credentials are stored in permission-restricted files outside any code repository.

## Sharing
**We do not share Amazon data with any outside party.** Data is never shared across clients, never sold, and never used for advertising or profiling.

## Retention & disposal
Personally Identifiable Information (buyer names, addresses, tax data) is retained for **no more than 30 days after order delivery**, then deleted, in accordance with Amazon's Data Protection Policy. Aggregated business data (non-PII) is retained for the duration of the client's service agreement. When a client ends the service or revokes authorization from Seller Central ("Manage Your Apps"), we delete the client's database upon request.

## Your rights
Clients may request a copy or deletion of their data at any time by contacting us.

**Contact:** izakii@icloud.com
