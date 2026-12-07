# BTCPay Server integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `btcpay`
- Class: `Modules\PaymentGateways\Btcpay\BtcpayGateway`
- Installed path: `modules/payment-gateways/btcpay/BtcpayGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `server_url` (text), required — BTCPay Server URL. Your instance, for example https://btcpay.example.com
- `api_key` (password), required — API Key. Account > API Keys. Needs the btcpay.store.cancreateinvoice and btcpay.store.canviewinvoices permissions.
- `store_id` (text), required — Store ID. From the store settings page URL in BTCPay.
- `webhook_secret` (password) — Webhook Secret. Optional. If set, the BTCPay-Sig header is verified. Invoices are always re-checked against your server either way.
- `speed_policy` (select) — Confirm after

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
