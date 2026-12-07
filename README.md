# BTCPay Server for MyBill

Self-hosted Bitcoin and Lightning payments through your own BTCPay Server, with no middleman and no fees. Every invoice is confirmed against your server before it is marked paid.

This is the official BTCPay Server payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- BTCPay Server website: https://btcpayserver.org
- BTCPay Server API documentation: https://docs.btcpayserver.org/API/Greenfield/v1/

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, JPY, CHF, INR, SGD, ZAR, BRL and BDT

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **BTCPay Server** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the BTCPay Server credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| BTCPay Server URL | text | Yes |
| API Key | password | Yes |
| Store ID | text | Yes |
| Webhook Secret | password | No |
| Confirm after | select | No |

- **BTCPay Server URL** — Your instance, for example https://btcpay.example.com
- **API Key** — Account > API Keys. Needs the btcpay.store.cancreateinvoice and btcpay.store.canviewinvoices permissions.
- **Store ID** — From the store settings page URL in BTCPay.
- **Webhook Secret** — Optional. If set, the BTCPay-Sig header is verified. Invoices are always re-checked against your server either way.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-btcpay/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
