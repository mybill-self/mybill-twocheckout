# 2Checkout (Verifone) for MyBill

Cards, PayPal and local payment methods worldwide through the 2Checkout (Verifone) ConvertPlus hosted checkout.

This is the official 2Checkout (Verifone) payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- 2Checkout (Verifone) website: https://www.2checkout.com
- 2Checkout (Verifone) API documentation: https://docs.2checkout.com/shopping-carts/convertplus/convertplus-buy-links-signature-for-dynamic-products

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, AUD, CAD, CHF, DKK, NOK, SEK, NZD, JPY, ZAR, BRL, MXN, INR, SGD, HKD, PLN, CZK, HUF, RON, TRY, AED and ILS

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **2Checkout (Verifone)** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the 2Checkout (Verifone) credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Merchant Code | text | Yes |
| Secret Key | password | Yes |
| Buy-link Secret Word | password | Yes |

- **Merchant Code** — In the 2Checkout Merchant Control Panel under Integrations > Webhooks & API.
- **Secret Key** — The API Secret Key from Integrations > Webhooks & API. Used for the REST API and to verify IPN signatures. Set the IPN URL to /webhooks/twocheckout on this site and enable the SHA256 IPN hash.
- **Buy-link Secret Word** — The Buy-link Secret Word from Integrations > Webhooks & API > Secret word. Used to sign ConvertPlus links. With test mode on, orders are placed as 2Checkout test orders.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-twocheckout/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
