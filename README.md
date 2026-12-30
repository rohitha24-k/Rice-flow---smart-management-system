# RiceFlow – Smart Payment Tracking System

A simple digital payment tracking solution designed to help small businesses manage customer purchases, payments, outstanding balances and collection records.

🔗 **Live App Demo:** https://www.appsheet.com/newshortcut/4e7b754b-fb4b-4e6f-8154-b4e144e3de48
**Note:** Please sign in using your Google account (Gmail) to access the application.
## About the Project

RiceFlow is a working prototype developed to address a real-world problem identified through conversations with small business owners.

Many small businesses still depend on handwritten notebooks and manual records to track customer payments. This makes it difficult to identify outstanding balances, verify collections and follow up on pending payments.

RiceFlow demonstrates how a simple digital system can make these activities easier to manage.

## The Problem

During discussions with a rice shop owner, I identified several challenges:

- Customer purchase and payment details are maintained in separate notebooks.
- Wholesale customers often pay in instalments.
- Collector records and shop records need to be compared manually.
- Reconciliation can take three to four hours or more.
- Identifying customers with high outstanding balances can be difficult.

## Proposed Solution

RiceFlow provides a centralised way to maintain customer and transaction information using Microsoft Excel and Google AppSheet.

## Key Features

- Customer management
- Rice item management
- Purchase and payment recording
- Customer-wise outstanding balance calculation
- Partial payment tracking
- Collector collection records
- Shop-side collection records
- Payment reconciliation
- High outstanding balance alerts

## Technologies Used

- Microsoft Excel – Data storage and calculations
- Google AppSheet – No-code mobile application development

## How It Works

1. Customer details are maintained in the customer table.
2. Purchases are recorded against individual customers.
3. Payments and collections are entered into the system.
4. Outstanding balances are calculated using purchase and payment records.
5. Collector and shop records are compared through the reconciliation section.
6. High outstanding balances are highlighted for attention.

## Database Structure

The Excel database contains seven tables:

| Table | Purpose |
|---|---|
| Customers | Customer information and outstanding balances |
| Rice_Items | Rice product details |
| Purchases | Customer purchase transactions |
| Payments | Payment details and history |
| Collector_Records | Payments recorded by the collector |
| Shop_Records | Payments entered in shop records |
| Reconciliation | Comparison of collector and shop records |

## Current Status

RiceFlow is a working prototype developed around the workflow of a wholesale and retail rice shop.

The current version demonstrates customer management, payment tracking, outstanding balance calculations and collection reconciliation.

The concept can be adapted to other small businesses by adding their specific payment workflows and reminder rules.

## Project Objective

The objective is to reduce dependence on manual record-checking, improve visibility into outstanding payments and help small business owners make better-informed decisions.

---

Created as part of the SmartDocs – Go Find a Real Problem Challenge.
