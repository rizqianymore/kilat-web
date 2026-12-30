# kilat-web

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/rizqianymore/kilat-blockchains/blob/main/LICENSE)

Official landing page and documentation portal for **Kilat Blockchain**, built with clean, responsive **Bootstrap 5** and **Font Awesome 6**.

## Pages

- `index.html` — Home, audience cards (*Individuals*, *Businesses*, *Developers*), features, architecture, and copyable quick start
- `how-it-works.html` — Addresses (`klt0` / `klt1` Bech32m), hybrid post-quantum signatures, RFC 6962 Merkle trees, and halving
- `getting-started.html` — Build, node, Docker Compose, wallet setup, and keystore backup guidance
- `developers.html` — Full reference for the 14 RPC endpoints + Python & Node.js client examples
- `faq.html` — Frequently asked questions
- `whitepaper.html` — Protocol summary and academic/RFC references

## Preview Locally

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Open `http://127.0.0.1:8080/`.

## Deploy (GitHub Pages)

Enable **Settings → Pages → Deploy from a branch (`main` / `/root`)**.

## Related Repositories

- [kilat-blockchains](https://github.com/rizqianymore/kilat-blockchains) — Monorepo
- [kilat-chain-core](https://github.com/rizqianymore/kilat-chain-core) — Core library
- [kilat-node](https://github.com/rizqianymore/kilat-node) — Node daemon & block explorer
- [kilat-wallet-cli](https://github.com/rizqianymore/kilat-wallet-cli) — Cross-platform CLI wallet

Licensed under **Apache-2.0**. Made in Indonesia.
