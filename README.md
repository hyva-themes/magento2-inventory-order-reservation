# Stock for orders created through Magento's order API

An order you create through Magento's order API doesn't take any stock. This module fixes that.

With `Hyva_InventoryOrderReservation` installed, a client can ask for the stock of an order to be reserved or deducted, as if the order had been placed through the checkout. It does so once per order, also when a request is repeated or something fails halfway.

It's for anyone who creates orders over the API and then ships them: a point of sale, an ERP that books counter sales, a marketplace connector.

## What goes wrong without it

`POST /V1/orders` saves an order through the order repository. So does `PUT /V1/orders/create`; everything here applies to both. Magento treats that as *importing* an order, not as *placing* one. None of the stock steps of a placed order run:

- **With Magento Inventory (MSI)**, no `order_placed` reservation is written. A plugin on `OrderManagementInterface::place()` writes it. The checkout calls that method, but it has no REST route.
- **Without MSI**, the stock item isn't deducted. That only happens when a quote is submitted.

What you then see: the website's salable quantity stays too high by what you sold. Shipping the order doesn't correct it. With MSI, the shipment deducts the source and adds a compensating reservation, but the reservation it is meant to balance was never written.

Magento has known about this since 2020: [magento/inventory#3185](https://github.com/magento/inventory/issues/3185). Adobe has confirmed it twice.

## What the module does

It adds one yes-or-no attribute to the order: `reserve_stock`.

```http
POST /rest/V1/orders
{"entity": {"...": "...", "extension_attributes": {"reserve_stock": true}}}
```

Nothing changes for a client that doesn't send it. When a new order has it set, the module takes the order's stock:

- **On a store with MSI**, the companion package [`hyva-themes/magento2-inventory-order-reservation-msi`](https://github.com/hyva-themes/magento2-inventory-order-reservation-msi) places the `order_placed` reservation, one row per sku, for what the order still owes. A shipment, a cancellation or a manual compensation that came first is already in the reservations and isn't placed again.
- **On a store without MSI**, the module deducts the stock items by calling `StockManagement::registerProductsSale()`, the method the checkout calls when a quote is submitted.

## Installation

### Everything in one step

[`hyva-themes/magento2-api-gaps`](https://github.com/hyva-themes/magento2-api-gaps) installs this package, the MSI package and the packages for bundles, configurables and custom options. It works on any store, with or without MSI:

```sh
composer require hyva-themes/magento2-api-gaps
bin/magento setup:upgrade
```

### This package alone

```sh
composer require hyva-themes/magento2-inventory-order-reservation hyva-themes/magento2-inventory-order-reservation-msi
bin/magento setup:upgrade
```

On a store with MSI, you need the MSI package, [`hyva-themes/magento2-inventory-order-reservation-msi`](https://github.com/hyva-themes/magento2-inventory-order-reservation-msi). It holds everything that touches an MSI interface, and its module loads after the MSI modules. On a store without MSI it stays on disk and does nothing, so you can install both packages on every store. This package itself doesn't depend on MSI or on any other Hyvä package; without MSI it also works alone.

The packages don't need Hyvä POS. Any project that creates orders through Magento's API can use them.

### Updating with Hyvä POS

Hyvä POS (`Hyva_Pos`) plugs into the companion to assign the register's sources before a reservation is placed. Update the POS module and these packages together:

- An older `Hyva_Pos` with these 0.1 packages leaves that step out, because the class it plugs into moved to the companion.
- The new `Hyva_Pos` with these packages but without the companion leaves an MSI store's orders waiting until the companion is installed. The admin message tells you.

## Check that the store supports it

Magento refuses extension attributes that no module declares. So before you send `reserve_stock`, ask the store:

```http
GET /rest/V1/inventory/order-reservation
{"version": "0.1.0", "mode": "inventory", "attribute": "reserve_stock", "ready": true}
```

| Field | What it tells you |
|---|---|
| `version` | The package version Composer installed, such as `0.1.2`. `dev-main` for a branch install, `unknown` outside Composer. |
| `mode` | `inventory` when `Magento_InventorySales` is enabled, `legacy` otherwise. |
| `ready` | Whether taking stock works for the website of the store view in the request URL (`/rest/<store_code>/V1/...`). |
| `problem` | What is missing, as a sentence. Only there when `ready` is `false`. |
| `problem_code` | The same as a stable code for your client to act on. Only there when `ready` is `false`. |

For `ready` to be `true`:

- the handler for the mode is installed (with MSI, that is the companion package);
- with MSI, the MSI modules are enabled and the website is assigned to a stock.

Under `/rest/all/V1/...` the website is the admin website, which has no stock. With MSI, `ready` is `false` there.

The codes:

| `problem_code` | Meaning |
|---|---|
| `inventory_modules_missing` | MSI modules are disabled or missing |
| `handler_missing` | No handler for the mode. With MSI: the companion package. |
| `website_without_stock` | The website is assigned to no stock |

An older package doesn't send `problem_code`. Treat a missing code as an unknown problem.

A store whose website is assigned to no stock answers, for example:

```http
GET /rest/default/V1/inventory/order-reservation
{"version": "0.1.1", "mode": "inventory", "attribute": "reserve_stock", "ready": false, "problem": "Website \"base\" is assigned to no stock.", "problem_code": "website_without_stock"}
```

The route needs the ACL resource `Hyva_InventoryOrderReservation::capabilities`.

## How stock is taken exactly once

The module works in two steps: it first writes down what the order owes, then takes the stock. Keeping the two apart is what makes it safe to try again.

### Step 1: write down what the order owes

When the order is saved, the module writes one row per sku to the table `hyva_inventory_order_stock_registration`. Each row holds:

- the quantity ordered at that moment,
- the product type,
- the website and the stock that website sells from,
- the store's mode (MSI or legacy).

Later changes to the order never change these rows.

The stock is looked up with one query on `inventory_stock_sales_channel`, the table Magento's own website-to-stock lookup reads. Saving the order doesn't load anything from MSI.

While an order has rows waiting, this README calls the order *owed*.

### Step 2: take the stock

This runs after the order's own transaction is committed, under Magento's order lock (`OrderMutexInterface`, which opens a transaction and locks the order row with `SELECT … FOR UPDATE`).

- The stock write and the new state of each row are saved in that one transaction.
- If anything fails, all of it is rolled back and the order stays owed.
- If two processes handle the same order at once, the lock makes them run one after the other. The second finds nothing left to do.

All of this needs the sales tables and the inventory tables on one database connection. That is the case on every store since Magento removed the split database. The module checks it and refuses to take stock otherwise.

### What a row can end up as

| State | Meaning |
|---|---|
| Done by registration | The stock was written. |
| Done as balanced | The reservations already covered what the order owes. Nothing had to be written. |
| Done by compensation | MSI only. A manual compensation through `inventory:reservation:create-compensations` balanced the row. |
| Done by hand | `inventory:order-reservation:settle` closed the row without writing stock. |
| Refused | Something is wrong that placing a reservation can't fix. The reason is stored on the row. |

An order is complete once all its rows are done.

### Refused rows

A row is refused when placing a reservation would hide a problem. For example:

- more is reserved than the order owes;
- part of what is left is on another stock, because the website was assigned to another stock in the meantime;
- the store switched between MSI and legacy mode since the order was recorded.

A refusal like this doesn't count as a failed attempt. How to resolve it:

- **On an MSI stock**, make a manual compensation.
- **After a switch between MSI and legacy mode** there is nothing to compensate. Correct the stock by hand, then close the row with `inventory:order-reservation:settle <id>`.
- In both cases `inventory:order-reservation:run <id>` tries the row again.

A row is also refused when taking its stock has failed 24 times. The reason is then the last error, and the row keeps its attempt count.

## When something fails

A failed attempt is tried again in three ways:

1. **On the order's next save.** For most integrations an invoice or a shipment follows within seconds.
2. **By a cron job** that runs every five minutes and picks up orders that have been owed for more than two minutes.
3. **By hand**, with `bin/magento inventory:order-reservation:run`.

Each failure counts as an attempt. After 24, which is about two hours of cron runs, the module gives up and marks the order's owed rows as refused. Failing orders are tried after the others, so they never hold up the rest.

### The commands

Run each with `bin/magento`.

| Command | What it does |
|---|---|
| `inventory:order-reservation:list` | Shows which orders are owed or refused, and why the last attempt failed. |
| `inventory:order-reservation:run` | Tries the owed orders again. Skips refused ones, as the cron job does. |
| `inventory:order-reservation:run <id>` | Tries one order again, refused or not, and counts its attempts from zero. |
| `inventory:order-reservation:settle <id>` | Closes an order's owed and refused rows without writing stock. Use it after you corrected the stock by hand. Without MSI it is the only way to close a refused row, because there is no compensation command. |

### What the admin sees

A system message appears in the admin when an order has been owed for more than an hour, and right away for a refused row. The message, the listing and the run command show refused rows with their reason.

### A missing package doesn't refuse sales

A missing handler package or a disabled MSI module is a problem with the installation, not with the order. So:

- Orders sent with `reserve_stock` are still accepted.
- They stay owed, and no failed attempt is counted.
- The admin message, the listing and the capabilities route report the problem at once.
- Once it's fixed, the next run completes these orders with what they still owe.

Refusing sales because a package is missing on the server would be worse.

## Magento's repair tools

With MSI, the companion package hooks into Magento's `inventory:reservation:create-compensations` and `inventory:reservation:list-inconsistencies`:

- A manual compensation for an order this module tracks is checked against what the order still owes.
- The inconsistency listing leaves out skus this module still has to handle.

The [companion's README](https://github.com/hyva-themes/magento2-inventory-order-reservation-msi) has the rules.

## Without Magento Inventory

On a store without MSI the module deducts the stock item, the way the checkout does. After that, Magento's own legacy rules apply:

- **A cancellation** returns the quantity to stock only when "Set Items' Status to be In Stock When Order is Cancelled" is on (`cataloginventory/options/can_back_in_stock`, read by `CancelOrderItemObserver`; on by default).
- **A credit memo** returns the quantity only when it is set to return the items to stock.
- **A shipment** doesn't change the stock.

If the stock is taken after one of these already happened, the result is the same as for an order placed through the checkout.

### Selling the last units anyway

One case is special. Say backorders are off, and the shop sold the last units at the counter although the stock item couldn't cover them.

`registerProductsSale` then rejects the whole sale and deducts nothing. It does that for a storefront checkout too, but not for an admin order. The goods have already left the shop, so the module deducts every line the way an admin order does, without the quantity check. The line that wasn't covered goes below zero, which marks the item as out of stock.

With MSI, placing a reservation never fails on the quantity. So both modes end in the same state.

## Development

### Why no class here mentions MSI

This package installs on Magento with or without MSI, and `setup:di:compile` reads every constructor in both cases. A class that named an MSI type would break the compile on a store without MSI. So:

- The mode is read from the module list (`Model\InventoryPresence`).
- The website's stock is read from a single table.
- Everything that needs an MSI interface lives in the companion package.
- The handlers sit in a lazy map (`Magento\Framework\ObjectManager\TMap`) keyed by mode. The companion adds its handler to that map in its own `di.xml`.

### Tests

The unit tests run against the vendor directory of a Magento install:

```sh
MAGENTO_VENDOR_PATH=/path/to/magento/vendor/autoload.php php phpunit-10.phar
```

The integration tests run inside a development store, which they boot through `app/bootstrap.php`. They place orders for two skus from the Koti sample data (`bed-walnut-cane` and `bedding-linen-white`) and put their stock back after each test. Run them from the module's directory inside the store:

```sh
MAGENTO_ROOT=/var/www/html php phpunit-10.phar -c phpunit.integration.xml.dist
```

## License

This package is dual-licensed under the Open Software License (OSL 3.0) and the Academic Free License (AFL 3.0). You may choose either license.

- Copyright © 2026-present Hyvä Themes. All rights reserved.
- OSL 3.0 text: `LICENSE.txt` or http://opensource.org/licenses/osl-3.0.php.
- AFL 3.0 text: `LICENSE_AFL.txt` or http://opensource.org/licenses/afl-3.0.php.
