---
title: "Calx order dashboard"
description: "An internal order dashboard I built for Calx, an online sticker print shop in Mexico, after its spreadsheet could no longer take new orders."
date: 2026-10-22
cover: "/blog/calx-dashboard/cover.jpg"
hero:
  src: "/blog/calx-dashboard/master-detail.jpg"
  alt: "The Calx order dashboard with one order expanded to show its product lines (demo data)"
stack:
  - React and TypeScript
  - AG Grid Enterprise
  - Chakra UI
  - AWS Amplify Gen2, AppSync and DynamoDB
  - AWS Cognito
  - AWS Lambda with the Serverless Framework
  - Google Sheets API
  - WooCommerce webhooks
---

[Calx](https://calx.mx/) is an online shop in Mexico that prints custom stickers, labels and QR codes. Every order starts in its WooCommerce store, but it still has to get a design approved, printed, cut and delivered before the client is happy. I built the internal dashboard that the team uses to move those orders along, and it has been working for some years now.

It's an internal tool full of client data, so every screenshot in this post uses demo data.

## At a glance

- **My role:** full stack developer. Only me.
- **Timeline:** first commit in April 2023, still in use. About 430 commits across the two repos.
- **Scope:** five Lambda endpoints, one dashboard, five roles.
- **How:** a WooCommerce webhook reaches a Lambda, the order lands in Google Sheets and DynamoDB, and AppSync subscriptions push changes live to the grid.
- **AI:** none in the project itself. Only lately, for some small changes and testing.
- **Code:** private, because it holds client data.

## From a spreadsheet to a live dashboard

The spreadsheet started to take so long to add a new record. With thousands of rows, it was impossible to add a new one.

The refactor I'm proudest of is how I went from only a spreadsheet to a dynamic and performant dashboard, with hundreds or thousands of orders, for many roles.

## How an order travels

Calx prints stickers, so an order has a process. It starts with the purchase at their front store (WooCommerce). Then the client has to send and approve the design, and it ends with the delivery. On the way, the order passes through departments like design, printing and delivery.

<svg viewBox="0 0 680 300" role="img" aria-label="Architecture diagram. Top row, a new order: the WooCommerce store sends a webhook to a Lambda that writes the order to Google Sheets and to DynamoDB. Bottom row, someone works on the order: the dashboard talks to a GraphQL API on AppSync, which stores changes in DynamoDB and pushes them live to every open dashboard." font-family="Open Sans, sans-serif" font-size="12" fill="currentColor">
<defs><marker id="calx-arrow" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L8 4L0 8z" fill="currentColor"/></marker></defs>
<text x="0" y="14" font-family="FiraCode, monospace" font-size="11" opacity="0.6">WHEN AN ORDER IS PLACED</text>
<g fill="none" stroke="currentColor" stroke-opacity="0.45">
<rect x="0" y="61" width="116" height="52" rx="6"/><rect x="190" y="61" width="140" height="52" rx="6" stroke="var(--palette-teal)" stroke-opacity="1" stroke-width="2"/><rect x="380" y="26" width="140" height="48" rx="6"/><rect x="380" y="100" width="140" height="48" rx="6"/>
</g>
<g text-anchor="middle">
<text x="58" y="84">WooCommerce</text><text x="58" y="100" opacity="0.6">the store</text>
<text x="260" y="84">Lambda</text><text x="260" y="100" opacity="0.6">Docker image</text>
<text x="450" y="47">Google Sheets</text><text x="450" y="63" opacity="0.6">Master and ProdLog</text>
<text x="450" y="121">DynamoDB</text><text x="450" y="137" opacity="0.6">what the dashboard reads</text>
</g>
<g stroke="currentColor" stroke-opacity="0.6" marker-end="url(#calx-arrow)" fill="none">
<path d="M118 87H188"/><path d="M332 87H356V50H378"/><path d="M356 87V124H378"/>
</g>
<text x="118" y="78" font-size="10" opacity="0.6">webhook</text>
<text x="0" y="192" font-family="FiraCode, monospace" font-size="11" opacity="0.6">WHEN SOMEONE WORKS ON THE ORDER</text>
<g fill="none" stroke="currentColor" stroke-opacity="0.45">
<rect x="0" y="204" width="116" height="52" rx="6" stroke="var(--palette-teal)" stroke-opacity="1" stroke-width="2"/><rect x="190" y="204" width="140" height="52" rx="6"/><rect x="380" y="204" width="140" height="52" rx="6"/>
</g>
<g text-anchor="middle">
<text x="58" y="227">Dashboard</text><text x="58" y="243" opacity="0.6">view set by role</text>
<text x="260" y="227">AppSync</text><text x="260" y="243" opacity="0.6">GraphQL API</text>
<text x="450" y="227">DynamoDB</text><text x="450" y="243" opacity="0.6">saves the change</text>
</g>
<g stroke="currentColor" stroke-opacity="0.6" marker-end="url(#calx-arrow)" fill="none">
<path d="M118 230H188"/><path d="M332 230H378"/><path d="M260 258V280H58V258" stroke-dasharray="4 3"/>
</g>
<text x="160" y="294" text-anchor="middle" font-size="10" opacity="0.6">pushed live to every open dashboard</text>
</svg>

The top row runs once per order. The bottom row runs every time someone edits one.

I moved the Lambdas to Docker images to increase the time and resources each one could take.

## Features

- **Orders and their products in one grid.** Each order is a row, and its products open underneath.
- **Status at a glance.** It's calculated from the order's dates, so nobody has to set it by hand.
- **A view for each role.** Every department sees only the columns and filters it needs.
- **Live changes.** An edit shows up on everyone's screen without a refresh.
- **Notifications.** A panel lists who changed what, so the next person in the process can pick the order up. For example, someone waiting for the final design can take it and start printing.
- **Search and filters** to find an order quickly among thousands.

![The notifications panel listing who changed which order, with the old and new values (demo data)](/blog/calx-dashboard/notifications.jpg)

## What broke

What broke was how everything connects and gets real-time changes while staying performant. At the beginning it was really hard to get everything in sync and performant.

## What's next

Keep expanding the dashboard, not by adding new features to the current one, but by adding a back office and business intelligence to analyze the data.

## Glossary

- **[AppSync](https://aws.amazon.com/appsync/):** an AWS service that runs a GraphQL API and pushes changes to every connected screen.
- **[Amplify Gen2](https://docs.amplify.aws/):** AWS tooling that defines the data model and the API in code.
- **[DynamoDB](https://aws.amazon.com/dynamodb/):** AWS's database, built to stay fast with thousands of records.
- **[Cognito](https://aws.amazon.com/cognito/) groups:** the login service. A user's group, such as design or finance, decides what they see.
- **Webhook:** a message the store sends by itself when something happens, here a new order.
- **[AG Grid](https://www.ag-grid.com/):** the table component, with expandable rows and per-column filters.
- **[Serverless Framework](https://www.serverless.com/):** the tool that deploys the Lambda functions.
