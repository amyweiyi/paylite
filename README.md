# PayLite

A mini payment processing service built in Go, to learn how payment systems
work under the hood: authorization, capture, settlement, double-entry ledger,
idempotency, and reconciliation.

Built by a backend engineer with 7+ years at Amazon and Oracle Cloud,
translating exactly-once pipeline experience into the payments domain.

## Status

Work in progress. Building in public, one piece at a time.

- [x] Project skeleton: HTTP server, health endpoint, Postgres via Docker Compose
- [ ] Accounts and double-entry ledger (append-only entries)
- [ ] Payment state machine: created -> authorized -> captured -> settled / failed / refunded
- [ ] Idempotency keys: duplicate requests never double-charge
- [ ] Refunds
- [ ] Event stream with outbox pattern
- [ ] Reconciliation job
- [ ] Stripe test mode integration

## Run it

```bash
docker compose up -d   # Postgres
go run ./cmd/server    # API on :8080
curl localhost:8080/health
```

## Design notes

Coming as each piece lands. The interesting questions this project tries to
answer:

- Why is a ledger append-only, and how do you compute a balance from entries?
- Where exactly does idempotency need to be enforced so a retried request
  cannot double-charge, even under concurrency?
- How do you keep the database and the event stream consistent without
  distributed transactions? (Outbox pattern.)
- How does reconciliation catch the cases where reality and the ledger disagree?
