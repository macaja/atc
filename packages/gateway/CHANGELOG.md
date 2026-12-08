# Changelog

## [8.0.0](https://github.com/zgeoff/atc/compare/@atc/gateway@7.14.0...@atc/gateway@8.0.0) (2026-12-08)

### ⚠ BREAKING CHANGES

- a client built on an earlier release cannot talk to this daemon, and an error body of the
  gateway's /rpc route no longer holds a status field.

### Features

- move to orpc 2.0 ([#1566](https://github.com/zgeoff/atc/issues/1566))
  ([7c4c976](https://github.com/zgeoff/atc/commit/7c4c976749c0a9e1ac7965fd898465070d2488b5))

## [7.14.0](https://github.com/zgeoff/atc/compare/@atc/gateway@7.13.0...@atc/gateway@7.14.0) (2026-12-05)

### Features

- read whole transcripts and export session logs
  ([#1537](https://github.com/zgeoff/atc/issues/1537))
  ([bdb6804](https://github.com/zgeoff/atc/commit/bdb6804071da205096097cb1c8f1286cd70707d2))

## [7.13.0](https://github.com/zgeoff/atc/compare/@atc/gateway@7.12.0...@atc/gateway@7.13.0) (2026-11-24)

### Features

- **gateway:** serve the typed fleet api on /rpc
  ([#1411](https://github.com/zgeoff/atc/issues/1411))
  ([5438948](https://github.com/zgeoff/atc/commit/54389483f1b7016c4343affcef19158d3bfb010d))

## [7.12.0](https://github.com/zgeoff/atc/compare/@atc/gateway@7.11.0...@atc/gateway@7.12.0) (2026-11-21)

### Features

- send each session's place in its descriptor ([#1346](https://github.com/zgeoff/atc/issues/1346))
  ([b1a584f](https://github.com/zgeoff/atc/commit/b1a584f5aead8497eadcebe57ee46e20f1215933))
- **tui:** draw every screen through a compositor, with a fleet bar
  ([#1349](https://github.com/zgeoff/atc/issues/1349))
  ([ba0d638](https://github.com/zgeoff/atc/commit/ba0d6389526b97ef172ad8702db717ea9a2a383c))

## [7.11.0](https://github.com/zgeoff/atc/compare/@atc/gateway@7.10.0...@atc/gateway@7.11.0) (2026-11-20)

### Features

- publish @atcx/client, the daemon client atc itself uses
  ([#1330](https://github.com/zgeoff/atc/issues/1330))
  ([3525908](https://github.com/zgeoff/atc/commit/3525908b694730c10617c2bcfdf365e7ddff9b7b))

## [7.10.0](https://github.com/zgeoff/atc/compare/@atc/gateway@7.9.0...@atc/gateway@7.10.0) (2026-11-11)

### Features

- **contract:** report the host a session runs on
  ([#1198](https://github.com/zgeoff/atc/issues/1198))
  ([7c206b4](https://github.com/zgeoff/atc/commit/7c206b465e382903398203cc6514be61fced4bc4))

## [7.9.0](https://github.com/zgeoff/atc/compare/@atc/gateway@7.8.1...@atc/gateway@7.9.0) (2026-11-05)

### Features

- **gateway:** check daemon versions and release on its own track
  ([#1105](https://github.com/zgeoff/atc/issues/1105))
  ([4b75ac2](https://github.com/zgeoff/atc/commit/4b75ac2ee60319553da2a5cdf294c09354618264))

## Changelog
