# ESX Trader

**A retail share-trading platform built around the listings and rules of the Ethiopian Securities Exchange (ESX).**

Investors can sign up, verify their identity, add money, buy and sell shares, and withdraw. Broker staff get a dashboard for reviewing and running all of it.

> [!IMPORTANT]
> **The market is simulated.** Orders never reach an exchange, and prices are not ESX prices. ESX Trader is not affiliated with, endorsed by or connected to the Ethiopian Securities Exchange. Real trading would need a licensed ESX member, written ESX approval, and real exchange, securities depository and bank connections.

## What it does

| For investors | For broker staff |
| --- | --- |
| Registration, two-step login and identity check | Review queues for identity checks, deposits and withdrawals |
| Wallet with deposits and withdrawals | User management and staff invitations |
| Market prices, charts and watchlist | Instruments, trading halts, market hours and holidays |
| Market and limit orders, with every fee shown before confirming | Order and trade monitoring |
| Portfolio, with settled and unsettled holdings kept apart | Settlement and reconciliation |
| Contract notes and monthly statements | Searchable audit log |

## Repositories

| Repository | What it holds | Built with |
| --- | --- | --- |
| [**esx-trader-api**](https://github.com/ESXTRADER/esx-trader-api) | Accounts, identity checks, ledger, orders, matching, settlement and administration | TypeScript, Node.js, Fastify, PostgreSQL |
| [**esx-trader-web**](https://github.com/ESXTRADER/esx-trader-web) | Investor app and staff dashboard | TypeScript, React, Vite, Tailwind CSS |

Both repositories are private, so the links open only for people with access.

## How it fits together

```mermaid
flowchart LR
    investor([Investor]) --> web[esx-trader-web]
    staff([Broker staff]) --> web
    web -->|/v1| api[esx-trader-api]
    api --> db[(PostgreSQL)]
    api --> venue[Simulated market]
```

The API publishes an OpenAPI description, and the web app generates its types from it. The simulated market sits behind an interface, so a real exchange connection could take its place.

## Principles

- **Exact money.** Amounts are whole santim, never floating point, and every change is a balanced double-entry journal.
- **Funded before accepted.** Cash or shares are set aside before an order is accepted, so nobody can spend or sell what they do not have.
- **Two people for withdrawals.** One staff member cannot complete a withdrawal alone.
- **Everything on record.** Staff changes are audited, and the ledger, order events and audit log are append-only.
- **No pretending.** Every screen says that the market is simulated.

## Getting started

For contributors with access. You need Node.js 26 or later and Docker.

**1. Start the API**

```sh
git clone https://github.com/ESXTRADER/esx-trader-api.git
cd esx-trader-api
cp .env.example .env
npm ci
docker compose up -d --wait
npm run migrate
npm run seed
npm run dev
```

**2. Start the web app** in a second terminal, next to the `esx-trader-api` folder

```sh
git clone https://github.com/ESXTRADER/esx-trader-web.git
cd esx-trader-web
npm ci
npm run dev
```

Open <http://localhost:5173>. The seed step writes the demo sign-ins to `.seed-credentials.json` in the API folder.

To try the screens without a backend, run only the web app with `npm run dev:mock`.

Each repository's README covers configuration, tests and deployment.
