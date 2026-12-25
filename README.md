# qbx_npwd

**This is a compatibility resource that enables [npwd](https://github.com/project-error/npwd) to function properly with [qbx_core](https://github.com/Qbox-project/qbx_core). Please ensure that you have the latest *release* of [npwd](https://github.com/project-error/npwd) and [qbx_core](https://github.com/Qbox-project/qbx_core) installed**

## Installation Steps:
The Qbox txAdmin recipes already install the phone. Follow these steps to add it to an existing server.

1. Download this repository and place it in the `resources` directory. The folder must be named `qbx_npwd`
2. Download `npwd.zip` from the latest [npwd release](https://github.com/project-error/npwd/releases/latest) and place the `npwd` folder in the `resources` directory. It needs [pma-voice](https://github.com/AvarianKnight/pma-voice) and [screenshot-basic](https://github.com/citizenfx/screenshot-basic), or [screencapture](https://github.com/itschip/screencapture) instead of screenshot-basic
3. Run npwd's `import.sql` on your database
4. Replace `config.json` in the `npwd` folder with the `config.json` of this repository. Its `apps` list expects the latest releases of [npwd_qbx_mail](https://github.com/Qbox-project/npwd_qbx_mail/releases/latest) and [npwd_qbx_garages](https://github.com/Qbox-project/npwd_qbx_garages/releases/latest). Install them or remove them from the list. The garages app needs [qbx_garages](https://github.com/Qbox-project/qbx_garages), started before it. The mail app also needs the `player_mails` table from the recipe's [qbox.sql](https://github.com/Qbox-project/txAdminRecipe/blob/main/qbox.sql)
5. Add this to your `server.cfg`, after `qbx_core` and `ox_inventory` have been started:
    ```cfg
    set npwd:framework "qbx"
    ensure npwd_qbx_mail
    ensure npwd_qbx_garages
    ensure qbx_npwd
    ensure npwd
    ```

`qbx_core.sql` already creates the `phone_number` column that npwd uses. If your `players` table comes from QBCore, add the column yourself:

```sql
ALTER TABLE `players` ADD COLUMN IF NOT EXISTS `phone_number` VARCHAR(20) DEFAULT NULL;
```

## Other Features
1. Using the `phone` item in the inventory opens and closes the phone. ox_inventory does this on its own. Other phone items must be listed in `config.lua` and must not have a `consume` value in `ox_inventory/data/items.lua`. Using them opens the phone.
