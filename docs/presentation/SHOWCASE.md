<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Cloud Server for Blesta"></p>

# HiTechCloud Cloud Server for Blesta: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Blesta packages backed by HiTechCloud Cloud Server, ordered and renewed for you.

Download: [PowerPoint](hitechcloud-blesta-cloudserver-en.pptx) · [PDF](hitechcloud-blesta-cloudserver-en.pdf)

## Sell cloud servers from the panel you already run

| Before | With this project |
| --- | --- |
| A paid cloud server waits until staff order it in another portal | addService places the order and pays it from your credit |
| A failed payment can turn into a second order | IDs are kept; a Pay upstream invoice button settles the open invoice |
| Customers open a ticket to restart a virtual machine | The HiTechCloud tab shows the service with power buttons |

## What the Blesta module does

<img src="images/features-en.png" alt="Order from addService; VM power; Renewal; Product import; Real suspension; Upgrade and cancel">

## From paid invoice to a running server

<img src="images/flow-en.png" alt="Service activated → Order sent → Credit payment → Server delivered">

## Inside the module folder

| Part | What it does |
| --- | --- |
| hitechcloud_cloudserver.php | Module class for this group, built on BaseModule of the core |
| config.json | Module name, version and description for Blesta |
| views/default/ | Account form, manage page with product import, actions tab |
| language/en_us/ | Interface texts |
| vendor/ (release zip) | hitechcloud-blesta-core and the HiTechCloud PHP SDK |

## Install on Blesta

1. Extract the release zip into components/modules/
2. Install the module, add an account with OTE sandbox and token
3. Use Import products, or create a package by hand
4. Review prices and activate the packages

```bash
cd /path/to/blesta
unzip hitechcloud-blesta-cloudserver-vX.Y.Z.zip \
  -d components/modules/

# Settings > Company > Modules > Available
#   install HiTechCloud Cloud Server
# add account: OTE sandbox, token hbuat_...
# manage page: Import products
```

## Check these before you sell

- **Not run in a real Blesta yet.** No Blesta licence was available. API calls ran on OTE; the Blesta side has unit tests with stubs. Try staging first
- **Requirements.** Blesta 5.x or 6.x, PHP 8.2+, a HiTechCloud account with a personal token and enough credit
- **Billed from creation.** HiTechCloud bills your account when the service is created. Withdrawing a cancellation is not possible through the API
- **VM calls not simulated on OTE.** Suspend was answered with 501 ote_not_simulated and reported as an error; it is not verified on production

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-blesta-cloudserver-en.pdf)
