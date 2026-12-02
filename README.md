<p align="center">
  <img src="docs/assets/logo.png" alt="Viprasol Tech" width="72">
</p>

<h1 align="center">Trading Control Panel — Demo</h1>

<p align="center">
  A demo of the trading-software front end Viprasol Tech builds for clients:<br>
  broker bots, crypto bots, AI trading agents, TradingView alert bridges and backtest reports.
</p>

<p align="center">
  <img alt="Demo data only" src="https://img.shields.io/badge/data-demo%20only-B26A00">
  <img alt="React 18" src="https://img.shields.io/badge/React-18-0F4C81">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-0F4C81">
  <img alt="Source" src="https://img.shields.io/badge/source-delivered%20to%20clients-1F5C4A">
</p>

![Dashboard overview](docs/screenshots/01-dashboard.png)

> **Demo data only.** Every account, order, position and number on these screens is fictional
> and exists only to show the interface. Nothing here is a trading result, a performance claim
> or financial advice. Accounts are shown in PAPER / PRACTICE mode.

## What the demo shows

| Screen | What it is for |
|---|---|
| **Dashboard** | One screen for open risk, exposure, positions, recent orders, risk-limit usage and bot status. |
| **Bot Control** (Interactive Brokers, Alpaca) | Strategies with run/pause, the order log (stocks and options), broker-vs-local reconciliation and IB Gateway connection health. |
| **Crypto Grid Bot** (Binance, Bybit) | Grid configuration, grid levels on the price chart, exchange filter checks (LOT_SIZE, PRICE_FILTER, MIN_NOTIONAL), leverage cap and daily loss limit. |
| **AI Agent Console** (Claude API + MCP) | Permission level (read-only / approve each order / act within limits), the proposal queue with order-gate checks, hard limits and the MCP tool-call audit log. |
| **Alert Bridge** (TradingView webhooks) | Incoming alerts with signature checks, duplicate blocking, alert-to-order mapping, latency and destination health. |
| **Backtest Report** | Equity curve with walk-forward windows, cost assumptions, a Monte Carlo drawdown histogram and metrics with caveats. |
| **Forex Bot** (OANDA practice) | Positions by pair, session and spread filters, risk per trade and orders. |

## Screenshots

| | |
|---|---|
| ![Bot Control](docs/screenshots/02-bot-control.png) | ![Crypto Grid Bot](docs/screenshots/03-crypto-grid.png) |
| ![AI Agent Console](docs/screenshots/04-agent-console.png) | ![Alert Bridge](docs/screenshots/05-alert-bridge.png) |
| ![Backtest Report](docs/screenshots/06-backtest.png) | ![Forex Bot](docs/screenshots/07-forex-bot.png) |

## Brand colour per client

The accent colour is a single design token, so each client's panel can carry their brand
without touching the layout. Below is the same dashboard in a green accent.

![Dashboard in a green accent](docs/screenshots/01-dashboard-emerald.png)

## How it is built

- React 18, TypeScript (strict), Vite, Tailwind CSS
- TanStack Query hooks per domain, so a real broker or bot API replaces the demo data without touching the screens
- Recharts for charts, lucide icons
- One design system: flat cards, 8px grid, tabular numbers, a status pill that always says why a bot is or isn't trading, and a kill switch that is always visible
- Accessibility basics: keyboard focus, labelled inputs, colour never the only signal

## Source code

This repository is a **showcase**. The source code is not published here: each client receives the
full source of their own build, connected to their own brokers, exchanges or bots.

## About

Built by **Viprasol Tech Private Limited** — trading software for MetaTrader 4/5, TradingView,
NinjaTrader, cTrader, broker and exchange APIs, crypto bots and AI trading agents.

## Disclaimer

This is a user-interface demonstration with fictional data. Trading involves risk. Nothing in this
repository is investment advice or a promise of returns.
