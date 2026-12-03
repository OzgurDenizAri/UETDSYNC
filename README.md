# UETDSync — Hazardous-Goods & e-Waybill Reporting Integration

UETDSync automates two mandatory reporting flows for companies that transport hazardous goods (fuel, chemicals) in Türkiye:

1. **U-ETDS notifications** to the Ministry of Transport for every hazardous-goods trip
2. **e-Waybill (e-İrsaliye)** submission through the company's accounting platform

Trip data is entered once; after operator approval it is sent to both systems automatically — no duplicate manual entry.

> **Source code is proprietary and not publicly available.** This repository documents the system's purpose, architecture and design decisions.

![Trips dashboard](Screenshots/uetdsync-dashboard.png)

*Trips dashboard: U-ETDS and e-Waybill status, pending and failed jobs, and warnings for hazardous-goods trips close to loading time*

## Architecture

```mermaid
flowchart LR
    O[Operator<br/>trip entry & approval] --> API[Express API<br/>JWT auth]
    API --> Q[(SQLite<br/>job queue)]
    Q --> W[Worker<br/>retry + idempotency]
    W --> U[U-ETDS adapter]
    W --> E[e-Waybill adapter]
    U -. mock / test / live .-> MU[Ministry U-ETDS service]
    E -. mock / test / live .-> ME[Accounting platform API]
```

## Key features

- **Database-backed job queue** with automatic retry and atomic job claiming
- **Idempotency:** the same notification is never sent twice, even after crashes or retries
- **Deadline warnings** for time-limited hazardous-goods notifications
- **Adapter architecture:** each external system runs in `mock`, `test` or `live` mode via configuration, so the full flow can be developed and demonstrated without real credentials
- **Environment-independent deployment:** all configuration through `.env`, fail-fast on missing settings

## Reliability & security

The system went through four rounds of review, ending with **137 automated tests and zero open findings**:

| Area | What was addressed |
|---|---|
| Silent data loss | Transactions, timeouts, process-level error handling, timezone handling |
| Sensitive data | Masking of national ID / tax numbers and credentials in logs |
| Access | Brute-force protection on login, safe `.env` writes |
| Input quality | ID and tax number validation, date ordering, error classification |
| API hygiene | Correct HTTP status codes, pagination, CSV injection protection |

## Tech stack

- **Backend:** Node.js, Express
- **Database / queue:** SQLite
- **Auth:** JWT
- **Testing:** automated test suite (137 tests)

## Status

Complete and tested end-to-end in mock mode. Going live requires the client's government web-service authorization and accounting API access.
