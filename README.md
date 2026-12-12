# Sift Trust Portal

A zero-backend, fully offline verifier for **Sift VPMP v1** certificates: it
recomputes the canonical SHA-256 digest, checks the Ed25519 issuer signature and
the per-worker RFC 6962 Merkle commitments, and decides trust against a local
issuer registry. Everything runs in the browser with the Web Crypto API; nothing
is uploaded and the page makes no network requests.

Live: **<https://asadbekabdulboqiyev.github.io/verify/>**
(the same page is served at the site root)

## What's inside

- `index.html`, `verify/index.html` — one self-contained page: the verifier
  engine, the interface, the EN/UZ strings, the jsQR camera fallback and the
  signed demo certificate are all inlined, so it works from any static host and
  even from a USB stick.
- `README.md` — this file.

The page verifies:

- QR / link payloads (`#vpmp=`, `?bundle=`, or a detached
  `?digest=&sig=&issuer=`) and camera-scanned QR codes;
- dropped `.json` VPMP bundles, `.html` certificates and `.pdf` files (the
  embedded attestation is extracted locally, inflating FlateDecode streams with
  the browser's own `DecompressionStream`);
- a one-click demo signed by the demo issuer, with a "modify 1 byte" toggle.

The verdict is fail-closed and three-way: **VERIFIED (PINNED TRUST)** only when
the signature is valid *and* the issuer key is in the trust registry,
**VALID (UNPINNED ISSUER)** otherwise, **INVALID** with the exact failed check.

## Source of truth

This repository only publishes the generated page. The source, tests and build
live in the private `sift` repository under `web/trust-portal/`:

```sh
node web/trust-portal/build.mjs                 # regenerates docs/verify/index.html
cp docs/verify/index.html <this repo>/index.html
cp docs/verify/index.html <this repo>/verify/index.html
```

The generated file is byte-identical to the one tested in `sift`
(`node --test web/trust-portal/portal.test.mjs`), and its verifier module is
covered by the Go⇄JS parity test.
