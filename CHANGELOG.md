# Changelog

## 2.0.1 — 2026-12-31

### Changed

- Relaxed `faraday` requirement to `>= 1, < 3` and `json` requirement to `>= 2, < 4`.
- Updated development dependencies: `dotenv` `~> 3.2.0`, `rubocop-rspec` `~> 3.11`.
- README aligned with Greip API v2.
- Dependabot PRs now routed to maintainers; scheduled version updates disabled (security updates only).

## 2.0.0 — 2026-03-19

### Breaking

- **Greip API v2** endpoints and `https://v2.greipapi.com` base URL.
- **Authorization: Bearer** token; v2 success envelope handling.
- REST path changes (lookup, score, country, ASN, IBAN, email, phone, profanity POST, payments POST).
- Returned hashes use v2 keys (`ip` → nested `address`, `geo.country_code`, `is_valid`, `risk_level`, ASN `number`).

### Changed

- Minitest suite updated for live v2 responses.
