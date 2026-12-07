# 2Checkout (Verifone) integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `twocheckout`
- Class: `Modules\PaymentGateways\Twocheckout\TwocheckoutGateway`
- Installed path: `modules/payment-gateways/twocheckout/TwocheckoutGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `merchant_code` (text), required — Merchant Code. In the 2Checkout Merchant Control Panel under Integrations > Webhooks & API.
- `secret_key` (password), required — Secret Key. The API Secret Key from Integrations > Webhooks & API. Used for the REST API and to verify IPN signatures. Set the IPN URL to /webhooks/twocheckout on this site and enable the SHA256 IPN hash.
- `buy_link_secret` (password), required — Buy-link Secret Word. The Buy-link Secret Word from Integrations > Webhooks & API > Secret word. Used to sign ConvertPlus links. With test mode on, orders are placed as 2Checkout test orders.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
