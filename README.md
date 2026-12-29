# POS For You

A point-of-sale system for cafés and restaurants. It covers an order from the customer's phone or the cashier to the kitchen, the payment and the end-of-day report.

**[Website](https://posforyou.me/en/)** · **[Try the demo menu](https://app.posforyou.me/demo?lang=en)**

![Cashier screen](images/cashier.png)

## Features

- **Cashier:** takeaway, dine-in and delivery orders, tables, discounts and split bills
- **Kitchen:** a live screen and printed tickets that show additions and cancellations
- **QR menu:** customers browse and order from their table
- **Management:** stock and recipes, shifts with cash counting, coupons, staff roles and sales reports
- **Three languages:** Arabic (right to left), English and Turkish

| Kitchen screen | Dashboard | QR menu |
|---|---|---|
| ![Kitchen](images/kitchen.png) | ![Dashboard](images/panel-dash.png) | ![Menu](images/menu.png) |

*Screenshots use demo data.*

## Engineering highlights

- **Separate data for each business.** Every tenant table carries a business ID, and composite foreign keys stop links between businesses inside the database itself.
- **No duplicate sales.** Each checkout has a request ID, so a retry after a lost connection returns the same sale.
- **One source of truth for the kitchen.** The server compares each saved order with what the kitchen already received, so the screen and the printer always get the same change.
- **Reliable printing.** Jobs wait in a queue, are deduplicated and run one at a time per printer.
- **Automated tests,** including attempts to reach another business's data.

## Built with

TypeScript · React · Vite · Tailwind CSS · Express · PostgreSQL · Drizzle ORM · Electron · Vitest

---
The source code is private. This page presents the project.
