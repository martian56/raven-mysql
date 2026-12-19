# Changelog

## 0.11.0 - 2026-12-19

- Built and tested with Raven 3.19.0. No code changes were needed.

## 0.10.0 - 2026-12-18

- Built and tested with Raven 3.16.0. No code changes were needed.

## 0.9.0 - 2026-12-16

- Built and tested with Raven 3.15.0. No code changes were needed.

## 0.8.0 - 2026-12-16

- Built and tested with Raven 3.14.0. The protocol code works on bytes and does no character classification or trimming, so the Unicode `is_digit` and `trim` changes do not affect it.
- End-to-end tests call `std.test.skip` when `RAVEN_MYSQL_E2E` is not set, so `rvpm test` reports them as skipped instead of passed.

## 0.7.0 - 2026-12-15

- Built and tested with Raven 3.13.0. No code changes were needed.

## 0.6.0 - 2026-12-15

- Built and tested with Raven 3.12.0. No code changes were needed.

## 0.5.0 - 2026-12-14

- Built and tested with Raven 3.11.0; requires Raven 3.11.0 or newer.
- The wire codec measures and cuts packets with `byte_len` and `byte_slice`, since `length` and `substring` now count characters. This fixes the handshake scramble, SHA-1 and the password token, and keeps non-ASCII values intact.

## 0.4.0 - 2026-12-06

- Built and tested with Raven 3.9.0; requires Raven 3.9.0 or newer.

## 0.3.1 - 2026-11-22

- Report a plain "the server did not answer as MySQL" error when the port runs something else, instead of a packet sequence mismatch.

## 0.3.0 - 2026-11-21

- Ported to Raven 3 syntax; requires Raven 3.0.1 or newer.

## 0.2.0 - 2026-07-15

- Guarantee complete socket writes for commands and authentication packets.
- Validate packet sequencing across complete request and response exchanges.
- Reject oversized logical packets before unbounded allocation.
- Reject `LOCAL INFILE` safely while preserving connection reuse.
- Add parameter binding APIs for servers using `NO_BACKSLASH_ESCAPES`.
- Validate malformed authentication-switch packets.
- Expand protocol and Docker end-to-end coverage.
- Test with Raven 2.26.1 in CI.

## 0.1.0 - 2026-06-29

- Initial release.
