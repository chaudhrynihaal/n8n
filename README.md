
# FINRA BrokerCheck - n8n Automation Suite

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-blue.svg)](https://n8n.io/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![FINRA](https://img.shields.io/badge/FINRA-BrokerCheck-red.svg)](https://brokercheck.finra.org/)

A production-ready **n8n workflow collection** that automates scraping, processing, and managing FINRA BrokerCheck data for both Individual and Firm records.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Workflows Included](#workflows-included)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Setup Instructions](#setup-instructions)
- [Google Sheets Structure](#google-sheets-structure)
- [Workflow Configuration](#workflow-configuration)
- [Execution Flow](#execution-flow)
- [Email Notifications](#email-notifications)
- [Configuration Options](#configuration-options)
- [Data Fields Collected](#data-fields-collected)
- [Troubleshooting](#troubleshooting)
- [Security Best Practices](#security-best-practices)
- [Skills Demonstrated](#skills-demonstrated)
- [License](#license)

---

## Overview

This automation suite extracts financial advisor and broker data from FINRA's public API, processes it through staging sheets, removes duplicates, and maintains master records - all with email notifications on changes.

**Key Capabilities:**
- Scrape individual and firm records from FINRA BrokerCheck
- Track disclosure PDF metadata (last modified dates, file sizes)
- Automated deduplication using SQL joins
- Real-time update monitoring with email alerts
- Bulk update tracking with HTML summary reports
- Automated temp sheet cleanup to manage Google Sheets cell limits

---

## Workflows Included

### Core Data Collection (3 workflows)

| Workflow | Purpose | Key Features |
|----------|---------|--------------|
| `BrokerCheck_Individual` | Scrape individual broker records | Pagination, deduplication, temp sheet staging |
| `BrokerCheck_Firm_Optimized` | Scrape firm records | Optimized pagination, batch processing |
| `FINRA_MPID_Workflow` | Fetch MPID list from FINRA API | OAuth2 authentication, delta updates |

### Disclosure Management (4 workflows)

| Workflow | Purpose | Key Features |
|----------|---------|--------------|
| `Individual_Disclosures` | Track individual disclosure PDFs | Metadata extraction, file size tracking |
| `Firm_Disclosures` | Track firm disclosure PDFs | Error handling, status tracking |
| `Individual_Bulk_Update_Tracker` | Bulk update disclosure records | Aggregation, email summaries |
| `Firm_Bulk_Update_Tracker` | Bulk update firm disclosures | Batch processing, change detection |

### Monitoring & Tracking (3 workflows)

| Workflow | Purpose | Key Features |
|----------|---------|--------------|
| `Individual_Update_Tracker` | Real-time individual update monitoring | Date comparison, single notifications |
| `Firm_Update_Tracker` | Real-time firm update monitoring | 403 error handling |
| `Bulk_Update_Tracker` | Combined firm + individual updates | Merged reporting, HTML email |

### Maintenance (1 workflow)

| Workflow | Purpose | Key Features |
|----------|---------|--------------|
| `Clear_Temp_Sheet` | Automated temp sheet cleanup | Column counting, batch deletion, sheet compaction |

---

## Architecture
┌─────────────────────────────────────────────────────────┐
│ FINRA API │
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ │
│ │ MPID List │ │ Individual │ │ Firm API │ │
│ │ API │ │ API │ │ │ │
│ └──────┬───────┘ └──────┬───────┘ └──────┬───────┘ │
└─────────┼─────────────────┼─────────────────┼──────────┘
│ │ │
▼ ▼ ▼
┌─────────────────────────────────────────────────────────┐
│ n8n Workflows │
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ │
│ │ HTTP Request │→│ Pagination │→│ Transform │ │
│ │ Nodes │ │ Nodes │ │ Nodes │ │
│ └──────────────┘ └──────────────┘ └──────┬───────┘ │
└─────────────────────────────────────────────────┼────────┘
│
┌─────────────────────────────────┼─────────────────────────────────┐
│ │ │
▼ ▼ ▼
┌────────────────────────┐ ┌────────────────────────┐ ┌────────────────────────┐
│ Google Sheets │ │ Google Sheets │ │ Gmail │
│ ┌──────────────┐ │ │ ┌──────────────┐ │ │ ┌──────────────┐ │
│ │ MPID Sheet │ │ │ │ TEMP Sheet │ │ │ │ Email │ │
│ │ (Master) │ │ │ │ (Staging) │ │ │ │ Notifications│ │
│ └──────┬───────┘ │ │ └──────┬───────┘ │ │ └──────────────┘ │
│ │ │ │ │ │ └────────────────────────┘
│ ▼ │ │ ▼ │
│ ┌──────────────┐ │ │ ┌──────────────┐ │
│ │ Individual │ │ │ │ Deduplication│ │
│ │ Master │◄───┼──────┼────│ (SQL Merge) │ │
│ └──────────────┘ │ │ └──────────────┘ │
│ ┌──────────────┐ │ └────────────────────────┘
│ │ Firm Master │ │
│ └──────────────┘ │
│ ┌──────────────┐ │
│ │ Disclosures │ │
│ │ Sheets │ │
│ └──────────────┘ │
└────────────────────────┘
