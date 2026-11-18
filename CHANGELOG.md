# Changelog

All notable changes to `nosh/omnitax`. Versions follow [Semantic Versioning](https://semver.org).

## v1.4.2 — 2026-12-08

### Fixed
- **KPRA "Invoice already exists" marked a reported sale as failed.** The real-time send stops waiting after 3 s; when KPRA saved the invoice but answered late, the retry got 400 "Invoice already exists" and the record was `failed`, though the sale was at KPRA. A sale answered 400 with "already exists" is now `valid` (reported) with no fiscal number or QR (KPRA does not repeat its transaction id). Other 400s, 401s and 5xx are unchanged. Credit notes unchanged.

## v1.4.0 — 2026-11-23

### Added
- **FBR POS (IMS)** — FBR's point-of-sale integration for Tier-1 retailers and restaurants, next to FBR Digital Invoicing. Authority `fbr` with credentials mode **`pos`** selects the new `FbrPosDriver` (config `authorities.fbr.mode_drivers`); no mode = Digital Invoicing as before. POS ID + Bearer token, PRAL's IMS JSON with `BuyerNTN`, live `https://gw.fbr.gov.pk/imsp/v1/api/Live/PostData`, sandbox `https://esp.fbr.gov.pk:8244/FBR/v1/api/Live/PostData` (`FISCAL_FBR_POS_URL` / `FISCAL_FBR_POS_SB_URL`), success Code `100`, QR = the FBR invoice number, credit notes as InvoiceType 3 + RefUSIN. Env: `FISCAL_FBR_MODE=pos`, `FISCAL_FBR_POS_ID`. A 403 from FBR's gateway says to check the token and the server IP/MAC registered on the POS in IRIS.
- `FiscalManager::transport($authority, $mode)` — the mock transport follows the integration (FBR POS uses the PRA/IMS mock).

## v1.3.1 — 2026-10-13

### Fixed
- **KPRA credit notes could not find their sale.** `creditNoteFor($ourNumber, $authorityNumber)` keeps our number in meta `refUsin`; the KPRA driver read only `invoiceRefNo` (the authority's transaction id), so KPRA answered 404. It now sends `refUsin` as the original `invoice_no`.
- **The KPRA mock refused every refund made in a later request.** It only knew sales sent through the same PHP object, so a host (a new transport per call) got "Original invoice not found" for every credit note. It now accepts any original except `KpraMockTransport::UNKNOWN_INVOICE` (`NOT-FOUND`), which still answers KPRA's 404.
- **KPRA tax was recomputed from the rate.** `tax_amount` is now the invoice's `totalTax()`, so lines that state the tax the customer was charged are reported exactly. Lines without an explicit tax are unchanged.

## v1.3.0 — 2026-10-09

### Added
- **KPRA** (Khyber Pakhtunkhwa Revenue Authority) driver, cloud + offline, with credit notes and an in-package mock transport. New encrypted `fiscal_credentials.api_key` column (KPRA's body `key`), `FISCAL_KPRA_KEY` / `FISCAL_KPRA_POS_ID` / `FISCAL_KPRA_MODE`.

## v1.2.0 — 2026-10-06

Real-time reporting with a queued fallback, plus fixes that matter in production.

### Added
- **`OmniTax::report($invoice, $reference = null, $realtime = null)`** — tries the authority inline for at most `omnitax.realtime.timeout` seconds (`FISCAL_REALTIME_TIMEOUT`, default 3) so the fiscal number can go on the receipt being printed; if the authority is slow, down or 5xx, the sale is queued (after the surrounding DB transaction commits) and the caller carries on. A rejection is recorded as `failed` and not queued. `FISCAL_REALTIME=false` always queues. Returns the `FiscalInvoice` record.
- `OmniTax::timeout(float $seconds)` — cap any single call. New optional `Contracts\TimeoutAware` for transports (the `Transport` contract is unchanged).
- **Credit notes:** `InvoiceBuilder::creditNoteFor($originalNumber, $originalFiscalNumber = null)` and `Invoice::isCreditNote()`. PRA (InvoiceType 3 + RefUSIN) and SRB (sales return) accept them; a credit note to **FBR** (which has none) is rejected locally with a clear message instead of being sent as an ordinary sale.
- `OmniTax::supports(Feature::…)` / `AbstractDriver::supports()` with `Support\Feature::CREDIT_NOTE`, `OFFLINE_MODE`, `REMOTE_VALIDATION`.
- **`OmniTax::check()`** → `Responses\HealthCheck` for a "Test connection" button: credentials → seller → authority → sample validate. `reachedAuthority()` says whether the authority itself was asked (FBR) or only the configuration was checked (PRA/SRB have no test endpoint).
- `OmniTax::isConfigured()`.
- `FiscalResponse::isRetryable()` (unreachable or 5xx).
- `fiscal_invoices` columns (new migration, all nullable/defaulted): `reference`, `attempts`, `last_error`, `qr_payload`. Scopes `pending()`, `failed()`, `reported()`, `forReference()`; `FiscalInvoice::isReported()`; `fromInvoice(..., $reference)`.
- Config: `realtime.enabled`, `realtime.timeout`, `http.force_ipv4` (`FISCAL_FORCE_IPV4` — for PRA cloud's IP whitelisting on dual-stack servers), `http.connect_timeout`.

### Fixed
- **Idempotency key ignored the invoice number.** Two identical sales on the same day (same items, same seller) hashed to one key, so the second was merged into the first and never reported. The key now uses `->number()` when present (and the timestamp, buyer and meta otherwise). Always give each sale its number.
- **A reported invoice could be reported again.** `FiscalInvoice::fromInvoice()` reset an accepted record to `pending` when the same sale was recorded twice, and the job then resubmitted it. Accepted records are now returned untouched.
- **SRB/PRA QR from a saved record pointed nowhere** — `FiscalInvoice::qr()` encoded the fiscal number; it now encodes the authority's QR payload (the verification URL for SRB/PRA).
- **Network failures threw** (`ConnectionException`) instead of being retried — the HTTP transport now returns them as status 0, which every caller treats as "retry later".
- `fiscal:submit-pending` re-sent **rejected** invoices on every run. It now takes `pending` records only, older than `--older-than` minutes (default 5) so a sale whose job is still queued is not sent twice; `fiscal:retry-failed` remains the way to resend a fixed rejection.
- Concurrent submission of one sale: `SubmitFiscalInvoice` is now `ShouldBeUnique` per record and takes a per-record cache lock while sending.
- Timeouts are passed as Guzzle options, so fractional seconds are honoured on Laravel 10.

### Changed
- `failed` now means **rejected by the authority** only. A record that could not reach the authority stays `pending` (with `last_error`) and is retried.

### Upgrading
- `php artisan migrate` (adds the four `fiscal_invoices` columns).
- Pass `->number()` on every invoice if you were not already.
- If you scheduled `fiscal:submit-pending` to also retry rejections, schedule `fiscal:retry-failed` for that instead.

## v1.1.0 — 2026-10-06
- SRB (Sindh) and PRA (Punjab) authorities, cloud + offline.

## v1.0.0 — 2026-08-18
- Initial release: FBR (federal / PRAL) digital invoicing.
