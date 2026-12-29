<p align="center"><img src="images/banner.jpg" alt="POS For You: QR menu, till and kitchen screen in one system" width="100%"></p>

<h1 align="center">POS For You</h1>

<p align="center">A point-of-sale platform for cafés and restaurants, from the QR code on the table to the end-of-day report.</p>

<p align="center">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
<img alt="React" src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB">
<img alt="Express" src="https://img.shields.io/badge/Express-000000?logo=express&logoColor=white">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
<img alt="Electron" src="https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white">
</p>

<p align="center"><a href="https://posforyou.me/en/"><b>Website</b></a> · <a href="https://app.posforyou.me/demo?lang=en"><b>Try the demo menu</b></a> · <a href="https://posforyou.me/video/demo-en.mp4"><b>Watch the full video</b></a></p>

![An order moving from the customer's phone to the cashier and the kitchen](images/demo.gif)

## Contents

[Overview](#overview) · [Product tour](#product-tour) · [Architecture](#architecture) · [Engineering challenges](#engineering-challenges) · [Testing](#testing) · [Technology](#technology)

## Overview

In a busy café, one order passes through several hands: the customer, the cashier, the kitchen and the manager. Mistakes happen at each step, such as a cancelled dish that still gets cooked or a payment recorded twice.

POS For You keeps everyone on the same order. It runs in the browser and as a Windows app, and works in Arabic, English and Turkish.

| For | What they get |
|---|---|
| **Customers** | A QR menu to browse, order, call a waiter or ask for the bill |
| **Cashiers** | Takeaway, dine-in and delivery orders, tables, discounts and split bills |
| **Kitchen** | A live screen and printed tickets that show every addition and cancellation |
| **Managers** | Sales reports, stock and recipes, shifts, coupons, staff roles and PIN approval |

## Product tour

*All screenshots use demo data.*

### Cashier

![Cashier screen with an open table order](images/cashier.png)

| Split a bill | Close a shift |
|---|---|
| ![Splitting a bill between two guests](images/split.png) | ![Shift report comparing expected and counted cash](images/shift.png) |

### Kitchen

New orders, additions and cancellations are separate cards, and each card shows how long it has waited.

![Kitchen screen](images/kitchen.png)

### Customer menu

| At the table | Sample menu |
|---|---|
| ![QR menu opened at table 7](images/menu.png) | ![Sample menu in dark mode](images/menu-demo.png) |

A request from the table appears on the staff screen straight away:

![Staff screen showing that table 7 asked for water](images/call-alert.png)

### Management

| Dashboard | Sales report |
|---|---|
| ![Dashboard comparing today with yesterday](images/panel-dash.png) | ![Weekly sales report](images/panel-report.png) |

## Architecture

```mermaid
flowchart TB
    subgraph Clients
        QR[Customer QR menu]
        POS[Cashier and management]
        KDS[Kitchen screen]
        WIN[Windows app]
    end
    API[Express API]
    DB[(PostgreSQL)]
    PR[Receipt and kitchen printers]
    QR --> API
    POS --> API
    KDS --> API
    WIN --> API
    API --> DB
    WIN --> PR
```

The project is a single TypeScript repository. The web app, the API and the database layer share types and validation schemas.

## Engineering challenges

<details open>
<summary><b>Keeping each business's data separate</b></summary>
<br>

Many businesses share one database. Every tenant table has a required business ID with no default value, so saving a new record without one fails. Composite foreign keys stop records of two businesses from being linked, and isolation tests try to reach one business from another.
</details>

<details open>
<summary><b>One checkout, one sale</b></summary>
<br>

If the connection drops during payment, the cashier will press the button again. Each checkout carries a request ID that is unique per business, so the retry returns the sale already saved.
</details>

<details open>
<summary><b>The screen and the printer never disagree</b></summary>
<br>

The server, not the device, decides what the kitchen is told. It compares the new order with what was already sent and records the difference in the same database transaction. A version number stops two devices from overwriting each other.
</details>

<details>
<summary><b>Cash that adds up</b></summary>
<br>

Sales, refunds and cash movements are fixed records that are never edited. Closing a shift locks it first, so a sale being saved is finished before the totals are frozen. Cashiers count the drawer without seeing the expected amount.
</details>

<details>
<summary><b>Stock based on recipes</b></summary>
<br>

Selling a meal reduces its ingredients through a movement ledger. A stock error is logged and never blocks the sale.
</details>

<details>
<summary><b>Printing that can be trusted</b></summary>
<br>

Print jobs wait in a local queue, are deduplicated, and run one at a time per printer. Layout tests check 80 mm and 58 mm receipts in all three languages.
</details>

## Testing

- More than 200 test files cover the API and the interface.
- Route tests run the real database migrations on an in-process PostgreSQL.
- Isolation tests create two businesses and try to reach one from the other.
- Each change is type-checked, tested and built as a Docker image, which is then started with an empty database.

## Technology

| Area | Tools |
|---|---|
| Interface | React, Vite, Tailwind CSS, TanStack Query |
| Server | Node.js, Express, Zod, OpenAPI |
| Data | PostgreSQL, Drizzle ORM, SQL migrations |
| Desktop | Electron, with silent printing and cash drawer support |
| Quality | Vitest, PGlite, GitHub Actions, Docker |

---

<sub>The source code is private. I can walk through it in an interview. © 2026 Ahmed Bakroon. All rights reserved.</sub>
