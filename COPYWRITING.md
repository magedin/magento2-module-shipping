# MagedIn Shipping for Magento 2

Sales text for the product page. It is based on version 1.0.3: its code, documentation and tests. Prices, support terms and license terms are not here: they are defined on the website.

## Name and promise

- Name on the sales page: **MagedIn Shipping for Magento 2**
- SKU: None. It is not sold alone.
- Module name: `MagedIn_Shipping`
- Composer package: `magedin/module-shipping`
- Promise: **One place in the admin for every MagedIn shipping method.**

## The problem and who has it

Shipping methods of different extensions get lost in the long list of Magento.

- Every store with a MagedIn shipping method. Composer installs it together with them.

## Features and benefits

- The group "Delivery Methods by MagedIn Technology" in the delivery settings.
- The group is hidden while no MagedIn shipping method is installed.
- Texts in English and Brazilian Portuguese.

## How it works

1. Install a MagedIn shipping method, such as MagedIn Shipping Table Rates. Composer brings this module.
2. Open Stores > Configuration > Sales > Delivery Methods and find the group.

## Settings and defaults

There are no settings of its own.

## What people see

**Customer:** Nothing.

**Admin:** The group of shipping methods.

## Luma and Hyvä

Works with any theme. The module changes only the admin.

## Requirements and tested versions

- Magento 2 with the Magento Shipping module.

Tested: Magento Open Source 2.4.9 and 2.4.8-p5 with PHP 8.4, and 2.4.7-p10 with PHP 8.3.

Not tested: production mode, Adobe Commerce, a Composer installation in a real store.

## Installation and update

```
composer require magedin/module-shipping
bin/magento module:enable MagedIn_Shipping
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:clean
```

In production mode, also run `bin/magento setup:static-content:deploy` before cleaning the cache.

Nothing else to know before an update.

## Limits

- It has no shipping method of its own.

## Questions and answers

**Do I need to buy it?** No. It comes with the MagedIn shipping methods.

## SEO

Not applicable. This module has no product page.

## What changed in 1.0.3

- New: texts in Brazilian Portuguese.
- Fixed: the admin search showed code in the names of the delivery settings.
