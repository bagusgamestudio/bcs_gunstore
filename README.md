# bcs_gunstore

Ownable gun stores for FiveM, fully integrated with **ox_inventory**. Browsing and
buying happens inside the native ox_inventory shop UI — there is **no standalone NUI**.
Stores can be created/edited/deleted in-game by admins, purchased by players, and
managed by their owners (stock, prices, name, blip).

## Features

- 🛒 **Native ox_inventory shop** – players browse stock and buy weapons/ammo in the
  normal inventory shop window, with live stock counts.
- 🏪 **Ownable** – any player can buy an unowned store; admins can also hand ownership
  to a player directly.
- 🛠️ **In-game admin editor (CRUD)** – create stores with a placement tool, edit
  settings/owner/blip, move them, or delete them.
- 💼 **In-game owner manager** – stock up, set per-item prices, restock, rename the
  store (the blip name follows the store name), change the blip color/sprite/scale,
  and withdraw earnings.
- 💰 **Revenue routing** – every sale credits the store's balance, which the owner
  withdraws. Stock is persisted to the database.
- 🔌 **Framework bridge** – works on **Qbox (qbx)**, **QBCore (qb)** and **ESX**
  (auto-detected). Add more frameworks under `bridge/`.

## Dependencies

- [ox_lib](https://github.com/overextended/ox_lib)
- [ox_inventory](https://github.com/overextended/ox_inventory)
- [oxmysql](https://github.com/overextended/oxmysql)
- [ox_target](https://github.com/overextended/ox_target) *(optional — falls back to a
  marker + keypress if not present; toggle with `Config.useTarget`)*

## Installation

1. Drop the `bcs_gunstore` folder into your resources.
2. Import the database schema:
   ```
   mysql -u <user> -p <database> < sql/bcs_gunstore.sql
   ```
   (or import `sql/bcs_gunstore.sql` via HeidiSQL / phpMyAdmin).
3. Add to your `server.cfg` **after** your framework, ox_lib and ox_inventory:
   ```
   ensure bcs_gunstore
   ```
4. (Optional) Review `config/config.lua` — framework is auto-detected, but you can
   force it, change the currency item, blip defaults, starter catalogue, item
   whitelist, etc.

## Usage

### Admins
- Run **`/gunstore`** (command name is configurable) to open the admin menu.
  - **Create a store** – enters placement mode. Walk to where you want the store and
    press **E** to place (**Backspace** cancels), then fill in name / price / blip.
  - **All gun stores** – pick any store to edit its settings, manage stock, move it to
    your position, set/clear the owner, or delete it.
- Admin status comes from the framework bridge (`isPlayerAdmin`) or the ACE
  permission `bcs_gunstore.admin` (configurable).

### Players
- Approach a store (ox_target or the **[E]** prompt) and choose:
  - **Browse store** – opens the ox_inventory shop to buy.
  - **Buy this store** – appears when the store is unowned and for sale.

### Owners
- Approach your store and choose **Manage store**:
  - **Stock & prices** – **Add item** lets you pick a weapon/ammo from your own
    inventory (no typing item names) and set its price. **Restock** then moves the
    actual items out of your inventory into the store (see `Config.RestockFromSystem`).
    You can also reprice or remove items.
  - **Edit name & blip** – rename the store (blip name updates) and change the blip
    color/sprite/scale.
  - **Earnings** – withdraw the money your store has made.

> Store purchases and withdrawals use `Config.purchaseAccount` / `Config.withdrawAccount`
> (default **bank**). Item purchases inside the shop use the ox_inventory `Config.currency`
> item (default `money`).

## How the ox_inventory integration works

Each store is registered at runtime as an ox_inventory shop via
`exports.ox_inventory:RegisterShop('bcs_gunstore_<id>', { name, inventory })`, with no
fixed `locations` so this resource controls the blip/interaction itself. Opening uses
`exports.ox_inventory:openInventory('shop', { type = 'bcs_gunstore_<id>' })`.

Revenue and stock are handled with a `buyItem` hook
(`exports.ox_inventory:registerHook('buyItem', ...)`): on each purchase the store
balance is increased, the item stock is decremented, and both are saved to the
database. Re-stocking re-registers the shop so customers see the updated inventory.

## Item names

Items must be valid ox_inventory items. Weapons use the uppercase game name
(`WEAPON_PISTOL`), ammo uses the ox_inventory item name (`ammo-9`, `ammo-rifle`, …).
Use `Config.allowedItems` to restrict what owners may stock.

## Adding another framework

Create `bridge/<name>/client.lua` and `bridge/<name>/server.lua` following the
existing files, implement the same global functions (`getPlayerIdentifier`,
`isPlayerAdmin`, `GetPlayerMoney`, `RemovePlayerMoney`, `AddPlayerMoney`,
`getPlayerName`, …), add them to `fxmanifest.lua`, and add the detection branch in
`init.lua`.
