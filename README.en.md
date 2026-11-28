# Estoque PWA — Inventory Management

**Full-stack inventory, sales and financial management for small businesses.**

An installable web application developed for a real client and delivered for initial use.

[Português](README.md) · [Architecture (PT-BR)](docs/arquitetura.md) · [Development case study (PT-BR)](docs/processo-de-desenvolvimento.md)

![Application dashboard with identifying information masked](screenshots/dashboard.png)

## Overview

The application centralizes weight-based inventory operations, from purchasing and processing goods to sales, accounts receivable and expenses. A Progressive Web App provides a shared interface for desktop and mobile devices.

## Features

| Module | Capabilities |
| --- | --- |
| Products | Catalog and price history |
| Inventory | Purchasing, processing, stock balance and losses |
| Sales | Paid and credit sales |
| Finance | Receivables, payments, expenses and period comparisons |
| Administration | Dashboard, employee accounts and permissions |

## Screenshots

Commercial and identifying information has been masked for this portfolio.

| Catalog | Inventory |
| --- | --- |
| ![Catalog](screenshots/produtos.png) | ![Inventory](screenshots/estoque.png) |
| **New purchase** | **New sale** |
| ![Purchase](screenshots/nova-compra.png) | ![Sale](screenshots/nova-venda.png) |

![Financial overview](screenshots/financas.png)

## Technology and architecture

React, TypeScript and Vite power the frontend. Python, Django and Django REST Framework provide the backend API. PostgreSQL stores business data, and Render hosts the application.

```mermaid
flowchart LR
    A[Desktop or mobile] -->|HTTPS| B[React / PWA]
    B -->|REST API| C[Django / DRF]
    C --> D[(PostgreSQL)]
```

Business operations require a network connection.

## AI-assisted development

I used **ChatGPT and OpenAI Codex** to support implementation, code review, testing and troubleshooting while retaining responsibility for requirements, technical decisions, validation and deployment.

Key engineering challenges included concurrent inventory operations, atomic expense updates with revision checks, handling uncertain network outcomes without automatically retrying writes, and preparing the initial catalog within a transaction.

## Validation

During delivery preparation, the SQLite backend suite reported 318 tests, with 26 skipped because they required PostgreSQL. A separate run of 40 product-module tests passed on a temporary PostgreSQL database, including rollback and administrator-account preservation. Backup restoration was rehearsed in a test environment.

These are historical development results, not an independent security certification or a CI run of this showcase.

---

**Author:** [Bernardo Maia](https://github.com/BernardoDMaia)

This repository is a portfolio showcase. Production source code and client data remain private.
