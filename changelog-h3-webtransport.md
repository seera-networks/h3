# v0.2.0-p1 (2026-12-01)
First release of `seera-h3-webtransport`, the SEERA Networks fork of `h3-webtransport`, based on upstream `master` at b6c9650.
* rename the crate to `seera-h3-webtransport` (the library name stays `h3_webtransport`) and depend on `seera-h3` / `seera-h3-datagram`
* **breaking:** `WebTransportSession::accept_bi()` now returns a `BiStreamResolver`; call `resolve()` on it to get the `AcceptedBi`
* update dependencies

# v0.1.2 (2025-05-06)
* use new h3 error types
* some code cleanup

# v0.1.1
* update dependencies 
* move datagram logic to its own crate