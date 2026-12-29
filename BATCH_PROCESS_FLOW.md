# Batch process flow (moved to account-service)

**Superseded.** profile-service no longer stores or processes payment batches: batch details and
batch processing moved to **account-service** (profile-service commit a468793, "batch-detail
cleanup", April 2026). This file previously described a flow in which a worker POSTed chunks of
batch payments to `POST /api/journal/process-batch` in account-service. That endpoint was **removed**
on 2026-12-29 (account-service #60, P0): it posted arbitrary payments to the ledger without any
batch, status or claim checks. Nothing in this repository calls it.

## Current flow (account-service)

1. The CRM creates the batch and its payments in account-service (`/api/batch-details`, with
   persistent idempotency keys).
2. `POST /api/batch-details/process/:id` queues a **pending** batch (compare-and-set on its status).
   Failed or interrupted batches are refused.
3. account-service's batch cron claims the oldest queued batch with its own claim id and posts its
   payments to the GL **in process**: there is no HTTP call between services and no chunked POST.
4. A batch with no processing progress for longer than the lease is classified as interrupted,
   requires reconciliation, and is never resumed under the current posting protocol.

See account-service: `.claude/rules/idempotency.md` and `.claude/rules/background-jobs.md`, and the
permanent posting-protection design in `docs/design/BATCH_POSTING_PERMANENT_FIX.md`.
