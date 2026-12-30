# Brightwave Demo Shop

Brightwave is a fictional online shop used in the public demo of Orblane, a self-hosted open-source internal developer portal.
The shop accepts test orders only, with no customer data, payments, email, or SMS.

## Repositories

- [storefront](https://github.com/orblane-demo/storefront) — TypeScript / Node.js storefront serving `/` and forwarding `POST /orders` to `checkout-api`.
- [checkout-api](https://github.com/orblane-demo/checkout-api) — Go HTTP API with an OpenAPI 3.1 contract validating orders and calling `notifications-api`.
- [notifications-api](https://github.com/orblane-demo/notifications-api) — Python HTTP API validating order notifications with a separate `/canary` health endpoint.
- [shop-platform](https://github.com/orblane-demo/shop-platform) — Monorepo containing two jobs (`traffic-generator`, `canary-probe`) and one shared library (`packages/shop-client`).

## License

Copyright 2026 The Orblane Authors. All repositories in `orblane-demo` are licensed under Apache-2.0.
