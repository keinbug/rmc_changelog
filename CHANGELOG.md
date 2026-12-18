# 📋 FiveM Changelog

Automatisch generiert aus `/home/FiveM` — stündlich aktualisiert.

## 2026-12-19 00:23 Uhr
**+1** neu · **~5** geändert · **-0** gelöscht
`+ resources/[selfcode]/rmc_core/server/tennis.lua.bak-tennis-net-20261218`
```diff
+ Neue Datei
```
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-            "backupDate": "23_11_13_12_2026",
-            "backupTimestamp": 1797199873,
-            "backupFile": "banlist_23_11_13_12_2026.json"
-        },
-        {
-            "id": 11,
-            "backupDate": "23_13_13_12_2026",
+            "backupFile": "banlist_23_13_13_12_2026.json",
-            "backupFile": "banlist_23_13_13_12_2026.json"
+            "backupDate": "23_13_13_12_2026"
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-18T17:01:03Z","webhooks":{"esx_jobs":{"webhookId":"1557386364578955274","url":"https://discord.com/api/webhooks/1557386364578955274/***","channelId":"1557386361172918374"},"default":{"webhookId":"1551161552537653269","url":"https://discord.com/api/webhooks/1551161552537653269/
+{"categoryId":"1551161549018759170","webhooks":{"frak":{"channelId":"1552971094267527169","webhookId":"1552971096847028264","url":"https://discord.com/api/webhooks/1552971096847028264/***"},"esx_jobs":{"channelId":"1557386361172918374","webhookId":"1557386364578955274","url":"https://discord.com/ap
```
`~ resources/[selfcode]/rmc_core/server/tennis.lua`
```diff
-    local object = CreateObject(model, x, y, z, true, true, false)
-    if object == 0 or not DoesEntityExist(object) then return 0, 0 end
-    local timeout = GetGameTimer() + 2000
-    local netId = NetworkGetNetworkIdFromEntity(object)
+    -- Server-side CreateObject can return before the network object is registered.
+    -- NoOffset avoids the server RPC offset issue; allow replication time before
+    -- asking for the network ID.
+    local object = CreateObjectNoOffset(model, x, y, z, true, true, false)
+    if object == 0 or not DoesEntityExist(object) then
+        print(('[rmc_core:tennis] CreateObjectNoOffset failed: model=%s at %.2f, %.2f, %.2f'):format(model, x, y, z))
```

## 2026-12-18 23:23 Uhr
**+0** neu · **~3** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/drugs_creator/current_config.json`
```diff
-{"client":{"heightToSell":600,"sellUseWholeOcean":{"plane":true,"boat":true},"narcosModel":"g_m_y_salvaboss_01","narcosBlip":{"color":1,"sprite":480,"name":"Narcos","scale":1},"sellArea":{"plane":{"radius":5,"coords":{"z":39.51,"x":1602.84,"y":3207.02}},"boat":{"radius":1,"coords":{"z":39.51,"x":16
+{"client":{"heightToSell":600,"sellUseWholeOcean":{"plane":true,"boat":true},"alarmPoliceInBoat":true,"narcosBlip":{"color":1,"sprite":480,"name":"Narcos","scale":1},"sellArea":{"plane":{"radius":5,"coords":{"z":39.51,"x":1602.84,"y":3207.02}},"boat":{"radius":1,"coords":{"z":39.51,"x":1602.84,"y":
```

## 2026-12-18 22:23 Uhr
**+0** neu · **~3** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/drugs_creator/current_config.json`
```diff
-{"shared":{"npcSellingCommand":{"hasToSpawnPed":false,"enabled":false,"command":"selldrugs"},"npcSellingRestriction":{"selectedTerritories":[],"mode":"everywhere","customZones":[]},"enableAirplaneSell":false,"modules":{"textui":"none","dispatch":"codesign","progressbar":"ox_lib","logs":"jaksam"},"l
+{"client":{"heightToSell":600,"sellUseWholeOcean":{"plane":true,"boat":true},"narcosModel":"g_m_y_salvaboss_01","narcosBlip":{"color":1,"sprite":480,"name":"Narcos","scale":1},"sellArea":{"plane":{"radius":5,"coords":{"z":39.51,"x":1602.84,"y":3207.02}},"boat":{"radius":1,"coords":{"z":39.51,"x":16
```

## 2026-12-18 21:23 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```

## 2026-12-18 18:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"faction":{"channelId":"1551161570439208960","url":"https://discord.com/api/webhooks/1551161573194731652/***","webhookId":"1551161573194731652"},"freecam_photo":{"channelId":"1551519788675768410","url":"https://discord.com/api/webhooks/155152046064940
+{"updatedAt":"2026-12-18T17:01:03Z","webhooks":{"esx_jobs":{"webhookId":"1557386364578955274","url":"https://discord.com/api/webhooks/1557386364578955274/***","channelId":"1557386361172918374"},"default":{"webhookId":"1551161552537653269","url":"https://discord.com/api/webhooks/1551161552537653269/
```

## 2026-12-18 14:22 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[selfcode]/api_new/admins.json`
```diff
-  {
-    "$schema": 1,
-    "name": "RMC-Esel",
-    "master": false,
-    "password_hash": "$2a$11$.6UBPzjh3CxD02sQRnt1se.1S95xjzjnhY3CfI37cVFFb/gef1kGW",
-    "password_temporary": true,
-    "providers": {},
-    "permissions": [
-      "players.direct_message",
-      "players.warn",
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
-        midnight_elite = {
-            label = 'Midnight Elite',
-            blipColor = 27,      -- Lila
+        white_noire = {
+            label = 'White Noire',
+            blipColor = 2,       -- Gelb
```

## 2026-12-18 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-17T17:01:27Z","webhooks":{"esx_test":{"channelId":"1557386329686413342","webhookId":"1557386332483887194","url":"https://discord.com/api/webhooks/1557386332483887194/***"},"einreise":{"channelId":"1552971085937381431","webhookId":"1552971088328392714","url":"https://discord.co
+{"categoryId":"1551161549018759170","webhooks":{"faction":{"channelId":"1551161570439208960","url":"https://discord.com/api/webhooks/1551161573194731652/***","webhookId":"1551161573194731652"},"freecam_photo":{"channelId":"1551519788675768410","url":"https://discord.com/api/webhooks/155152046064940
```

## 2026-12-18 00:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-            "backupTimestamp": 1797113242,
-            "backupDate": "23_07_12_12_2026",
-            "backupFile": "banlist_23_07_12_12_2026.json"
-        },
-        {
-            "backupTimestamp": 1797113367,
-            "backupDate": "23_09_12_12_2026",
-            "id": 11,
-            "backupFile": "banlist_23_09_12_12_2026.json"
-        },
```

## 2026-12-17 18:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"esx_paycheck":{"webhookId":"1557386357381533816","url":"https://discord.com/api/webhooks/1557386357381533816/***","channelId":"1557386352226598913"},"faction":{"webhookId":"1551161573194731652","url":"https://discord.com/api/webhooks/1551161573194731
+{"updatedAt":"2026-12-17T17:01:27Z","webhooks":{"esx_test":{"channelId":"1557386329686413342","webhookId":"1557386332483887194","url":"https://discord.com/api/webhooks/1557386332483887194/***"},"einreise":{"channelId":"1552971085937381431","webhookId":"1552971088328392714","url":"https://discord.co
```

## 2026-12-17 10:22 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"minijobs":{"channelId":"1570426349213188196","webhookId":"1570426351809335326","url":"https://discord.com/api/webhooks/1570426351809335326/***"},"charsystem":{"channelId":"1579573031792148490","webhookId":"1579573034908393602","url":"https://discord.com/api/webhooks/157957303490839360
+{"categoryId":"1551161549018759170","webhooks":{"esx_paycheck":{"webhookId":"1557386357381533816","url":"https://discord.com/api/webhooks/1557386357381533816/***","channelId":"1557386352226598913"},"faction":{"webhookId":"1551161573194731652","url":"https://discord.com/api/webhooks/1551161573194731
```

## 2026-12-17 03:23 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[devcore]/devcore_needs/configs/items.lua`
```diff
+
+    ["pizza"] = {-- item name
+        Size = 250,
+        Type = 'FOOD', -- Item type 'DRINK' , 'FOOD' , 'GLASS'
+        Prop = { -- Prop spawn data for idle & usage.
+          Main = {
+                Model = 'knjgh_pizzaslice1',
+                BoneID = 18905,
+                Offset = vector3(0.13, 0.05, 0.02),
+                Rot = vector3(0.0, -140.0, -140.0),
```
`~ resources/[manuell_start]/ox_inventory/data/items.lua`
```diff
-		weight = 500,
+		weight = 250,
```

## 2026-12-17 02:23 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[manuell_start]/ox_inventory/data/shops.lua`
```diff
-			{ name = 'WEAPON_APPISTOL', price = 40, },
```
`~ resources/[okok]/okokBanking/transactions.json`
```diff
+    "char4:95e98569cca18ee079f5fe27ab54152ede42f277": [
+        {
+            "receiver_identifier": "char4:95e98569cca18ee079f5fe27ab54152ede42f277",
+            "value": 3016,
+            "reason": "Savings account interest payment (Period 45)",
+            "receiver_name": "Savings Account",
+            "date": "2026/11/26 - 10:01:09",
+            "sender_name": "Savings Interest",
+            "sender_identifier": "bank",
+            "type": "interest_savings"
```

## 2026-12-17 01:23 Uhr
**+168** neu · **~5** geändert · **-0** gelöscht
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/.fxap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/_manifest.ymf`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/mlo_ranch_grg.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/mlo_ranch_grg_col.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/mlo_ranch_grg_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/mlo_ranch_grg_shell.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/prop_ch_025c_g_door_01b.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/ranch_gr_blends.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/ranch_gr_blends2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/ranch_gr_cabinets.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/ranch_gr_ceil.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/ranch_gr_dirt.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/ranch_gr_door.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/ranch_gr_frames.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/ranch_gr_light.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/ranch_gr_light2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/garage/ranch_gr_tool.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/stables.ymt`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/vanila/_manifest.ymf`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/vanila/apa_ch2_03c_interior_v_ranch_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/vanila/v_int_56.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/vanila/v_ranch.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ybn/ch2_03c_0.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ybn/ch2_03c_2.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ybn/hi@ch2_03c_0.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ybn/mlo_gravestone_col.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ycd/gs_fire_ycd.ycd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydd/ch2_03c_slod1_children.ydd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_emissive_a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_fountain_water_ripples.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_gate_01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_glue_02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_hedge_fur_01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_hedge_fur_03.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_hedge_fur_04.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_ranch004.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_ranch006.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_ranchgrnd_water_01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_removed_doors.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_removedwins.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_rnchgrnd01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_rnchgrndov1.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_wall_01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/ch2_03c_wall_ivy.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gravestone_bar_equ.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gravestone_constr.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gravestone_dt.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gravestone_fireplace.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gravestone_gardnght.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gravestone_lampy.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gravestone_pool_l.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gravestone_roof_window.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gravestone_slidedoors.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gravestone_terr_l.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gravestone_text.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_bath_detail.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_bath_floor.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_bath_lights.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_bath_shower_screen.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_bath_window.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_enter2_norm.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_enter_ceiling.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_enter_cloth.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_enter_door.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_enter_norm.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_enter_shelf.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_enter_window.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_fire_uv.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_fireplace_glass.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_hall_frame.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_hall_norm.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_hall_plant.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_hall_stairs.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_hall_stairs_glass.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_hallway_carpet.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_hallway_library.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_hallway_lights.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_hallway_norm.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_hallway_piano.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_hallway_window.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_kitchen_art.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_kitchen_cabinets.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_kitchen_chairs.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_kitchen_detail.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_kitchen_l.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_kitchen_stool.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_kitchen_table.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_kitchen_window_l.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_kitchen_window_r.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_living_books.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_living_cabinet.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_living_ceiling.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_living_chill.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_living_fireplace.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_living_frames.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_living_light.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_living_light_night.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_living_shelf.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_living_wall.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_living_window.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_office_ceiling.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_office_deco.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_office_desk.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_office_fireplace.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_office_gallery.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_office_library.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_office_table.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_office_windows.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_panic_room.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_panic_window.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_podkrovi_chand.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_podkrovi_dvere.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_podkrovi_glass.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_podkrovi_sunlight.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_podkrovi_windows.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_prop_gs_door.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_prop_gs_door2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_prop_gs_door3.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_prop_gs_door4.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_prop_gs_door5.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_prop_gs_door6.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_up_bath.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_up_doorframe.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_up_doorframe2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_up_doorframe3.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_up_guest1.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_up_guest2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_up_main.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_up_main_art.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_up_main_cloth.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_waiting_chill.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_waiting_gate_a.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_waiting_gate_b.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_waiting_light.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_waiting_station.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_waiting_window_e.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_waiting_window_w.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_wine_constr.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_wine_glass.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_wine_shelf.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/gs_wine_shelf_detail.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/mlo_gravestone_shell.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ydr/yukonvodaranch.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/apa_ch2_03c.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/apa_ch2_03c_critical_0.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/apa_ch2_03c_long_0.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/apa_ch2_03c_strm_0.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/apa_ch2_03c_strm_1.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/apa_ch2_03c_strm_2.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/apa_ch2_occl_07.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/gravestone_bar.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/gravestone_construction_stm.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/gravestone_garden_east.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/gravestone_stm.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/mlo_gravestone_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/vw_distlodlights_medium024.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/vw_distlodlights_small003.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/vw_lodlights_medium024.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/vw_lodlights_small003.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ymap/yukon_ymap.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ytd/gravestone_high.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ytd/gravestone_txd.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ytd/ranchsaferoom.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ytyp/cityhills_02_metadata_012_strm.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ytyp/gravestone_dt.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ytyp/mlo_gravestone.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tj]/ykn_gravestone_garage/stream/ytyp/yukon_ytyp.ytyp`
```diff
+ Neue Datei
```
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/current_config.json`
```diff
-{"server":{"unemployedJob":"unemployed","specificWebhooks":{"job_shop":"https://discord.com/api/webhooks/1561387216004186153/***","weapon_upgrader":"https://discord.com/api/webhooks/1561387255010959420/***","crafting_table":"https://discord.com/api/webhooks/1561387195921600565/***","boss":"https://
+{"shared":{"offDutyKeepsJobActions":false,"externalScriptsNames":{"qb-core":"qb-core","qb-vehiclekeys":"qb-vehiclekeys","ox_target":"ox_target","ox_inventory":"ox_inventory","esx_society":"esx_society","esx_addonaccount":"esx_addonaccount","ox_lib":"ox_lib","qb-target":"qb-target","qb-banking":"qb-
```
`~ resources/[jaksam_scripte]/vehicles_keys/current_config.json`
```diff
-{"shared":{"alarmRadarBlip":{"interval":2,"sprite":225,"scale":1,"duration":60,"color":1},"lockpick":{"itemName":"lockpick","timeToLockpick":30,"loseOnUse":true},"locale":"de"},"server":{"probabilityPoliceAlertNpcStolenVehicles":100,"acePermission":"vehicles_keys","vehicleAlarmsItems":{"3":"vehicle
+{"shared":{"lockpick":{"loseOnUse":true,"itemName":"lockpick","timeToLockpick":30},"alarmRadarBlip":{"duration":60,"sprite":225,"scale":1,"color":1,"interval":2},"locale":"de"},"server":{"vehicleTransferContractItemName":"vehicle_transfer_contract","vehicleAlarmsItems":{"3":"vehicle_alarm_3","2":"v
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-16T23:00:59Z","webhooks":{"afk":{"url":"https://discord.com/api/webhooks/1512475306554953789/***","webhookId":"1512475306554953789","channelId":"1512475286229356617"},"esx_resources":{"url":"https://discord.com/api/webhooks/155738634939558307
+{"webhooks":{"minijobs":{"channelId":"1570426349213188196","webhookId":"1570426351809335326","url":"https://discord.com/api/webhooks/1570426351809335326/***"},"charsystem":{"channelId":"1579573031792148490","webhookId":"1579573034908393602","url":"https://discord.com/api/webhooks/157957303490839360
```

## 2026-12-17 00:23 Uhr
**+2** neu · **~3** geändert · **-0** gelöscht
`+ resources/[esx_addons]/EasyAdmin/backups/banlist_23_20_16_12_2026.json`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/backups/banlist_23_22_16_12_2026.json`
```diff
+ Neue Datei
```
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"joinleave":{"url":"https://discord.com/api/webhooks/1570427416076091415/***","webhookId":"1570427416076091415","channelId":"1570427413605781594"},"versicherung":{"url":"https://discord.com/api/webhooks/1535733186921898004/***","webhookId":"1535733186
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-16T23:00:59Z","webhooks":{"afk":{"url":"https://discord.com/api/webhooks/1512475306554953789/***","webhookId":"1512475306554953789","channelId":"1512475286229356617"},"esx_resources":{"url":"https://discord.com/api/webhooks/155738634939558307
```

## 2026-12-16 23:23 Uhr
**+0** neu · **~1** geändert · **-126** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-            "backupDate": "23_04_11_12_2026",
-            "backupFile": "banlist_23_04_11_12_2026.json",
-            "backupTimestamp": 1797026680,
-            "id": 11
-        },
-        {
-            "backupDate": "23_06_11_12_2026",
-            "backupFile": "banlist_23_06_11_12_2026.json",
-            "backupTimestamp": 1797026805,
-            "id": 11
```
`− resources/[esx_addons]/EasyAdmin/backups/banlist_23_04_11_12_2026.json`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/backups/banlist_23_06_11_12_2026.json`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/.fxap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/client/client.lua`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/config.lua`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/dist/index.html`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/_manifest.ymf`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/_manifest.ymf`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ybn/joahnni_bewo_col.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ybn/johanni_bewo_wrdl_col.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ycd/clip@tstudio_paleto_bewo.ycd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/joahnni_bewo_p2_window02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/joahnni_bewo_p3_window01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_asset_gframe01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_asset_gframe02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_asset_highlightlamp.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_asset_highlightlamp_b.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_billboard.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_billboard_logo.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_bld.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_bld_decal01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_bld_decal02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_helidecal.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_lod.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_parking01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_parking02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_railing.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_ext_ramps.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_l_shell.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_lod.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det01_windows.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det02_container.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det03_pictures.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det04_floor.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det05_banners.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det06_stairs.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det07_beams.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det08_tuning_platforms.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det09_sides.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det10_spraybooth.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det11_overlay.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det12_wheelrack.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det13_cabin.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det14_cables01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det15_vents.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det16_cables02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det17_logos.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det18_neon_stripes.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det19_exits.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det20_bar.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det21_tvscreen.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_det22_lampchains.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r1_lighproxy.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r2_det01_lockerroom.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/johanni_bewo_r2_det02_office.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_bewo_r1_neon01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_bewo_r1_neon02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_bewo_r1_neon03.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_paleto_bewo_asset_dynofan.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_paleto_bewo_asset_ext_wheel.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_paleto_bewo_asset_sign01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_paleto_bewo_asset_sign01_b.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_paleto_bewo_asset_sign01_c.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_bikea.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_carlifta.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_ceilinglamp01a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_ceilinglamp03a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_colum01a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_doorframe01a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_ext_ramp01a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_gdoor1a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_gdoor2a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_mechbencha.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_neon1a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_neon2a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_podesta.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_postlifta.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_table01a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_tool_chest_01aa.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01aa.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01ba.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01ca.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01da.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_tool_draw_01ea.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_wheel1a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_wheel2a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ydr/tstudio_tuner_asset_wheel3a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ymap/johanni_bewo_ext_lod.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ymap/johanni_bewo_ext_mapping.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ymap/johanni_bewo_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ymap/johanni_bewo_milo_lod.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ymap/johanni_bewo_occl.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytd/johanni_bewo_lod_txt.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytd/tstudio_bewo_asset_txt.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytd/tstudio_bewo_ext_txt.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytd/tstudio_bewo_int_txt.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytd/tstudio_bewo_lod_txt.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytd/tstudio_paleto_bewo_asset_anim.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytyp/johanni_bewo_lod_arch.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytyp/johanni_bewo_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytyp/tstudio_bewo_asset.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/custom/ytyp/tstudio_paleto_bewo_asset_anim.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_carpark04.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_cprk1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_cprk1_d.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_glue_04.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_indust_02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_indust_02d_.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_struc1_slod_children.ydd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_02_terrain1_slod_children.ydd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_occl_10.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_rdprops_pb_p142_slod_children.ydd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_rdprops_pb_wire_em13.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_rdprops_pb_wspline133.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/cs1_roads_pb_4.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_02.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_02_1.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_02_strm_1.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_roads_pb.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_roads_pb_critical_4.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_roads_pb_critical_5.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_roads_pb_long_0.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hei_cs1_roads_pb_strm_4.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hi@hei_cs1_02_0.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_paleto_bewo/stream/vanilla/hi@hei_cs1_02_1.ybn`
```diff
- Gelöscht
```

## 2026-12-16 20:23 Uhr
**+0** neu · **~3** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/vehicles_keys/current_config.json`
```diff
-{"shared":{"locale":"de","lockpick":{"itemName":"lockpick","loseOnUse":true,"timeToLockpick":30},"alarmRadarBlip":{"interval":2,"sprite":225,"scale":1,"color":1,"duration":60}},"client":{"allowBreakingWindowsOfPlayersOwnedVehicles":true,"canSearchForKeys":false,"canTargetDrivingNPCs":true,"defaultT
+{"shared":{"alarmRadarBlip":{"interval":2,"sprite":225,"scale":1,"duration":60,"color":1},"lockpick":{"itemName":"lockpick","timeToLockpick":30,"loseOnUse":true},"locale":"de"},"server":{"probabilityPoliceAlertNpcStolenVehicles":100,"acePermission":"vehicles_keys","vehicleAlarmsItems":{"3":"vehicle
```

## 2026-12-16 19:23 Uhr
**+0** neu · **~6** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[okok]/okokTuning/config.lua`
```diff
-      ChameleonPaintsPrice = 0,
+      ChameleonPaintsPrice = 10000,
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"troll":{"channelId":"1552971103910236172","webhookId":"1552971107500433498","url":"https://discord.com/api/webhooks/1552971107500433498/***"},"lager":{"channelId":"1551161580324921455","webhookId":"1551161582942158879","url":"https://discord.com/api/webhooks/1551161582942158879/***"},
+{"categoryId":"1551161549018759170","webhooks":{"joinleave":{"url":"https://discord.com/api/webhooks/1570427416076091415/***","webhookId":"1570427416076091415","channelId":"1570427413605781594"},"versicherung":{"url":"https://discord.com/api/webhooks/1535733186921898004/***","webhookId":"1535733186
```
`~ resources/[stream]/[mlo]/[tstudio]/tstudio_mrpd/stream/general/ytd/tstudio_mrpd_parent_textures.ytd`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[stream]/[mlo]/[tstudio]/tstudio_mrpd/stream/general/ytd/tstudio_mrpd_tex_wallarts.ytd`
```diff
(Binärdatei / kein Text-Diff)
```

## 2026-12-16 18:23 Uhr
**+0** neu · **~3** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-16T13:51:01Z","categoryId":"1551161549018759170","webhooks":{"faction":{"url":"https://discord.com/api/webhooks/1551161573194731652/***","webhookId":"1551161573194731652","channelId":"1551161570439208960"},"afk":{"url":"https://discord.com/api/webhooks/1512475306554953789/***"
+{"webhooks":{"troll":{"channelId":"1552971103910236172","webhookId":"1552971107500433498","url":"https://discord.com/api/webhooks/1552971107500433498/***"},"lager":{"channelId":"1551161580324921455","webhookId":"1551161582942158879","url":"https://discord.com/api/webhooks/1551161582942158879/***"},
```

## 2026-12-16 15:23 Uhr
**+0** neu · **~11** geändert · **-168** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/current_config.json`
```diff
-{"shared":{"externalScriptsNames":{"billing_ui":"billing_ui","qb-core":"qb-core","qb-inventory":"qb-inventory","esx_society":"esx_society","ox_inventory":"ox_inventory","qb-target":"qb-target","illenium-appearance":"illenium-appearance","qb-vehiclekeys":"qb-vehiclekeys","qb-banking":"qb-banking","q
+{"server":{"unemployedJob":"unemployed","specificWebhooks":{"job_shop":"https://discord.com/api/webhooks/1561387216004186153/***","weapon_upgrader":"https://discord.com/api/webhooks/1561387255010959420/***","crafting_table":"https://discord.com/api/webhooks/1561387195921600565/***","boss":"https://
```
`~ resources/[manuell_start]/ox_inventory/data/items.lua`
```diff
-	['WEAPON_RADAR'] = {
-		label = 'Polizei Radar',
-		weight = 1,
-		stack = true,
-		close = true,
-	},
-	
```
`~ resources/[manuell_start]/ox_inventory/data/shops.lua`
```diff
+			{ name = 'rep_kasten', price = 5000 },			
+			{ name = 'at_suppressor_light', price = 250 },
+            { name = 'at_clip_extended_pistol', price = 500 },			
```
`~ resources/[manuell_start]/ox_inventory/data/weapons.lua`
```diff
-			label = 'Police Radar',
-			weight = 250,
+			label = 'Handradar',
+			weight = 500,
```
`~ resources/[okok]/okokTuning/config.lua`
```diff
-      {
-            name        = "Benny Tuning", --1
-            jobs        = { "mechanic" },
-            coords      = vector3(174.21, 6389.57, 31.42),
-            size        = vector3(5, 5, 5),
-            rotation    = 70,
-            type        = "job",
-            debug       = false,
-            blipIcon    = 72,
-            blipColor   = 3,
```
`~ resources/[p_scripte]/p_policejob/modules/inventory/server/ox_inventory.lua`
```diff
-if GetResourceState('ox_inventory') ~= 'started' then return end
-
-Inventory = {
-    getItemCount = function(playerId, itemName, metadata)
-        return exports['ox_inventory']:Search(playerId, 'count', itemName, metadata or nil)
-    end,
-    addPlayerItem = function(playerId, itemName, itemCount, metadata)
-        exports['ox_inventory']:AddItem(playerId, itemName, itemCount, metadata)
-    end,
-    removePlayerItem = function(playerId, itemName, itemCount, metadata)
```
`~ resources/[p_scripte]/p_policejob/shared/config.radar.lua`
```diff
-Config.Radar = {}
-
-Config.Radar.KeyMapper = 'G' -- Press "G" to toggle Police Radar (SET to "" if you dont want key mapper)
-
-Config.Radar.Unit = 'KMH' -- MPH / KMH
-
-Config.Radar.LockKeys = {
-    ['front'] = 'J',
-    ['rear'] = 'M'
-}
```
`~ resources/[selfcode]/api_new/admins.json`
```diff
-  {
-    "$schema": 1,
-    "name": "RMC-Rottweiler",
-    "master": false,
-    "password_hash": "$2a$11$kpC5.rCj6gl9P83itDsDluKyYvQXUf/bTUUjww01HSkp2ovJjLazG",
-    "providers": {
-      "discord": {
-        "id": "820618243466461214",
-        "identifier": "discord:820618243466461214",
-        "data": {}
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"joinleave":{"url":"https://discord.com/api/webhooks/1570427416076091415/***","webhookId":"1570427416076091415","channelId":"1570427413605781594"},"ausbluten":{"url":"https://discord.com/api/webhooks/1552971079239077968/***","webhookId":"1552971079239077968","channelId":"15529710767182
+{"updatedAt":"2026-12-16T13:51:01Z","categoryId":"1551161549018759170","webhooks":{"faction":{"url":"https://discord.com/api/webhooks/1551161573194731652/***","webhookId":"1551161573194731652","channelId":"1551161570439208960"},"afk":{"url":"https://discord.com/api/webhooks/1512475306554953789/***"
```
`− resources/[t1ger]/t1ger_lib/.fxap`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/README.md`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/client/framework.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/client/minigames/drilling.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/client/modules/scaleforms.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/client/modules/target.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/client/modules/vehicleprops.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/client/utils.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/config.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/server/framework.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/server/modules/sharedaccount.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/server/modules/stash.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_lib/server/utils.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/.fxap`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/bridge/config.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/bridge/framework/client.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/bridge/framework/server.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/bridge/garage/client.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/bridge/garage/server.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/bridge/init.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/bridge/inventory/client.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/bridge/inventory/server.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/bridge/jobaccount/server.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/bridge/notification/client.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/bridge/notification/server.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/bridge/target/client.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/actions/flatbedtow.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/actions/flipvehicle.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/actions/impoundvehicle.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/actions/menu.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/actions/propemotes.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/actions/pushvehicle.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/actions/unlockvehicle.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/carjack.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/carlifts/class.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/carlifts/main.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/main.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/missions/breakdown.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/missions/carscrapping.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/missions/main.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/missions/roadsiderepair.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/repairs/body.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/repairs/functions.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/repairs/main.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/shop/admin.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/shop/billing.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/shop/main.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/shop/markers/boss.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/shop/markers/duty.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/shop/markers/garage.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/shop/markers/markers.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/shop/markers/storage.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/shop/markers/supplier.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/shop/markers/workbench.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/vehicledata/diagnostic.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/vehicledata/functions.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/vehicledata/main.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/vehicledata/patchkit.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/vehicledata/repair.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/vehicledata/servicehistory.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/client/workflow.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/bodyparts/t1ger_vehicledoor.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/bodyparts/t1ger_vehiclehood.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/bodyparts/t1ger_vehicletrunk.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/bodyparts/t1ger_vehiclewheel.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/bodyparts/t1ger_vehiclewindow.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_alternator.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_brakes.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_electricmotor.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_evbattery.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_fuelinjector.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_powersteeringpump.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_radiator.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/coreparts/t1ger_transmission.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_carjack.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_diagnostictool.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_fuelcan.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_jumpstarter.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_patchkit.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_repairkit.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_repairkit_adv.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_repairkit_tire.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/kits/t1ger_servicebook.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/acid.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/aluminium.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/brass.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/carbon_fiber.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/copper.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/electric_scrap.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/glass.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/plastic.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/rubber.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/scrap_metal.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/steel.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/materials/synthetic_oil.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/props/t1ger_consign.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/props/t1ger_roadbarrier.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/props/t1ger_roadcone.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/props/t1ger_toolbox.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/props/t1ger_toolstrolley.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_airfilter.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_batterycoolant.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_brakefluid.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_brakepad.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_coolant.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_drivebelt.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_fuelfilter.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_hvwiring.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_oilfilter.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_sparkplugs.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_steeringfluid.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_tires.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/icons/serviceparts/t1ger_transmissionfluid.png`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/items.sql`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/ox_inventory.txt`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/items/qb-inventory.txt`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/install/main.sql`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/locales/en.json`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/server/billing.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/server/carlifts/class.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/server/carlifts/main.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/server/functions.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/server/hooks.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/server/main.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/server/missions.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/server/shop/class.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/server/shop/handler.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/server/shop/main.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/server/vehicledata.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/shared/config.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/shared/missions.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/shared/parts.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/shared/shop.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/shared/supplier.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/shared/workbench.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/web/assets/index-B_J93re8.js`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/web/assets/index-DH6_GD8x.css`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/web/favicon.ico`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanic/web/index.html`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/.fxap`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_airfilter.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_alternator.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_batterycoolant.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_brakefluid.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_brakepad.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_brakes.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_coolant.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_drivebelt.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_electricmotor.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_engine.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_evbattery.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_fuelfilter.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_fuelinjector.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_hvwiring.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_mechprops.ytyp`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_oil.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_oilfilter.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_powersteeringpump.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_radiator.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_sparkplugs.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_steeringfluid.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_tires.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_transmission.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/stream/t1ger_transmissionfluid.ydr`
```diff
- Gelöscht
```
`− resources/[t1ger]/t1ger_mechanicprops/versioncheck.lua`
```diff
- Gelöscht
```

## 2026-12-16 14:22 Uhr
**+0** neu · **~4** geändert · **-0** gelöscht
`~ resources/[okok]/okokTuning/config.lua`
```diff
-                  basePrice = 0,
+                  basePrice = 10000,
-                  basePrice = 0
+                  basePrice = 8000
-                  basePrice = 0
+                  basePrice = 6500
-                  basePrice = 0
+                  basePrice = 5000
-                  basePrice = 0
+                  basePrice = 9000
```
`~ resources/[p_scripte]/p_policejob/fxmanifest.lua`
```diff
-fx_version 'cerulean'
-game 'gta5'
-author 'pScripts [tebex.pscripts.store] [discord.gg/piotreqscripts]'
-description 'Advanced Police Job'
-version '2.7.6'
-lua54 'yes'
-
-dependencies {
-    'ox_lib',
-}
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
-        goldbarren  = { label = 'Goldbarren',  min = 700,  max = 850  },
-        smaragd     = { label = 'Smaragd',     min = 1000, max = 1100 },
-        rubin       = { label = 'Rubin',       min = 1000, max = 1100 },
-        diamant     = { label = 'Diamant',     min = 1600, max = 1800 },
-        eisenbarren = { label = 'Eisenbarren', min = 8,    max = 15   },
-        holzbretter = { label = 'Holzbretter', min = 5,    max = 10   },
-        plastick    = { label = 'Hardplastik', min = 6,    max = 12   },
+        goldbarren  = { label = 'Goldbarren',  min = 350, max = 425 },
+        smaragd     = { label = 'Smaragd',     min = 500, max = 550 },
+        rubin       = { label = 'Rubin',       min = 500, max = 550 },
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"default":{"webhookId":"1551161552537653269","channelId":"1551161550096699392","url":"https://discord.com/api/webhooks/1551161552537653269/***"},"pepperspray":{"webhookId":"1578547771214921769","channelId":"1578547769025503283","url":"https://discord.
+{"webhooks":{"joinleave":{"url":"https://discord.com/api/webhooks/1570427416076091415/***","webhookId":"1570427416076091415","channelId":"1570427413605781594"},"ausbluten":{"url":"https://discord.com/api/webhooks/1552971079239077968/***","webhookId":"1552971079239077968","channelId":"15529710767182
```

## 2026-12-16 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-15T23:01:25Z","categoryId":"1551161549018759170","webhooks":{"esx_paycheck":{"channelId":"1557386352226598913","url":"https://discord.com/api/webhooks/1557386357381533816/***","webhookId":"1557386357381533816"},"minijobs":{"channelId":"1570426349213188196","url":"https://disco
+{"categoryId":"1551161549018759170","webhooks":{"default":{"webhookId":"1551161552537653269","channelId":"1551161550096699392","url":"https://discord.com/api/webhooks/1551161552537653269/***"},"pepperspray":{"webhookId":"1578547771214921769","channelId":"1578547769025503283","url":"https://discord.
```

## 2026-12-16 00:22 Uhr
**+2** neu · **~2** geändert · **-0** gelöscht
`+ resources/[esx_addons]/EasyAdmin/backups/banlist_23_17_15_12_2026.json`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/backups/banlist_23_19_15_12_2026.json`
```diff
+ Neue Datei
```
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"afk":{"channelId":"1512475286229356617","webhookId":"1512475306554953789","url":"https://discord.com/api/webhooks/1512475306554953789/***"},"esx":{"channelId":"1420103430562910370","webhookId":"1557386326951592027","url":"https://discord.com/api/webh
+{"updatedAt":"2026-12-15T23:01:25Z","categoryId":"1551161549018759170","webhooks":{"esx_paycheck":{"channelId":"1557386352226598913","url":"https://discord.com/api/webhooks/1557386357381533816/***","webhookId":"1557386357381533816"},"minijobs":{"channelId":"1570426349213188196","url":"https://disco
```

## 2026-12-15 23:23 Uhr
**+0** neu · **~1** geändert · **-2** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-            "backupFile": "banlist_23_01_10_12_2026.json",
-            "backupDate": "23_01_10_12_2026",
-            "id": 11,
-            "backupTimestamp": 1796940076
-        },
-        {
-            "backupFile": "banlist_23_03_10_12_2026.json",
-            "backupDate": "23_03_10_12_2026",
-            "id": 11,
-            "backupTimestamp": 1796940201
```
`− resources/[esx_addons]/EasyAdmin/backups/banlist_23_01_10_12_2026.json`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/backups/banlist_23_03_10_12_2026.json`
```diff
- Gelöscht
```

## 2026-12-15 19:23 Uhr
**+0** neu · **~3** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-15T17:01:16Z","categoryId":"1551161549018759170","webhooks":{"adminjail":{"url":"https://discord.com/api/webhooks/1551161578009796630/***","channelId":"1551161575690211428","webhookId":"1551161578009796630"},"esx_test":{"url":"https://discord.com/api/webhooks/15573863324838871
+{"categoryId":"1551161549018759170","webhooks":{"afk":{"channelId":"1512475286229356617","webhookId":"1512475306554953789","url":"https://discord.com/api/webhooks/1512475306554953789/***"},"esx":{"channelId":"1420103430562910370","webhookId":"1557386326951592027","url":"https://discord.com/api/webh
```

## 2026-12-15 18:23 Uhr
**+0** neu · **~3** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-15T16:04:01Z","webhooks":{"esx_paycheck":{"channelId":"1557386352226598913","webhookId":"1557386357381533816","url":"https://discord.com/api/webhooks/1557386357381533816/***"},"hotdog":{"channelId":"1474547082076622979","webhookId":"147454710
+{"updatedAt":"2026-12-15T17:01:16Z","categoryId":"1551161549018759170","webhooks":{"adminjail":{"url":"https://discord.com/api/webhooks/1551161578009796630/***","channelId":"1551161575690211428","webhookId":"1551161578009796630"},"esx_test":{"url":"https://discord.com/api/webhooks/15573863324838871
```

## 2026-12-15 17:23 Uhr
**+0** neu · **~5** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/client/real_time.lua`
```diff
-    if sceneLock then return end
+    if sceneLock or type(h) ~= 'number' or type(m) ~= 'number' or type(s) ~= 'number' then return end
+local function requestRealtimeSync()
+    TriggerServerEvent('realtime:event')
+end
+
+-- Charakterauswahl/Spawn kann eine Vorschau-Uhrzeit setzen. Danach immer
+-- erneut mit dem Server abgleichen, statt auf einen Core-Neustart zu warten.
+AddEventHandler('esx:onPlayerSpawn', function()
+    SetTimeout(1500, requestRealtimeSync)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-15T14:20:50Z","categoryId":"1551161549018759170","webhooks":{"esx_chat":{"webhookId":"1557386337580220497","channelId":"1557386335512305664","url":"https://discord.com/api/webhooks/1557386337580220497/***"},"faction":{"webhookId":"1551161573194731652","channelId":"155116157043
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-15T16:04:01Z","webhooks":{"esx_paycheck":{"channelId":"1557386352226598913","webhookId":"1557386357381533816","url":"https://discord.com/api/webhooks/1557386357381533816/***"},"hotdog":{"channelId":"1474547082076622979","webhookId":"147454710
```
`~ resources/[selfcode]/rmc_core/server/real_time.lua`
```diff
-    TriggerClientEvent(
-        'realtime:event',
-        target,
-        tonumber(os.date('%H')),
-        tonumber(os.date('%M')),
-        tonumber(os.date('%S'))
-    )
+    -- Ein gemeinsamer Snapshot verhindert, dass die Felder über eine Sekundengrenze laufen.
+    local now = os.date('*t')
+    TriggerClientEvent('realtime:event', target, now.hour, now.min, now.sec)
```

## 2026-12-15 15:23 Uhr
**+0** neu · **~3** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-15T09:01:01Z","webhooks":{"troll":{"webhookId":"1552971107500433498","channelId":"1552971103910236172","url":"https://discord.com/api/webhooks/1552971107500433498/***"},"doors":{"webhookId":"1559665847771988080","channelId":"15596658453309072
+{"updatedAt":"2026-12-15T14:20:50Z","categoryId":"1551161549018759170","webhooks":{"esx_chat":{"webhookId":"1557386337580220497","channelId":"1557386335512305664","url":"https://discord.com/api/webhooks/1557386337580220497/***"},"faction":{"webhookId":"1551161573194731652","channelId":"155116157043
```

## 2026-12-15 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"ausbluten":{"channelId":"1552971076718297200","webhookId":"1552971079239077968","url":"https://discord.com/api/webhooks/1552971079239077968/***"},"esx_jobs":{"channelId":"1557386361172918374","webhookId":"1557386364578955274","url":"https://discord.c
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-15T09:01:01Z","webhooks":{"troll":{"webhookId":"1552971107500433498","channelId":"1552971103910236172","url":"https://discord.com/api/webhooks/1552971107500433498/***"},"doors":{"webhookId":"1559665847771988080","channelId":"15596658453309072
```

## 2026-12-15 00:22 Uhr
**+1** neu · **~2** geändert · **-0** gelöscht
`+ resources/[esx_addons]/EasyAdmin/backups/banlist_23_17_14_12_2026.json`
```diff
+ Neue Datei
```
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"me":{"webhookId":"1513950212480307490","url":"https://discord.com/api/webhooks/1513950212480307490/***","channelId":"1513950191936344245"},"freecam_photo":{"webhookId":"1551520460649406564","url":"https://discord.com/api/webhooks/1551520460649406564/***","channelId":"15515197886757684
+{"categoryId":"1551161549018759170","webhooks":{"ausbluten":{"channelId":"1552971076718297200","webhookId":"1552971079239077968","url":"https://discord.com/api/webhooks/1552971079239077968/***"},"esx_jobs":{"channelId":"1557386361172918374","webhookId":"1557386364578955274","url":"https://discord.c
```

## 2026-12-14 23:23 Uhr
**+0** neu · **~2** geändert · **-238** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-        {
-            "backupFile": "banlist_22_58_09_12_2026.json",
-            "backupTimestamp": 1796853537,
-            "backupDate": "22_58_09_12_2026",
-            "id": 11
-        },
-        {
-            "backupFile": "banlist_23_01_09_12_2026.json",
-            "backupTimestamp": 1796853662,
-            "backupDate": "23_01_09_12_2026",
```
`~ resources/[manuell_start]/ox_inventory/data/shops.lua`
```diff
-	-- Ammunation = {
-	-- 	name = 'Waffenladen',
-	-- 	allowCard = true, -- Kartenzahlung (Bank) erlaubt; false/entfernen = nur Bar
-	-- 	blip = {
-	-- 		id = 110, colour = 69, scale = 0.8
-	-- 	}, inventory = {
-	-- 		{ name = 'ammo-9', price = 15, },
-	-- 		{ name = 'WEAPON_APPISTOL', price = 40, },
-	-- 		{ name = 'WEAPON_KNIFE', price = 2000 },
-    --         { name = 'bulletproof', price = 2000 },
```
`− resources/[esx_addons]/EasyAdmin/backups/banlist_23_01_09_12_2026.json`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/.fxap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/_manifest.ymf`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_01_cypress/bkr_id1_09.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_01_cypress/bkr_id1_09_interior_v_gun_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_01_cypress/id1_09.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_01_cypress/id1_09_interior_v_gun_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_01_cypress/tstudio_qx_ammunation_01_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_01_cypress/tstudio_qx_ammunation_lod01.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/hei_id2_13.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/hei_id2_13_interior_v_gun2_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/id2_13.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/id2_13_0.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/id2_13_ground_3.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/id2_13_interior_v_gun2_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/tstudio_qx_ammunation_02_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/tstudio_qx_ammunation_lod02.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/dt1_22.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/dt1_22_bldg2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/dt1_22_grnd.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/dt1_22_grnd_d2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/dt1_22_grnd_detail.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/dt1_22_interior_v_gun_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/hei_dt1_22.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/hei_dt1_22_0.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/hei_dt1_22_interior_v_gun_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/hei_dt1_22_strm_0.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/hi@hei_dt1_22_0.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/tstudio_qx_ammunation_03_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/tstudio_qx_ammunation_ext_legion.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/tstudio_qx_ammunation_lod03.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_04_hawick/hei_hw1_07.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_04_hawick/hei_hw1_07_interior_v_gun2_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_04_hawick/tstudio_qx_ammunation_04_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_04_hawick/tstudio_qx_ammunation_lod04.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_05_morningwood/hei_bh1_01.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_05_morningwood/hei_bh1_01_interior_v_gun2_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_05_morningwood/tstudio_qx_ammunation_05_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_05_morningwood/tstudio_qx_ammunation_lod05.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_06_littleseoul/hei_kt1_11.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_06_littleseoul/hei_kt1_11_interior_v_gun2_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_06_littleseoul/tstudio_qx_ammunation_06_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_06_littleseoul/tstudio_qx_ammunation_lod06.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_07_chumash/ch1_11_shp02_blg03.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_07_chumash/hei_ch1_11.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_07_chumash/hei_ch1_11_interior_v_gun2_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_07_chumash/tstudio_qx_ammunation_07_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_07_chumash/tstudio_qx_ammunation_lod07.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_08_easthighway/ch3_03_0.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_08_easthighway/ch3_03_forecrta.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_08_easthighway/hei_ch3_03.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_08_easthighway/hei_ch3_03_interior_v_gun2_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_08_easthighway/tstudio_qx_ammunation_08_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_08_easthighway/tstudio_qx_ammunation_lod08.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/cs4_07_0.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/cs4_07_glue_02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/cs4_07_gun1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/cs4_07_gun1o001.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/hi@cs4_07_0.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/lr_cs4_07.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/lr_cs4_07_interior_v_gun2_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/lr_cs4_07_strm_0.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/lr_cs4_roads_critical_1.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/tstudio_qx_ammunation_09_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/tstudio_qx_ammunation_ext_sandy.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/tstudio_qx_ammunation_lod09.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/cs1_06_0.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/hei_cs1_06.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/hei_cs1_06_interior_v_gun2_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/hi@cs1_06_0.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/tstudio_qx_ammunation_10_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/tstudio_qx_ammunation_ext_paleto.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/tstudio_qx_ammunation_lod10.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_11_route68/ch1_04b_0.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_11_route68/ch1_04b_land_e.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_11_route68/hei_ch1_04b.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_11_route68/hei_ch1_04b_interior_v_gun2_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_11_route68/tstudio_qx_ammunation_11_milo_.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_11_route68/tstudio_qx_ammunation_lod11.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ybn/tstudio_qx_ammunation_col.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ybn/tstudio_qx_ammunation_col2.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ycd/tstudio_qx_ammunation_r1_waterfall@uv_anim.ycd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_entryframe.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_ext_paleto.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_ext_sandy.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_frames.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_frames2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_l3_fakeplane.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_l3_fakeplane_lod.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_lod1.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_ammusign01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_ammusign02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_bench01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_bench02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_bosschair.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_bullet.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_cashreg.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_coffeshelf.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_door01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_edoor_l.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_edoor_r.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_exitsign.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_faucet.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_flyer01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_flyerstand.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_ledscreen01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_ledscreen02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_ledscreen03.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker03.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker04.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker04_door01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker04_door02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker04_door03.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker04_door04.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_lockerdetail01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_officedoor.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_officedoor2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_pistol_50.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_pistol_50_2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_pistolstand.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_rangetarget.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_redbutton.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_safe.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_safedoor.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_sectab01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_sectab02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_serviceshelf01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_serviceshelf02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_sniperrifle_luxe.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_toilet.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_toiletdoor.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_vent_01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_vent_02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_weaponcustomizer.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_weapondoor01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_weapondoor02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_weapondoor03.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_workbench.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_carpet01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_ceiling01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_ceilingdetails.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_construction.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_counter.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_counter_weaponlock.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_counterdetails.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_decals.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_fakedoor.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_fakedoors.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_hallwaycage.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lightpannel.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lightpannel2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lightproxy.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lightswitches.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff03.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff04.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff05.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff06.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff07.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff08.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_metalbeams.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_mirror01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_officecage.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_officecageglass.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_officedetails01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_officeflag.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_overlays.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_overlays_mlo2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_s2_lightdetails.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_s2_lightpannel.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_spiralstairs.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_walldetails01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_waterfall.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_weapons_counter.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_weapons_counter2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_weapons_locker2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r2_bin.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r2_decals.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r2_details01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r2_lightproxy.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r2_mirror01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r2_sink.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_ceilingsdetails.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_clothing.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_clothing_rail.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_decals.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_lightdetails.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_lightpannel.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_lightproxy.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_overlays.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_shelfstuff.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_stairs.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_workbench_details.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_ceilingsdetails.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_crackstar.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_decals.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_deta01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_glasswall.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_glasswall_counter.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_lightproxy.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_metalcounter.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_stairs.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r5_ceilingdetails.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r5_decals.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r5_glasswall.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r5_lightproxy.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r5_loosetargets.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r5_overlays.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_bigsign.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_bulletdrop.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_ceilingdetails.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_decals.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_lightdetails.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_lightpannel.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_lightproxy.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_lockerstuff.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_loosetargets.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_overlays.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_sandbags.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_srbooth.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_srbooth_l.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_srbooth_r.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_srdetails.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_shell.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_shell2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytd/tstudio_qx_ammunation_assets_tex.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytd/tstudio_qx_ammunation_int_tex.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytd/tstudio_qx_ammunation_lockerstuff_tex.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytd/tstudio_qx_ammunation_lodtex.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytyp/tstudio_qx_ammunation_assets.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytyp/tstudio_qx_ammunation_lods.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytyp/tstudio_qx_ammunation_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytyp/tstudio_qx_ammunation_mlo2.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytyp/tstudio_qx_ammunation_uvanim.ytyp`
```diff
- Gelöscht
```
