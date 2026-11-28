# Hardware Management System — Project Portfolio

A web-based hardware retail management system designed to support inventory, purchasing, sales, payments and daily cash operations. This portfolio describes the V1.1 implementation without distributing the private application source or operational data.

## Features

- Product and category management, barcode labels and Excel product import
- Sales, purchases, returns and receipt workflows
- Customer and supplier payment tracking
- Stock history, reconciliation and low-stock reporting
- Expenses, profit and loss reporting, and daily cash closing with reopening audit
- User management and session security

## Technology

PHP, MariaDB, Apache, HTML, CSS, JavaScript, JsBarcode, PowerShell and Git.

## Engineering and verification

The V1.1 release was deployed and its backup process was tested through an isolated database restore. Acceptance checks covered 24 tables and 21 triggers, table structure, row counts, checksums, auto-increment values and trigger definitions/order. A dedicated backup account was configured with scoped privileges. The reviewed development source is maintained separately in a private Git repository.

These are project-specific acceptance results, not an independent security certification.

## Documentation

- [Architecture](docs/architecture.md)
- [Data model overview](docs/data-model.md)
- [Testing and recovery](docs/testing.md)

## Availability

This repository is a documentation-only portfolio. Application source, live data, credentials and operational backups are not distributed here.

## Website preview

Open `index.html` locally. For GitHub Pages, use the repository root on the main branch after publication approval.

## Application gallery

Captured empty or zero-value interface states. Browser chrome is cropped. The staff login capture has empty credential fields. Both the analytics dashboard and management menu are shown.

- [Analytics dashboard](assets/dashboard.png)
- [Management menu](assets/home.png)
- [Product management](assets/products.png)
- [Sales and billing](assets/sales.png)
- [Purchase management](assets/purchases.png)
- [Daily cash closing](assets/cash-closing.png)
- [Profit and loss report](assets/profit-loss.png)
- [Barcode label printing](assets/barcode.png)

- [Staff login](assets/login.png)
