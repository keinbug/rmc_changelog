# 📋 FiveM Changelog

Automatisch generiert aus `/home/FiveM` — stündlich aktualisiert.

## 2026-12-06 21:23 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[manuell_start]/es_extended/shared/config/main.lua`
```diff
-Config.Multichar = GetResourceState("ks-multicharacter") ~= "missing"
+Config.Multichar = GetResourceState("rmc_charsystem") ~= "missing"
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-06T17:00:57Z","webhooks":{"einreise":{"webhookId":"1552971088328392714","url":"https://discord.com/api/webhooks/1552971088328392714/***","channelId":"1552971085937381431"},"staff":{"webhookId":"1552971123233394708","url":"https://discord.com/
+{"webhooks":{"faction":{"webhookId":"1551161573194731652","channelId":"1551161570439208960","url":"https://discord.com/api/webhooks/1551161573194731652/***"},"chopshop":{"webhookId":"1552971074814218312","channelId":"1552971071882399744","url":"https://discord.com/api/webhooks/1552971074814218312/*
```

## 2026-12-06 20:23 Uhr
**+78** neu · **~0** geändert · **-27** gelöscht
`+ resources/[selfcode]/rmc_charsystem/bridge/client/appearance.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/bridge/client/custom.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/bridge/client/framework.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/bridge/server/esx.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/client/creator.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/client/execution.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/client/intro.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/client/main.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/client/register.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/config_server.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/data/nationalities.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/css/creator.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/css/execution.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/css/fonts.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/css/intro.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/css/style.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/index.html`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/js/app.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/js/creator.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/js/execution.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/js/intro.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/music/README.txt`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/music/music.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/LICENSE.txt`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/alarm.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/cabin.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/chime.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/engine.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/falling.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/heartbeat.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/hospital.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/impact.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/prison_buzzer.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/prison_gate.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/prison_gate_slam.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/prison_radio.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/prison_steps.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/prison_walk.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/prison_wind.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/screams.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/screams2.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/sounds/tinnitus.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/voice/README.txt`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/install/README.md`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/locales/de.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/locales/en.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/server/logs.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/server/main.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/shared/framework.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/shared/locale.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/README.md`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/client/boxing.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/client/creator.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/client/exercise.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/client/lift.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/client/main.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/client/membership.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/client/stats.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/config/config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/config/creator.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/config/locale_de.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/config/locations.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/config/machines.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/config/membership.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/config/stats.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/html/app.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/html/index.html`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/html/style.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/install/tms_gym.sql`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/server/creator.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/server/exports.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/server/main.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/server/membership.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/server/stats.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/tms-gym/shared/utils.lua`
```diff
+ Neue Datei
```
`− resources/[esx_addons]/ks-multicharacter/.fxap`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-checker/ks-framework.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-configs/ks-config.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-configs/ks-config.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-configs/ks-open-client.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-configs/ks-open-server.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-configs/ks-sql-slots.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-source/ks-client.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-source/ks-server.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-sql/ks-only-esx.sql`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-files/ksArrows.svg`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-files/ksChDate.svg`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-files/ksChEmpty.svg`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-files/ksChGender.svg`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-files/ksChLock.svg`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-files/ksChPremium.svg`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-files/ksChSel.svg`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-files/ksChSelect.svg`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-files/ksDel.svg`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-files/ksFemale.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-files/ksMale.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-files/ksPlay.svg`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-interface.html`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-scripts/ks-script.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-styles/ks-style.css`
```diff
- Gelöscht
```
`− resources/[esx_addons]/ks-multicharacter/ks-libs-web/ks-styles/ks-style_px.css`
```diff
- Gelöscht
```

## 2026-12-06 18:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-06T12:29:49Z","webhooks":{"esx_chat":{"webhookId":"1557386337580220497","channelId":"1557386335512305664","url":"https://discord.com/api/webhooks/1557386337580220497/***"},"adminjail":{"webhookId":"1551161578009796630","channelId":"1551161575
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-06T17:00:57Z","webhooks":{"einreise":{"webhookId":"1552971088328392714","url":"https://discord.com/api/webhooks/1552971088328392714/***","channelId":"1552971085937381431"},"staff":{"webhookId":"1552971123233394708","url":"https://discord.com/
```

## 2026-12-06 14:23 Uhr
**+83** neu · **~1** geändert · **-0** gelöscht
`+ resources/[cd]/cd_garage/html/images/vehicles/aleutianxl.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/batic.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/benefacgt.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/brkout.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/caracara6x6.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/comets2c.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/emsbuffalo4.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/emscara.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/emspmp.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/killereuros.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/killerr8.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/killersentinel5.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/komodai.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/kurumac.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/mxls.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/nkscout.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/onx_poldom.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/patriots.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/patriots2.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/senhart.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/severo.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/sp1.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/sp4.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/sp8.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/spb.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/spb1.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/sultanrsv8.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/t20gtr.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/tempestafr.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/tgrcara.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/toros2.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/trubuffalo2widebody.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/trubuffalowidebody.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/umkbuffalowidebody.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/vigerozxwb.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/vigremake.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/xls_grovados.webp`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_garage/html/images/vehicles/zx10r.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/client/main.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/html/app.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/html/index.html`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/aleutianxl.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/batic.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/benefacgt.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/brkout.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/caracara6x6.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/comets2c.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/emsbuffalo4.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/emscara.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/emspmp.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/killereuros.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/killerr8.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/killersentinel5.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/komodai.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/kurumac.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/mxls.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/nkscout.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/onx_poldom.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/patriots.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/patriots2.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/senhart.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/severo.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/sp1.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/sp4.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/sp8.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/spb.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/spb1.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/sultanrsv8.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/t20gtr.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/tempestafr.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/tgrcara.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/toros2.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/trubuffalo2widebody.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/trubuffalowidebody.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/umkbuffalowidebody.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/vigerozxwb.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/vigremake.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/xls_grovados.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/output/zx10r.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/server/files.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_carphotos/server/main.lua`
```diff
+ Neue Datei
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"joinleave":{"webhookId":"1570427416076091415","url":"https://discord.com/api/webhooks/1570427416076091415/***","channelId":"1570427413605781594"},"support":{"webhookId":"1552971101741654046","url":"https://discord.com/api/webhooks/1552971101741654046/***","channelId":"1552971099317211
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-06T12:29:49Z","webhooks":{"esx_chat":{"webhookId":"1557386337580220497","channelId":"1557386335512305664","url":"https://discord.com/api/webhooks/1557386337580220497/***"},"adminjail":{"webhookId":"1551161578009796630","channelId":"1551161575
```

## 2026-12-06 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-06T01:29:27Z","categoryId":"1551161549018759170","webhooks":{"support":{"channelId":"1552971099317211136","webhookId":"1552971101741654046","url":"https://discord.com/api/webhooks/1552971101741654046/***"},"joinleave":{"channelId":"1570427413605781594","webhookId":"15704274160
+{"webhooks":{"joinleave":{"webhookId":"1570427416076091415","url":"https://discord.com/api/webhooks/1570427416076091415/***","channelId":"1570427413605781594"},"support":{"webhookId":"1552971101741654046","url":"https://discord.com/api/webhooks/1552971101741654046/***","channelId":"1552971099317211
```

## 2026-12-06 03:24 Uhr
**+581** neu · **~1** geändert · **-0** gelöscht
`+ resources/[stream]/[cars]/onx-evp-a-shared/.fxap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/README.md`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/data/carcols_sirens.meta`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/data/carcols_sirens_ems.meta`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/data/carcols_sirens_fire.meta`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/data/vehicle_names.lua`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/data/vehiclelayouts.meta`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/data/vehiclelayouts_fire.meta`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/data/vehicleweapons_ems.meta`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/data/vehicleweapons_pol.meta`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ac_mods/onx_amb_m_ac_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ac_mods/onx_amb_m_ac_2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ac_mods/onx_amb_m_ac_3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ac_mods/onx_amb_m_ac_3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ant_mods/onx_ambt1a_m_ant1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ant_mods/onx_ambt1a_m_ant2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ant_mods/onx_ambt1a_m_ant3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ant_mods/onx_ambt1b_m_ant1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ant_mods/onx_ambt1b_m_ant2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ant_mods/onx_ambt1b_m_ant3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ant_mods/onx_ambt3a_m_ant1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ant_mods/onx_ambt3a_m_ant2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_ant_mods/onx_ambt3a_m_ant3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_a0.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_a1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_a2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_a3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_a4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_a5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_a6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_a7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_a8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_a9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_b0.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_b3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_b4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_b5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_b6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_b7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_b8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_b9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_c0.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_c1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_c2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_c3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_c4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_c5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_c6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_c7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_c8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1a_m_csign_c9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_a0.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_a1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_a2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_a3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_a4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_a5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_a6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_a7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_a8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_a9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_b0.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_b3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_b4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_b5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_b6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_b7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_b8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_b9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_c0.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_c1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_c2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_c3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_c4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_c5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_c6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_c7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_c8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt1b_m_csign_c9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_a0.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_a1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_a2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_a3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_a4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_a5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_a6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_a7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_a8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_a9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_b0.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_b3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_b4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_b5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_b6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_b7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_b8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_b9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_c0.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_c1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_c2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_c3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_c4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_c5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_c6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_c7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_c8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_csign_mods/onx_ambt3a_m_csign_c9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_gurney_mods/onx_m_gurney_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_gurney_mods/onx_m_gurney_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_gurney_mods/onx_m_loaderhook_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_medequip_mods/onx_ems_m_hmon_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_lsfd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_lsfd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_mrsa1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_mrsa2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_mzmc1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_mzmc2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_phmc1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_phmc2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_safr1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_safr2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_sama1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_sama2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_tbcc1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_ems_m_screen_mods/onx_ems_m_screen_tbcc2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ac_mods/onx_fire_ac_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ac_mods/onx_fire_ac_2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ant_wobble_mods/onx_fire_ant_wobble1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ant_wobble_mods/onx_fire_ant_wobble1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ant_wobble_mods/onx_fire_ant_wobble1c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ant_wobble_mods/onx_fire_ant_wobble1d.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ant_wobble_mods/onx_fire_ant_wobble1e.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ant_wobble_mods/onx_fire_ant_wobble2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ant_wobble_mods/onx_fire_ant_wobble2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ant_wobble_mods/onx_fire_ant_wobble2c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ant_wobble_mods/onx_fire_ant_wobble2d.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ant_wobble_mods/onx_fire_ant_wobble2e.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ant_wobble_mods/onx_fire_ant_wobble3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_ant_wobble_mods/onx_fire_ant_wobble3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_1_shared.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_2_chassis.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_3_chassis.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_4_chassis.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_4a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_4a_shared.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_4b_shared.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_4c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_5_chassis.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_5a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_outlet_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_outlet_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_bumpf_siren_1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_doors_connect.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_headlights_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_headlights_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_headlights_1c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_headlights_link1_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_headlights_link2_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_mirrors_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_mirrors_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_mirrors_2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_impulse_shared/onx_fire_steps.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_fire_shared_textures/vehicles_onx_fire_interior.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_alpr_mods/onx_pol_m_alpr_cam1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_alpr_mods/onx_pol_m_alpr_cam1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_alpr_mods/onx_pol_m_alpr_cam1c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_alpr_mods/onx_pol_m_alpr_cam2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_alpr_mods/onx_pol_m_alpr_cam2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_alpr_mods/onx_pol_m_alpr_cam2c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_alpr_mods/onx_pol_m_alpr_cam3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_alpr_mods/onx_pol_m_alpr_cam3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_alpr_mods/onx_pol_m_alpr_cam3c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_ant_wobble_mods/onx_pol_m_ant_wobble1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_ant_wobble_mods/onx_pol_m_ant_wobble1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_ant_wobble_mods/onx_pol_m_ant_wobble1c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_ant_wobble_mods/onx_pol_m_ant_wobble1d.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_ant_wobble_mods/onx_pol_m_ant_wobble1e.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_ant_wobble_mods/onx_pol_m_ant_wobble2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_ant_wobble_mods/onx_pol_m_ant_wobble2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_ant_wobble_mods/onx_pol_m_ant_wobble2c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_ant_wobble_mods/onx_pol_m_ant_wobble2d.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_ant_wobble_mods/onx_pol_m_ant_wobble2e.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_ant_wobble_mods/onx_pol_m_ant_wobble3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_ant_wobble_mods/onx_pol_m_ant_wobble3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_cons_ext_mods/onx_pol_m_conmod_a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_cons_ext_mods/onx_pol_m_conmod_acs.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_cons_ext_mods/onx_pol_m_conmod_as.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_cons_ext_mods/onx_pol_m_conmod_c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_cons_ext_mods/onx_pol_m_conmod_ca.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_cons_ext_mods/onx_pol_m_conmod_cas.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_cons_ext_mods/onx_pol_m_conmod_s.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_cons_ext_mods/onx_pol_m_conmod_sa.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_cons_ext_mods/onx_pol_m_conmod_sca.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_console_mods/onx_pol_m_con1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_console_mods/onx_pol_m_con1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_console_mods/onx_pol_m_con1c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_console_mods/onx_pol_m_con2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_console_mods/onx_pol_m_con2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_console_mods/onx_pol_m_con2c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_console_mods/onx_pol_m_con3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_console_mods/onx_pol_m_con3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_console_mods/onx_pol_m_con3c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_dashcam_mods/onx_pol_m_dashcam.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gun_c_d.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gun_c_p.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gun_c_r.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gun_c_t.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gun_s_d.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gun_s_p.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gun_s_r.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gun_s_t.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gunrack_c_d.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gunrack_c_p.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gunrack_c_r.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gunrack_c_t.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gunrack_s_d.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gunrack_s_p.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gunrack_s_r.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_gun_mods/onx_pol_m_gunrack_s_t.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_radar_mods/onx_pol_m_radar.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_atv1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn2_xl_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn2_xl_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn2_xl_1c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn2_xl_2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn2_xl_2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn2_xl_2c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_l_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_l_1c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_l_2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_l_2c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_l_3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_l_3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_l_3c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_m_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_m_1c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_m_2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_m_2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_m_2c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_mdn_s_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_old1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_rambar_mods/onx_pol_m_ram_old_l_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_bc1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_bc2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_bcso1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_bcso2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_doc1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_doc2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_dpd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_dpd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_dppd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_dppd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_fib1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_fib2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_gssd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_gssd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_inapd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_inapd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_ls1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_ls2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_lsfd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_lsfd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_lspd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_lspd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_lssd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_lssd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_noose1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_noose2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_pbsd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_pbsd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_rhpd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_rhpd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_safr1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_safr2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_sahp1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_sahp2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_sama1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_sama2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_sasi1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_sasi2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_sasp1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_sasp2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_vwpd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_screen_mods/onx_pol_m_screen_vwpd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot2_dside_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot2_dside_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot2_dside_2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot2_dside_2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot2_dside_3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot2_dside_3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot2_pside_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot2_pside_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot2_pside_2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot2_pside_2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot2_pside_3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot2_pside_3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot3_dside1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot3_pside1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot_dside1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot_dside2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot_dside3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot_dside4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot_dside5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot_dside6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot_pside1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot_pside2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot_pside3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot_pside4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot_pside5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spot_pside6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spotarm2_dside_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spotarm2_dside_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spotarm2_dside_1c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spotarm_dside.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spotcont2_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spotrot2_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spotrot2_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spotrot_dside1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spotrot_dside2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_spotlight_mods/onx_pol_m_spotrot_dside3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_atv_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_sed_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_sed_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_sed_1b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_sed_1b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_sed_2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_sed_2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_sed_2b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_sed_2b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_sed_3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_sed_3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_sed_3b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_sed_3b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_1a1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_1b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_1b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_2a1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_2b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_2b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_3a1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_3b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_3b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_4a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_4a1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_4a2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_4b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_4b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_4b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_5a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_5a1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_5a2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_5b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_5b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_5b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_6a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_6a1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_6a2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_6b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_6b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_suv_6b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_1b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_1b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_2b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_2b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_3b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_3b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_4a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_4b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_4b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_4b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_5a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_5b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_5b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_5b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_6a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_6b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_6b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/stream/onx_pol_m_trunk_mods/onx_pol_m_draw_tru_6b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-a-shared/version.lua`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/.fxap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/README.md`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/data/carcols.meta`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/data/carvariations.meta`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/data/handling.meta`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/data/vehicles.meta`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/[onx_poldom_liv_mods]/onx_poldom_liv_lspd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/[onx_poldom_liv_mods]/onx_poldom_liv_lspd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/[onx_poldom_liv_mods]/onx_poldom_liv_lssd1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/[onx_poldom_liv_mods]/onx_poldom_liv_lssd2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/[onx_poldom_liv_mods]/onx_poldom_liv_sahp1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/[onx_poldom_liv_mods]/onx_poldom_liv_sahp2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom+hi.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_hi.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumf10.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumf2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumf3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumf4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumf5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumf6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumf7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumf8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumf9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumr2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumr3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumr4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_bumr5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_cover2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_cover3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_exh2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_exh3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_exh4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_exh5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_exh6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_fen3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_fen3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_fen4a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_fen4b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_flaps1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_flaps1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_flaps1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_flaps2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_flaps2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_flaps2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_flaps3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_flaps3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_flaps3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_grille10.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_grille11.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_grille12.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_grille2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_grille3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_grille4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_grille5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_grille6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_grille7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_grille8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_grille9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood10.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood11.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood12.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood13.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood14.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood15.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood16.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood17.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_hood9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_mirr2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_mirr2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_mirr3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_mirr3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_nocover.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing10.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing11.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing12.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing13.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing14.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing15.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing16.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing17.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing18.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing19.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing20.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_domgt_wing9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant10a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant11a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant11b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant4a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant5a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant6a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant6b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant7a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant8a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant9a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_ant9b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_a0.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_a1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_a2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_a3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_a4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_a5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_a6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_a7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_a8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_a9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_b0.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_b1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_b2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_b3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_b4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_b5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_b6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_b7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_b8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_b9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_c0.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_c1.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_c2.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_c3.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_c4.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_c5.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_c6.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_c7.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_c8.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_csign_c9.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet4a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet4b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet5a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet5b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet6a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet6b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet7a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet7b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet8a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_dsidet8b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet1a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet1b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet2a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet2b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet3a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet3b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet4a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet4b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet5a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet5b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet6a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet6b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet7a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet7b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet8a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/stream/[onx_poldom]/onx_poldom_mods/onx_poldom_psidet8b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[cars]/onx-evp-d-poldom/version.lua`
```diff
+ Neue Datei
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"joinleave":{"channelId":"1570427413605781594","url":"https://discord.com/api/webhooks/1570427416076091415/***","webhookId":"1570427416076091415"},"hotdog":{"channelId":"1474547082076622979","url":"https://discord.com/api/webhooks/1474547103081566412/***","webhookId":"14745471030815664
+{"updatedAt":"2026-12-06T01:29:27Z","categoryId":"1551161549018759170","webhooks":{"support":{"channelId":"1552971099317211136","webhookId":"1552971101741654046","url":"https://discord.com/api/webhooks/1552971101741654046/***"},"joinleave":{"channelId":"1570427413605781594","webhookId":"15704274160
```

## 2026-12-06 01:22 Uhr
**+5** neu · **~1** geändert · **-0** gelöscht
`+ resources/[manuell_start]/ox_inventory/web/images/blutabnahme_set.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/erstehilfe_set.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/kompresse.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/stabilisierungskit.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/verband.png`
```diff
+ Neue Datei
```
`~ resources/[manuell_start]/ox_inventory/web/images/propofol.png`
```diff
(Binärdatei / kein Text-Diff)
```

## 2026-12-06 00:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-05T17:01:21Z","webhooks":{"txadmin":{"channelId":"1552989823604756600","webhookId":"1552989826213617715","url":"https://discord.com/api/webhooks/1552989826213617715/***"},"faction":{"channelId":"1551161570439208960","webhookId":"1551161573194
+{"webhooks":{"joinleave":{"channelId":"1570427413605781594","url":"https://discord.com/api/webhooks/1570427416076091415/***","webhookId":"1570427416076091415"},"hotdog":{"channelId":"1474547082076622979","url":"https://discord.com/api/webhooks/1474547103081566412/***","webhookId":"14745471030815664
```

## 2026-12-05 23:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-    "lastBackup": 1796420641,
-            "backupFile": "banlist_22_28_30_11_2026.json",
-            "backupDate": "22_28_30_11_2026",
-            "backupTimestamp": 1796074112
-        },
-        {
-            "backupFile": "banlist_22_30_30_11_2026.json",
-            "backupDate": "22_30_30_11_2026",
-            "id": 11,
-            "backupTimestamp": 1796074237
```

## 2026-12-05 18:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-05T09:01:12Z","categoryId":"1551161549018759170","webhooks":{"freecam_photo":{"webhookId":"1551520460649406564","channelId":"1551519788675768410","url":"https://discord.com/api/webhooks/1551520460649406564/***"},"sozialstunden":{"webhookId":"1552971083731181709","channelId":"1
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-05T17:01:21Z","webhooks":{"txadmin":{"channelId":"1552989823604756600","webhookId":"1552989826213617715","url":"https://discord.com/api/webhooks/1552989826213617715/***"},"faction":{"channelId":"1551161570439208960","webhookId":"1551161573194
```

## 2026-12-05 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"sozialstunden":{"url":"https://discord.com/api/webhooks/1552971083731181709/***","webhookId":"1552971083731181709","channelId":"1552971081491419187"},"adminjail":{"url":"https://discord.com/api/webhooks/1551161578009796630/***","webhookId":"155116157
+{"updatedAt":"2026-12-05T09:01:12Z","categoryId":"1551161549018759170","webhooks":{"freecam_photo":{"webhookId":"1551520460649406564","channelId":"1551519788675768410","url":"https://discord.com/api/webhooks/1551520460649406564/***"},"sozialstunden":{"webhookId":"1552971083731181709","channelId":"1
```

## 2026-12-05 02:23 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[okok]/okokBanking/transactions.json`
```diff
-    "char3:5d9a7aa1b89a5c67108c44299d6b73c6e39c062c": [
-        {
-            "date": "2026/12/04 - 22:25:42",
-            "reason": "Kartenkauf: Gold Card",
-            "sender_identifier": "char3:5d9a7aa1b89a5c67108c44299d6b73c6e39c062c",
-            "sender_name": "Noah Anderson",
-            "receiver_name": "Bank (Kartenkauf)",
-            "type": "card_purchase",
-            "value": 300,
-            "receiver_identifier": "bank"
```
`~ resources/[selfcode]/rmc_core/data/sits.json`
```diff
-[{"id":"sit_1791572244_8861","x":1225.8873,"label":"Sit Chair 4","z":68.0417,"anim":"base","dict":"timetable@ron@ig_3_couch","h":255.6565,"y":-420.7482},{"id":"sit_1791572300_6917","x":1226.4694,"label":"Sit Chair 2","z":68.0817,"anim":"ig_5_p3_base","dict":"timetable@ron@ig_5_p3","h":271.1957,"y":
+[{"id":"sit_1791572244_8861","x":1225.8873,"label":"Sit Chair 4","z":68.0417,"anim":"base","dict":"timetable@ron@ig_3_couch","h":255.6565,"y":-420.7482},{"id":"sit_1791572300_6917","x":1226.4694,"label":"Sit Chair 2","z":68.0817,"anim":"ig_5_p3_base","dict":"timetable@ron@ig_5_p3","h":271.1957,"y":
```

## 2026-12-05 01:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/sits.json`
```diff
-[{"x":1225.8873,"y":-420.7482,"z":68.0417,"label":"Sit Chair 4","h":255.6565,"id":"sit_1791572244_8861","dict":"timetable@ron@ig_3_couch","anim":"base"},{"x":1226.4694,"y":-419.3795,"z":68.0817,"label":"Sit Chair 2","h":271.1957,"id":"sit_1791572300_6917","dict":"timetable@ron@ig_5_p3","anim":"ig_5
+[{"id":"sit_1791572244_8861","x":1225.8873,"label":"Sit Chair 4","z":68.0417,"anim":"base","dict":"timetable@ron@ig_3_couch","h":255.6565,"y":-420.7482},{"id":"sit_1791572300_6917","x":1226.4694,"label":"Sit Chair 2","z":68.0817,"anim":"ig_5_p3_base","dict":"timetable@ron@ig_5_p3","h":271.1957,"y":
```

## 2026-12-05 00:22 Uhr
**+168** neu · **~1** geändert · **-0** gelöscht
`+ resources/[t1ger]/t1ger_lib/.fxap`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/README.md`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/client/framework.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/client/minigames/drilling.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/client/modules/scaleforms.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/client/modules/target.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/client/modules/vehicleprops.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/client/utils.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/config.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/server/framework.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/server/modules/sharedaccount.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/server/modules/stash.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_lib/server/utils.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/.fxap`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/bridge/config.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/bridge/framework/client.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/bridge/framework/server.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/bridge/garage/client.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/bridge/garage/server.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/bridge/init.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/bridge/inventory/client.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/bridge/inventory/server.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/bridge/jobaccount/server.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/bridge/notification/client.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/bridge/notification/server.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/bridge/target/client.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/actions/flatbedtow.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/actions/flipvehicle.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/actions/impoundvehicle.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/actions/menu.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/actions/propemotes.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/actions/pushvehicle.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/actions/unlockvehicle.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/carjack.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/carlifts/class.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/carlifts/main.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/main.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/missions/breakdown.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/missions/carscrapping.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/missions/main.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/missions/roadsiderepair.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/repairs/body.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/repairs/functions.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/repairs/main.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/shop/admin.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/shop/billing.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/shop/main.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/shop/markers/boss.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/shop/markers/duty.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/shop/markers/garage.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/shop/markers/markers.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/shop/markers/storage.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/shop/markers/supplier.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/shop/markers/workbench.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/vehicledata/diagnostic.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/vehicledata/functions.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/vehicledata/main.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/vehicledata/patchkit.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/vehicledata/repair.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/vehicledata/servicehistory.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/client/workflow.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/bodyparts/t1ger_vehicledoor.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/bodyparts/t1ger_vehiclehood.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/bodyparts/t1ger_vehicletrunk.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/bodyparts/t1ger_vehiclewheel.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/bodyparts/t1ger_vehiclewindow.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_alternator.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_brakes.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_electricmotor.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_evbattery.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_fuelinjector.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_powersteeringpump.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_radiator.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_transmission.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_carjack.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_diagnostictool.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_fuelcan.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_jumpstarter.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_patchkit.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_repairkit.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_repairkit_adv.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_repairkit_tire.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_servicebook.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/acid.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/aluminium.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/brass.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/carbon_fiber.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/copper.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/electric_scrap.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/glass.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/plastic.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/rubber.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/scrap_metal.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/steel.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/synthetic_oil.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/props/t1ger_consign.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/props/t1ger_roadbarrier.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/props/t1ger_roadcone.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/props/t1ger_toolbox.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/props/t1ger_toolstrolley.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_airfilter.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_batterycoolant.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_brakefluid.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_brakepad.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_coolant.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_drivebelt.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_fuelfilter.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_hvwiring.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_oilfilter.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_sparkplugs.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_steeringfluid.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_tires.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_transmissionfluid.png`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/items.sql`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/ox_inventory.txt`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/items/qb-inventory.txt`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/install/main.sql`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/locales/en.json`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/server/billing.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/server/carlifts/class.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/server/carlifts/main.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/server/functions.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/server/hooks.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/server/main.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/server/missions.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/server/shop/class.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/server/shop/handler.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/server/shop/main.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/server/vehicledata.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/shared/config.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/shared/missions.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/shared/parts.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/shared/shop.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/shared/supplier.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/shared/workbench.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/web/assets/index-B_J93re8.js`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/web/assets/index-DH6_GD8x.css`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/web/favicon.ico`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanic/web/index.html`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/.fxap`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_airfilter.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_alternator.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_batterycoolant.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_brakefluid.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_brakepad.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_brakes.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_coolant.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_drivebelt.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_electricmotor.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_engine.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_evbattery.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_fuelfilter.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_fuelinjector.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_hvwiring.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_mechprops.ytyp`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_oil.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_oilfilter.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_powersteeringpump.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_radiator.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_sparkplugs.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_steeringfluid.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_tires.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_transmission.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_transmissionfluid.ydr`
```diff
+ Neue Datei
```
`+ resources/[t1ger]/t1ger_mechanicprops/versioncheck.lua`
```diff
+ Neue Datei
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"default":{"url":"https://discord.com/api/webhooks/1551161552537653269/***","channelId":"1551161550096699392","webhookId":"1551161552537653269"},"housing":{"url":"https://discord.com/api/webhooks/1570424984998912021/***","channelId":"1570424980183842916","webhookId":"157042498499891202
+{"categoryId":"1551161549018759170","webhooks":{"sozialstunden":{"url":"https://discord.com/api/webhooks/1552971083731181709/***","webhookId":"1552971083731181709","channelId":"1552971081491419187"},"adminjail":{"url":"https://discord.com/api/webhooks/1551161578009796630/***","webhookId":"155116157
```

## 2026-12-04 23:23 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
+    "lastBackup": 1796420641,
-        {
-            "backupFile": "banlist_22_26_29_11_2026.json",
-            "id": 11,
-            "backupDate": "22_26_29_11_2026",
-            "backupTimestamp": 1795987576
-        },
-        {
-            "backupFile": "banlist_22_28_29_11_2026.json",
-            "id": 11,
```
`~ resources/[okok]/okokBanking/transactions.json`
```diff
-    "char1:ed00a18aa373b82fda2a51a5f23d0c0567f13db9": [
+    "char3:5d9a7aa1b89a5c67108c44299d6b73c6e39c062c": [
-            "type": "withdraw",
-            "receiver_identifier": "cd_garage",
-            "sender_name": "Jayden Anderson",
-            "receiver_name": "cd_garage",
-            "date": "2026/09/16 - 20:15:27",
-            "value": 500,
-            "sender_identifier": "char1:ed00a18aa373b82fda2a51a5f23d0c0567f13db9",
-            "reason": "Fahrzeugrückgabegebühr"
```

## 2026-12-04 18:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-04T09:00:42Z","webhooks":{"faction":{"url":"https://discord.com/api/webhooks/1551161573194731652/***","webhookId":"1551161573194731652","channelId":"1551161570439208960"},"joinleave":{"url":"https://discord.com/api/webhooks/1570427416076091415/***","webhookId":"157042741607609
+{"webhooks":{"default":{"url":"https://discord.com/api/webhooks/1551161552537653269/***","channelId":"1551161550096699392","webhookId":"1551161552537653269"},"housing":{"url":"https://discord.com/api/webhooks/1570424984998912021/***","channelId":"1570424980183842916","webhookId":"157042498499891202
```

## 2026-12-04 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-04T05:32:28Z","webhooks":{"lager":{"webhookId":"1551161582942158879","channelId":"1551161580324921455","url":"https://discord.com/api/webhooks/1551161582942158879/***"},"txadmin":{"webhookId":"1552989826213617715","channelId":"155298982360475
+{"updatedAt":"2026-12-04T09:00:42Z","webhooks":{"faction":{"url":"https://discord.com/api/webhooks/1551161573194731652/***","webhookId":"1551161573194731652","channelId":"1551161570439208960"},"joinleave":{"url":"https://discord.com/api/webhooks/1570427416076091415/***","webhookId":"157042741607609
```

## 2026-12-04 07:22 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[okok]/okokBanking/transactions.json`
```diff
-    "char4:f6a7d1d68111745581e11c74b2f45c0a9822fca5": [
+    "char1:ed00a18aa373b82fda2a51a5f23d0c0567f13db9": [
-            "sender_identifier": "char4:f6a7d1d68111745581e11c74b2f45c0a9822fca5",
-            "receiver_name": "Bank (Kartenkauf)",
-            "type": "card_purchase",
-            "receiver_identifier": "bank",
-            "reason": "Kartenkauf: Gold Card",
-            "value": 300,
-            "date": "2026/11/11 - 21:03:10",
-            "sender_name": "Ashley Brooks"
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"doors":{"url":"https://discord.com/api/webhooks/1559665847771988080/***","channelId":"1559665845330907296","webhookId":"1559665847771988080"},"troll":{"url":"https://discord.com/api/webhooks/1552971107500433498/***","channelId":"1552971103910236172","webhookId":"1552971107500433498"},
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-04T05:32:28Z","webhooks":{"lager":{"webhookId":"1551161582942158879","channelId":"1551161580324921455","url":"https://discord.com/api/webhooks/1551161582942158879/***"},"txadmin":{"webhookId":"1552989826213617715","channelId":"155298982360475
```

## 2026-12-04 00:22 Uhr
**+9** neu · **~14** geändert · **-0** gelöscht
`+ backups/rmc_core-module-entfernt-20261203/client/naturkatastrophen.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_core-module-entfernt-20261203/config.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_core-module-entfernt-20261203/data/discord_webhooks.json`
```diff
+ Neue Datei
```
`+ backups/rmc_core-module-entfernt-20261203/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_core-module-entfernt-20261203/html/photo/index.html`
```diff
+ Neue Datei
```
`+ backups/rmc_core-module-entfernt-20261203/ox_inventory/items.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_core-module-entfernt-20261203/server/naturkatastrophen.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_core-module-entfernt-20261203/server/webhook_links.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_core-module-entfernt-20261203/tabellen_bell_changelog.sql`
```diff
+ Neue Datei
```
`~ resources/[manuell_start]/ox_inventory/data/items.lua`
```diff
-	["jammer"] = {
-		label = "Störsender",
-		weight = 2500,
-		stack = false,
-		close = true,
-		consume = 0,
-		description = "Mobiler Funk-Störsender. Benutzen, um ihn aufzustellen – stört den Funk im Umkreis.",
-		client = {
-			export = "rmc_core.useJammer",
-			image = "jammer.png",
```
`~ resources/[selfcode]/rmc_core/client/naturkatastrophen.lua`
```diff
+-- State kommt server-autoritativ.
+-- Initial-Fetch (Join / Resource-Restart)
```
`~ resources/[selfcode]/rmc_core/client/sperrzone.lua`
```diff
+-- Fahrzeug in das man gerade einsteigt, angehängte Fahrzeuge (Flatbed).
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
-            { key = 'bell',           name = 'klingel',         topic = 'Wohnungs-Klingel',                  label = 'Klingel' },
-Config.Bell = {
-    Enabled = true,
-    -- Command zum Öffnen des Creator-/Verwaltungsmenüs (nur Owner, siehe OwnerGroups)
-    CommandName = 'bell',
-    -- ESX-Gruppen, die /bell nutzen dürfen (NPCs anlegen/bearbeiten/löschen)
-    OwnerGroups = { owner = true },
-
-    -- Standard-Ped, wenn im Dialog nichts anderes angegeben wird
-    DefaultPedModel = 'a_m_y_business_01',
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-03T21:33:11Z","webhooks":{"versicherung":{"url":"https://discord.com/api/webhooks/1535733186921898004/***","webhookId":"1535733186921898004","channelId":"1535733166138990602"},"esx":{"url":"https://discord.com/api/webhooks/1557386326951592027
+{"webhooks":{"doors":{"url":"https://discord.com/api/webhooks/1559665847771988080/***","channelId":"1559665845330907296","webhookId":"1559665847771988080"},"troll":{"url":"https://discord.com/api/webhooks/1552971107500433498/***","channelId":"1552971103910236172","webhookId":"1552971107500433498"},
```
`~ resources/[selfcode]/rmc_core/fxmanifest.lua`
```diff
-    'html/photo/jammer.js',
-    'useJammer',
```
`~ resources/[selfcode]/rmc_core/html/photo/index.html`
```diff
-    <script src="jammer.js"></script>
```
`~ resources/[selfcode]/rmc_core/server/naturkatastrophen.lua`
```diff
+-- State wird server-autoritativ gehalten und an alle Clients gebroadcastet.
```
`~ resources/[selfcode]/rmc_core/server/webhook_links.lua`
```diff
-    bell           = 'https://discord.com/api/webhooks/1471556835994767400/***',
+--  Nutzung aus anderem Server-Code:  GetWebhookLink('afk')
+--  oder per Export:                  exports['rmc_core']:GetWebhook('afk')
```
`~ resources/[selfcode]/rmc_doors/client/main.lua`
```diff
-RegisterNetEvent('rmc_doors:rung', function(id, name, allowed, near)
-    local cfg = Config.Bell or {}
-    local sound = type(cfg.Sound) == 'table' and cfg.Sound or {}
-    local soundName = sound.name or 'DOOR_BUZZ'
-    local soundSet = sound.set or 'MP_PLAYER_APARTMENT'
+local function bellGameSound()
+    local sound = type((Config.Bell or {}).Sound) == 'table' and Config.Bell.Sound or {}
+    return sound.name or 'DOOR_BUZZ', sound.set or 'MP_PLAYER_APARTMENT'
+end
+
```
`~ resources/[selfcode]/rmc_doors/config.lua`
```diff
+---   Mp3       eigener Klingelton aus dem Ordner audio/ (mp3 oder ogg). Ihn hören nur Spieler, die die Tür
+---             fernsteuern dürfen (Job/Rang oder eingetragener Charakter), und nur in der Nähe der Tür.
+---               File    Datei, false = stattdessen der GTA-Sound aus Sound
+---               Volume  Lautstärke direkt an der Tür (0.0 bis 1.0), wird mit der Entfernung leiser
+---               Range   Meter um die Tür, in denen man es hört; 0 = überall in voller Lautstärke
+---               Ringer  true = wer klingelt, hört den Ton ebenfalls
+---   Sound     GTA-Sound; wird benutzt, wenn Mp3.File = false ist oder die Datei nicht abgespielt werden kann
+    Mp3 = { File = 'audio/bell_sound.mp3', Volume = 0.6, Range = 60.0, Ringer = true },
```
`~ resources/[selfcode]/rmc_doors/fxmanifest.lua`
```diff
+    'audio/*.mp3',
+    'audio/*.ogg',
```
`~ resources/[selfcode]/rmc_doors/html/app.js`
```diff
+// Eigene Töne (Klingel): Datei liegt im Ressourcen-Ordner, z.B. audio/bell_sound.mp3.
+const sounds = {};
+let soundFailedAt = 0;
+
+// Datei fehlt oder lässt sich nicht abspielen: dem Client melden, der spielt dann den GTA-Sound.
+function soundFailed(file) {
+    const now = Date.now();
+    if (now - soundFailedAt < 1000) return;
+    soundFailedAt = now;
+    post('soundFailed', { file }).catch(() => {});
```
`~ resources/[selfcode]/rmc_doors/server/extras.lua`
```diff
-                TriggerClientEvent('rmc_doors:rung', target, id, door.name, allowed, near)
+                TriggerClientEvent('rmc_doors:rung', target, id, door.name, allowed, near, target == src)
```

## 2026-12-03 23:23 Uhr
**+5** neu · **~4** geändert · **-0** gelöscht
`+ backups/fahrzeugschaden-entfernt-20261203/owned_vehicles.sql`
```diff
+ Neue Datei
```
`+ backups/fahrzeugschaden-entfernt-20261203/rmc_core/config.lua`
```diff
+ Neue Datei
```
`+ backups/fahrzeugschaden-entfernt-20261203/rmc_core/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/doorkey.png`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_doors/audio/bell_sound.mp3`
```diff
+ Neue Datei
```
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-    "lastBackup": 1796247365,
-            "id": 11,
-            "backupDate": "22_22_28_11_2026",
-            "backupFile": "banlist_22_22_28_11_2026.json",
-            "backupTimestamp": 1795900947
-        },
-        {
-            "id": 11,
-            "backupDate": "22_24_28_11_2026",
-            "backupFile": "banlist_22_24_28_11_2026.json",
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
-Config.VehicleDamage = {
-    Enabled = true,
-    Notify = true,
-    PreventAutoRepair = true, -- kleine GTA-Selbstreparatur rückgängig machen (echte Werkstatt-Reparatur bleibt)
-
-    Collision = {
-        MinSpeedKmh = 45.0,       -- unter diesem Tempo kein Extra-Schaden
-        MinDropKmh = 22.0,        -- plötzlicher Temposverlust = Aufprall
-        EngineDamageScale = 1.35, -- extra Motorschaden je nach Aufprall
-        BodyDamageScale = 1.55,
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"esx":{"webhookId":"1557386326951592027","channelId":"1420103430562910370","url":"https://discord.com/api/webhooks/1557386326951592027/***"},"bell":{"webhookId":"1471556835994767400","channelId":"1471556817061544068","url":"https://discord.com/api/web
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-03T21:33:11Z","webhooks":{"versicherung":{"url":"https://discord.com/api/webhooks/1535733186921898004/***","webhookId":"1535733186921898004","channelId":"1535733166138990602"},"esx":{"url":"https://discord.com/api/webhooks/1557386326951592027
```
`~ resources/[selfcode]/rmc_core/fxmanifest.lua`
```diff
-    'IsVehicleWrecked',
```

## 2026-12-03 22:23 Uhr
**+4** neu · **~14** geändert · **-0** gelöscht
`+ resources/[selfcode]/rmc_doors/_backup_1.2.0.tar.gz`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_doors/client/debug.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_doors/server/extras.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_doors/server/schedule.lua`
```diff
+ Neue Datei
```
`~ resources/[manuell_start]/ox_inventory/data/items.lua`
```diff
+	-- rmc_doors: Schlüssel mit Metadata (doorKey = Schließung der Tür). Nicht stapelbar, damit jeder Schlüssel seine Schließung behält.
+	-- Benutzen = Fernbedienung für Türen, bei denen das im Tür-Editor eingeschaltet ist. consume = 0: wird nicht verbraucht.
+	["doorkey"] = {
+		label = "Schlüssel",
+		weight = 20,
+		stack = false,
+		close = true,
+		consume = 0,
+		description = "Ein Türschlüssel.",
+		client = {
```
`~ resources/[selfcode]/rmc_advent/client.lua`
```diff
-RegisterCommand(Config.Command, function()
-    if isOpen then closeCalendar() else OpenAdventCalendar() end
-end, false)
-
-if Config.OpenKey and Config.OpenKey ~= '' then
-    RegisterKeyMapping(Config.Command, 'Adventskalender öffnen', 'keyboard', Config.OpenKey)
-end
-
```
`~ resources/[selfcode]/rmc_advent/config.lua`
```diff
-Config.Command    = 'advent'
-Config.OpenKey    = 'F7'        -- Spieler können die Taste in den GTA-Einstellungen ändern ('' = keine Taste)
-
```
`~ resources/[selfcode]/rmc_doors/client/creator.lua`
```diff
+local outlinedTone = nil
+local editingId = nil
+local highlightToken = 0
+
+local TONES = {
+    free = { 224, 177, 92, 220 },
+    taken = { 235, 87, 87, 230 },
+    show = { 134, 239, 172, 230 },
+}
+    outlinedTone = nil
```
`~ resources/[selfcode]/rmc_doors/client/main.lua`
```diff
+    -- für client/creator.lua und client/debug.lua (gleiche Tabellen, keine Kopien)
+    doors = doors,
+    active = active,
+    'broken', 'bell',
+    if door.state ~= 1 and door.broken then
+        return Locale('broken_hint')
+    end
-    if door.hasPasscode then
-        openPasscode(door.id)
-        return
```
`~ resources/[selfcode]/rmc_doors/config.lua`
```diff
+--- Admin-Overlay: zeigt ID/Name/Status an Türen in der Nähe und markiert Türen ohne Eintrag.
+Config.DebugCommand = 'doordebug'
+--- true = Admins dürfen jede Tür schalten, egal was bei der Tür eingetragen ist.
+Config.AdminBypass = false
+
+--- Eigene Taste, die die nächste Tür / das nächste Tor schaltet. Funktioniert auch im Fahrzeug und mit ox_target.
+--- Default ist nur die Vorbelegung: jeder Spieler kann sie unter Einstellungen > Tastenbelegung > FiveM ändern.
+Config.UseKey = {
+    Enabled = true,
+    Default = 'O',
```
`~ resources/[selfcode]/rmc_doors/fxmanifest.lua`
```diff
-version '1.2.0'
+version '1.3.0'
+    'client/debug.lua',
+    'server/extras.lua',
+    'server/schedule.lua',
```
`~ resources/[selfcode]/rmc_doors/html/app.js`
```diff
-const app = document.getElementById('app');
-const passcode = document.getElementById('passcode');
-const listView = document.getElementById('list-view');
-const formView = document.getElementById('form-view');
-const listEl = document.getElementById('list');
-const emptyEl = document.getElementById('empty');
-const searchEl = document.getElementById('search');
-const jobsEl = document.getElementById('jobs');
-const itemsEl = document.getElementById('items');
-const leavesEl = document.getElementById('leaves');
```
`~ resources/[selfcode]/rmc_doors/html/index.html`
```diff
-                            <svg viewBox="0 0 24 24" aria-hidden="true">
+                            <svg viewBox="0 0 24 24" aria-hidden="true" fill="none">
+                        <select id="sort" class="pick" aria-label="Sortierung">
+                            <option value="name" data-i18n="ui_sort_name">Name</option>
+                            <option value="dist" data-i18n="ui_sort_dist">Entfernung</option>
+                            <option value="id" data-i18n="ui_sort_id">Neueste</option>
+                        </select>
+                        <select id="tag-filter" class="pick" aria-label="Gebäude"></select>
+
+                    <div class="filterbar">
```
`~ resources/[selfcode]/rmc_doors/html/style.css`
```diff
-    width: min(840px, 92vw);
-    height: min(680px, 88vh);
+    width: min(980px, 94vw);
+    height: min(740px, 90vh);
+/* ---------- 1.3.0: Filter, Sammelleiste, neue Formularteile ---------- */
+
+.pick {
+    height: 36px;
+    padding: 0 10px;
+    border-radius: 8px;
```
`~ resources/[selfcode]/rmc_doors/locales/de.lua`
```diff
-    ui_characters_hint = 'Ein Identifier pro Zeile',
+    ui_characters_hint = 'Identifier',
+    -- 1.3.0 -----------------------------------------------------------------
+    door_broken = 'Das Schloss ist aufgebrochen. Abschließen geht erst nach einer Reparatur (noch ca. %d Min.).',
+    broken_hint = 'Schloss aufgebrochen',
+    passcode_locked = 'Zu viele falsche Codes. Eingabe gesperrt für %d Sekunden.',
+    lockpick_no_police = 'Gerade ist es zu ruhig in der Stadt. Versuch es später.',
+    target_bell = 'Klingeln',
+    target_repair = 'Schloss reparieren',
+    key_use = 'Tür / Tor in der Nähe schalten',
```
`~ resources/[selfcode]/rmc_doors/locales/en.lua`
```diff
-    ui_characters_hint = 'One identifier per line',
+    ui_characters_hint = 'Identifier',
+    -- 1.3.0 -----------------------------------------------------------------
+    door_broken = 'The lock has been forced. It cannot be locked until it is repaired (about %d min left).',
+    broken_hint = 'Lock forced open',
+    passcode_locked = 'Too many wrong codes. Entry locked for %d seconds.',
+    lockpick_no_police = 'The city is too quiet right now. Try again later.',
+    target_bell = 'Ring bell',
+    target_repair = 'Repair lock',
+    key_use = 'Toggle nearby door / gate',
```
`~ resources/[selfcode]/rmc_doors/server/lockpick_skill.lua`
```diff
+-- Online-Spieler der angegebenen Jobs zählen (Mindest-Polizei).
+local function jobsOnline(jobs)
+    local count = 0
+    if type(jobs) ~= 'table' then return count end
+    for i = 1, #jobs do
+        local ok, list = pcall(ESX.GetExtendedPlayers, 'job', jobs[i])
+        if ok and type(list) == 'table' then
+            for _ in pairs(list) do count = count + 1 end
+        end
+    end
```
`~ resources/[selfcode]/rmc_doors/server/main.lua`
```diff
+local brokenTokens = {}
+local codeFails = {}   -- 'türId:identifier' -> { count, last, untilAt }
+local ringing = {}     -- türId -> os.time() des letzten Klingelns
+local setDoorState, scheduleSave
+
+-- Codes einer Tür: { code, label?, expires? (Unix-Zeit), uses? (Rest-Nutzungen, 0 = verbraucht) }.
+-- Abgelaufene und verbrauchte Codes bleiben in der Liste: so wird eine Tür, die nur einen Gast-Code hatte,
+-- nach dessen Ablauf nicht plötzlich für alle offen. legacy = altes Einzelfeld `passcode`.
+local function sanitizeCodes(raw, legacy)
+    local codes, seen = {}, {}
```

## 2026-12-03 21:23 Uhr
**+116** neu · **~2** geändert · **-154** gelöscht
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/.fxap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/_manifest.ymf`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/_manifest.ymf`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ybn/joahnni_bewo_col.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ybn/johanni_bewo_wrdl_col.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ycd/clip@tstudio_paleto_bewo.ycd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/joahnni_bewo_p2_window02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/joahnni_bewo_p3_window01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_asset_gframe01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_asset_gframe02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_asset_highlightlamp.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_asset_highlightlamp_b.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_billboard.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_billboard_logo.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_bld.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_bld_decal01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_bld_decal02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_helidecal.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_lod.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_parking01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_parking02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_railing.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_ramps.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_l_shell.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_lod.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det01_windows.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det02_container.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det03_pictures.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det04_floor.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det05_banners.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det06_stairs.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det07_beams.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det08_tuning_platforms.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det09_sides.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det10_spraybooth.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det11_overlay.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det12_wheelrack.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det13_cabin.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det14_cables01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det15_vents.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det16_cables02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det17_logos.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det18_neon_stripes.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det19_exits.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det20_bar.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det21_tvscreen.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det22_lampchains.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_lighproxy.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r2_det01_lockerroom.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r2_det02_office.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_bewo_r1_neon01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_bewo_r1_neon02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_bewo_r1_neon03.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_paleto_bewo_asset_dynofan.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_paleto_bewo_asset_ext_wheel.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_paleto_bewo_asset_sign01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_paleto_bewo_asset_sign01_b.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_paleto_bewo_asset_sign01_c.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_bikea.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_carlifta.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_ceilinglamp01a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_ceilinglamp03a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_colum01a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_doorframe01a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_ext_ramp01a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_gdoor1a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_gdoor2a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_mechbencha.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_neon1a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_neon2a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_podesta.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_postlifta.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_table01a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_tool_chest_01aa.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01aa.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01ba.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01ca.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01da.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01ea.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_wheel1a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_wheel2a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_wheel3a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ymap/johanni_bewo_ext_mapping.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ymap/johanni_bewo_occl.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytd/johanni_bewo_lod_txt.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytd/tstudio_bewo_asset_txt.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytd/tstudio_bewo_ext_txt.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytd/tstudio_bewo_lod_txt.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytd/tstudio_paleto_bewo_asset_anim.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytyp/johanni_bewo_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytyp/tstudio_bewo_asset.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytyp/tstudio_paleto_bewo_asset_anim.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_carpark04.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_cprk1.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_cprk1_d.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_glue_04.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_indust_02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_indust_02d_.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_struc1_slod_children.ydd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_terrain1_slod_children.ydd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_occl_10.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_rdprops_pb_p142_slod_children.ydd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_rdprops_pb_wire_em13.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_rdprops_pb_wspline133.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_roads_pb_4.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_02.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_02_1.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_02_strm_1.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_roads_pb.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_roads_pb_critical_4.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_roads_pb_critical_5.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_roads_pb_long_0.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_roads_pb_strm_4.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hi@hei_cs1_02_0.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hi@hei_cs1_02_1.ybn`
```diff
+ Neue Datei
```
`~ resources/[okok]/okokTuning/config.lua`
```diff
-            coords      = vector3(127.27, -3038.03, 7.25),
+            coords      = vector3(174.21, 6389.57, 31.42),
-            coords      = vector3(127.31, -3031.08, 7.25),
+            coords      = vector3(177.37, 6383.40, 31.42),
-            coords      = vector3(127.17, -3023.96, 7.25),
+            coords      = vector3(172.05, 6374.85, 31.42),
-            name        = "Benny Tuning",--Heli/LKW
+            name        = "Benny Tuning",--- 4
-            coords      = vector3(139.1, -2977.47, 6.56),
+            coords      = vector3(153.19, 6384.15, 31.42),
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-03T17:00:36Z","webhooks":{"lager":{"channelId":"1551161580324921455","url":"https://discord.com/api/webhooks/1551161582942158879/***","webhookId":"1551161582942158879"},"join":{"channelId":"1448120760391565352","url":"https://discord.com/api/
+{"categoryId":"1551161549018759170","webhooks":{"esx":{"webhookId":"1557386326951592027","channelId":"1420103430562910370","url":"https://discord.com/api/webhooks/1557386326951592027/***"},"bell":{"webhookId":"1471556835994767400","channelId":"1471556817061544068","url":"https://discord.com/api/web
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/.fxap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/_turbosaif_bennysd_manifest.ymf`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/hei_po1_08_critical_0.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/hei_po1_08_long_0.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/hei_po1_08_strm_0.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/hei_po1_08_strm_1.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/hei_po1_08_strm_2.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/hi@po1_08_2.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/hi@po1_08_3.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/po1_08_2.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/po1_08_3.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/po1_08_glue_001.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/po1_08_ground_02b_stp1_det.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/po1_08_wareh2_d_02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/po1_08_whouse_05.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/vanilla/po1_08_whouse_05_det_04.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ybn/turbosaif_bennysd_col.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ycd/clip@turbosaif_bennysd_screen_anim.ycd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennyd_wallart_01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennyd_wallart_02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennyd_wallart_03.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_carlifts.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_ceo_desk.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_ceo_furnit.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_chillarea_bar.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_chillarea_barwall.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_chillarea_floor.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_chillarea_leds.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_chillarea_stairs.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_door_frame.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_door_front.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_door_r.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_floor_decals.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_floor_leds.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_floor_refl.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_framework.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_garage_door.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_garage_frame.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_indoor_sign.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_lamp_framework.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_lamps.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_lamps1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_lamps2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_lamps3.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_lamps4.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_lamps5.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_lamps6.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_light_stands.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_lproxy.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_officewalls.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_outdoorramp.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_reception.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_roofwindows.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_screen_anim.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_screens.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_shell.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_shell_lod.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_vip_stool2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ydr/turbosaif_bennysd_wheel_rack.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ymap/turbosaif_bennys_docks_outdoor.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ytd/turbosaif_bennys_docks_lod_txt.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_bennys_docks/stream/ytyp/turbosaif_bennysd_int.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/.fxap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/client/teleport.lua`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/_manifest.ymf`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/_manifest.ymf`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ybn/tstudio_tuner_ext_col.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ybn/tstudio_tuner_int.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ycd/clip@tstudio_tuner_int.ycd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_bike.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_carlift.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_ceilinglamp01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_ceilinglamp02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_ceilinglamp03.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_colum01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_door_l.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_door_r.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_doorframe01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_ext_ramp01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_gdoor1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_gdoor2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_mechbench.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_neon1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_neon2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_neon3.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_neoncarwall.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_podest.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_postlift.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_table01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_tool_chest_01a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01b.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01c.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01d.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01e.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_wheel1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_wheel2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_wheel3.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_asset_wheelrack.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_ext_decals.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_ext_gframes.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_ext_ramps.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_ext_walls.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r00_shell.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r01_banners.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r01_beaming.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r01_cabin.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r01_container.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r01_decalset1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r01_det1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r01_lp.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r01_roofwindows.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r01_vents1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r02_det1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r03_det1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r04_de1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r04_decalset1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r04_lp.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r04_neonset1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r05_carelevator_lp.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ydr/tstudio_tuner_r05_carelevator_mirror.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ymap/tstudio_tuner_ext.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ymap/tstudio_tuner_ext_props.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ytd/tstudio_tuner_asset_txt.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ytd/tstudio_tuner_int_txt.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ytyp/tstudio_tuner_asset.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ytyp/tstudio_tuner_ext.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/custom/ytyp/tstudio_tuner_int.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ap1_01_b_7.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ap1_01_b_8.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ap1_01_b_ap1_01b_glue_02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ap1_01_b_fizzy_hd_ent_02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ap1_01_b_gm_grnd017f.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ap1_01_b_sidebit1f.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ap1_01_b_sidebit1f2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ap1_01_b_sidebit1vv.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ap1_occl_01.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ba_ap1_01b_graffiti.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ba_barriers_case6.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ba_case6_dixon.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ba_case6_forsale.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ba_case6_madonna.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ba_case6_solomun.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ba_case6_taleofus.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ba_mpbattleipl_strm_0.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/hei_ap1_01_a_strm_12.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/hei_ap1_01_b_strm_0.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/hi@ap1_01_b_0.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/ma@ap1_01_b_0.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_redstuner/stream/vanilla/tr_dlc_int_02_tr.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zpatch_mrpark_reds/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zpatch_mrpark_reds/stream/ba_mpbattleipl_strm_0.ymap`
```diff
- Gelöscht
```

## 2026-12-03 18:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"sperrzone":{"channelId":"1552971110457286766","webhookId":"1552971115209564220","url":"https://discord.com/api/webhooks/1552971115209564220/***"},"minijobs":{"channelId":"1570426349213188196","webhookId":"1570426351809335326","url":"https://discord.c
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-03T17:00:36Z","webhooks":{"lager":{"channelId":"1551161580324921455","url":"https://discord.com/api/webhooks/1551161582942158879/***","webhookId":"1551161582942158879"},"join":{"channelId":"1448120760391565352","url":"https://discord.com/api/
```

## 2026-12-03 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"hotdog":{"url":"https://discord.com/api/webhooks/1474547103081566412/***","channelId":"1474547082076622979","webhookId":"1474547103081566412"},"faction":{"url":"https://discord.com/api/webhooks/1551161573194731652/***","channelId":"1551161570439208960","webhookId":"1551161573194731652
+{"categoryId":"1551161549018759170","webhooks":{"sperrzone":{"channelId":"1552971110457286766","webhookId":"1552971115209564220","url":"https://discord.com/api/webhooks/1552971115209564220/***"},"minijobs":{"channelId":"1570426349213188196","webhookId":"1570426351809335326","url":"https://discord.c
```

## 2026-12-03 07:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-02T23:01:24Z","categoryId":"1551161549018759170","webhooks":{"minijobs":{"url":"https://discord.com/api/webhooks/1570426351809335326/***","webhookId":"1570426351809335326","channelId":"1570426349213188196"},"basicneeds":{"url":"https://discord.com/api/webhooks/1552971931869777
+{"webhooks":{"hotdog":{"url":"https://discord.com/api/webhooks/1474547103081566412/***","channelId":"1474547082076622979","webhookId":"1474547103081566412"},"faction":{"url":"https://discord.com/api/webhooks/1551161573194731652/***","channelId":"1551161570439208960","webhookId":"1551161573194731652
```

## 2026-12-03 00:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"hotdog":{"url":"https://discord.com/api/webhooks/1474547103081566412/***","channelId":"1474547082076622979","webhookId":"1474547103081566412"},"housing":{"url":"https://discord.com/api/webhooks/1570424984998912021/***","channelId":"1570424980183842916","webhookId":"1570424984998912021
+{"updatedAt":"2026-12-02T23:01:24Z","categoryId":"1551161549018759170","webhooks":{"minijobs":{"url":"https://discord.com/api/webhooks/1570426351809335326/***","webhookId":"1570426351809335326","channelId":"1570426349213188196"},"basicneeds":{"url":"https://discord.com/api/webhooks/1552971931869777
```

## 2026-12-02 23:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-    "lastBackup": 1796160804,
+    "lastBackup": 1796247365,
-            "backupDate": "22_19_27_11_2026",
-            "backupFile": "banlist_22_19_27_11_2026.json",
-            "backupTimestamp": 1795814362,
-            "id": 11
-        },
-        {
-            "backupDate": "22_21_27_11_2026",
-            "backupFile": "banlist_22_21_27_11_2026.json",
```

## 2026-12-02 21:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[okok]/okokBanking/transactions.json`
```diff
+    "char4:f6a7d1d68111745581e11c74b2f45c0a9822fca5": [
+        {
+            "sender_identifier": "char4:f6a7d1d68111745581e11c74b2f45c0a9822fca5",
+            "receiver_name": "Bank (Kartenkauf)",
+            "type": "card_purchase",
+            "receiver_identifier": "bank",
+            "reason": "Kartenkauf: Gold Card",
+            "value": 300,
+            "date": "2026/11/11 - 21:03:10",
+            "sender_name": "Ashley Brooks"
```

## 2026-12-02 18:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"esx_useractions":{"url":"https://discord.com/api/webhooks/1557386342755991582/***","webhookId":"1557386342755991582","channelId":"1557386339866120252"},"sozialstunden":{"url":"https://discord.com/api/webhooks/1552971083731181709/***","webhookId":"1552971083731181709","channelId":"1552
+{"webhooks":{"hotdog":{"url":"https://discord.com/api/webhooks/1474547103081566412/***","channelId":"1474547082076622979","webhookId":"1474547103081566412"},"housing":{"url":"https://discord.com/api/webhooks/1570424984998912021/***","channelId":"1570424980183842916","webhookId":"1570424984998912021
```

## 2026-12-02 13:23 Uhr
**+116** neu · **~1** geändert · **-0** gelöscht
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/.fxap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/ipl_loader.lua`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/_manifest.ymf`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/ammunation/tstudio_qx_ammunation_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/ammunation/tstudio_qx_ammunation_mlo2.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/jurassic/johanni_jurassic_int.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/lacima/tstudio_jhn_vw_estate_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/lsia/turbosaif_lsia_int.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/mrpd/tstudio_mrpd_int.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/mrpd/tstudio_mrpd_int_garage.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pearls/tstudio_jhn_resort_int_pearls_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pearls/tstudio_jhn_resort_int_villa_l_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pearls/tstudio_jhn_resort_int_villa_s_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pillbox/johanni_pillbox_md_e01_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pillbox/johanni_pillbox_md_e02_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pillbox/johanni_pillbox_md_e03_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pillbox/johanni_pillbox_md_eg_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_candystick01_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_candystick02_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_gift01_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_gift02_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_gift03_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_gift04_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_gift05_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_gift06_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_xmas_elf_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_xmas_nutcracker_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_xmas_pingiun_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_xmas_santa_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_xmas_teddy_int.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_xmas_asset_int.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/tropical_heights/johanni_skybar_lobby_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/tropical_heights/johanni_skybar_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/ushero/tstudio_jhn_ushero_lobby_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/ushero/tstudio_jhn_ushero_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/vmc/turbosaif_vmc_2floor_int.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/vmc/turbosaif_vmc_int.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ybn/tstudio_legionsquare_ext.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ybn/tstudio_legionsquare_xmas_frozenwater_col.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ybn/tstudio_mission_row_xmas_frozenwater_col.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ycd/clip@tstudio_legionsquare.ycd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_bazar01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_candystick01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_candystick02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_column01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_deer01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_deer02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_gift01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_gift02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_gift03.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_gift04.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_gift05.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_gift06.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_lamp01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_lamp02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_lantern01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_lantern02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_lantern03.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_santa_sleigh.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_sign01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_statue03.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_elf.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_gingerhouse.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_nutcracker.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_pingiun.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_santa.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_sleigh.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_teddy.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmassign.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_ext_xmasheartl.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_ext_xmasheartr.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_ext_xmasletter2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_ext_xmasletter5.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_lp.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_xmas_frozenwater.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_mission_row_xmas_frozenwater.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_parks_xmas_asset_gramophone.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_parks_xmas_asset_pillar_lights.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_parks_xmas_asset_text_lights.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr_gta_replacements/prop_palm_fan_03_a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr_gta_replacements/prop_palm_fan_03_b.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr_gta_replacements/prop_palm_fan_03_c.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr_gta_replacements/prop_palm_fan_04_d.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_01.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_01b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_02.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_03.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_03b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_03c.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_03d.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_03e.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_04.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_traffic_01a.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_traffic_01b.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_traffic_01d.yft`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/map1.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_legionsquare_ext.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_legionsquare_ext_bulbs.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_legionsquare_ext_lights.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_legionsquare_ext_props.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_lsextension_park1_bulbs.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_lsextension_park1_lights.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_lsextension_park2_bulbs.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_lsextension_park2_lights.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_mission_row_xmas_decorations_park01.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_mission_row_xmas_decorations_park02.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytd/tstudio_legionsquare_asset_santa_txt.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytd/tstudio_legionsquare_asset_txt.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytd/tstudio_legionsquare_xmas_asset_txt.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytd/tstudio_parks_xmas_txt.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytyp/tstudio_legionsquare_asset.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytyp/tstudio_legionsquare_asset_santa_sleigh.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytyp/tstudio_legionsquare_ext.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytyp/tstudio_legionsquare_xmas_asset.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytyp/tstudio_parks_xmas_assets.ytyp`
```diff
+ Neue Datei
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"minijobs":{"url":"https://discord.com/api/webhooks/1570426351809335326/***","webhookId":"1570426351809335326","channelId":"1570426349213188196"},"sperrzone":{"url":"https://discord.com/api/webhooks/1552971115209564220/***","webhookId":"15529711152095
+{"webhooks":{"esx_useractions":{"url":"https://discord.com/api/webhooks/1557386342755991582/***","webhookId":"1557386342755991582","channelId":"1557386339866120252"},"sozialstunden":{"url":"https://discord.com/api/webhooks/1552971083731181709/***","webhookId":"1552971083731181709","channelId":"1552
```
