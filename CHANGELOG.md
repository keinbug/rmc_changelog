# 📋 FiveM Changelog

Automatisch generiert aus `/home/FiveM` — stündlich aktualisiert.

## 2026-12-10 22:23 Uhr
**+16** neu · **~8** geändert · **-1** gelöscht
`+ backups/rmc_advent-before-music-removal-20261210/client.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_advent-before-music-removal-20261210/client_tree.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_advent-before-music-removal-20261210/config.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_advent-before-music-removal-20261210/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_advent-before-music-removal-20261210/html/index.html`
```diff
+ Neue Datei
```
`+ backups/rmc_advent-before-music-removal-20261210/html/script.js`
```diff
+ Neue Datei
```
`+ backups/rmc_advent-before-music-removal-20261210/html/style.css`
```diff
+ Neue Datei
```
`+ backups/rmc_advent-before-music-removal-20261210/server.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_advent-before-music-removal-20261210/server_tree.lua`
```diff
+ Neue Datei
```
`+ backups/vehicles_keys-20261210/cl_integrations-before-gps.lua`
```diff
+ Neue Datei
```
`+ backups/vehicles_keys-20261210/cl_integrations.lua`
```diff
+ Neue Datei
```
`+ backups/vehicles_keys-20261210/lockpick.lua`
```diff
+ Neue Datei
```
`+ backups/vehicles_keys-20261210/sv_integrations-before-gps.lua`
```diff
+ Neue Datei
```
`+ backups/vehicles_keys-20261210/sv_integrations.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/client/basketball.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/basketball.lua`
```diff
+ Neue Datei
```
`~ resources/[jaksam_scripte]/vehicles_keys/client/lockpick.lua`
```diff
-local LOCKPICK_ATTEMPTS = 5
-
-local function getClosestEntityType()
-    local scriptName = Utils.getScriptName("doors_creator")
-    local hasScript = GetResourceState(scriptName) == "started"
-
-	local vehicle = Framework.getClosestVehicle(3.0)
-    if vehicle and not hasScript then return "vehicle" end -- Vehicle found but Doors Creator not started
-
-    local plyPed = PlayerPedId()
```
`~ resources/[jaksam_scripte]/vehicles_keys/integrations/cl_integrations.lua`
```diff
-EXTERNAL_EVENTS_NAMES = {
-    ["esx:getSharedObject"] = nil, -- This is nil because it will be found automatically, change it to your one ONLY in the case it can't be found
-}
-
-KEY_TO_BREAK_GLASS = 38
-
-KEY_TO_HOTWIRE = 74
-
-TEMPORARY_VEHICLE_BLIP = {
-    active = true,
```
`~ resources/[jaksam_scripte]/vehicles_keys/integrations/sv_integrations.lua`
```diff
-
-EXTERNAL_EVENTS_NAMES = {
-    ["esx:getSharedObject"] = nil, -- This is nil because it will be found automatically, change it to your one ONLY in the case it can't be found
-}
-
-SKIP_ITEM_EXISTS_CHECK = false
-
-POLICE_JOBS_NAMES = {
-    ["police"] = true,
-    ["sheriff"] = true,
```
`~ resources/[selfcode]/rmc_advent/client_tree.lua`
```diff
-local musicMuted = GetResourceKvpInt('xmas_music_muted') == 1
-local lastVolume = -1.0
-local M = T.Music
-if M and M.Enabled then
-    local function setVolume(vol)
-        if math.abs(vol - lastVolume) < 0.01 then return end
-        lastVolume = vol
-        SendNUIMessage({ action = 'music', volume = vol })
-    end
-
```
`~ resources/[selfcode]/rmc_advent/config.lua`
```diff
-    Music = {
-        Enabled   = true,
-        Radius    = 40.0,  -- in diesem Umkreis hört man die Musik (leiser je weiter weg)
-        MaxVolume = 0.35,  -- 0.0 – 1.0
-
-        -- 'synth' = eingebaute Glockenspiel-Weihnachtslieder (keine Dateien nötig)
-        -- 'file'  = eigene Musikdateien aus html/sounds/ (z.B. { 'sounds/song1.ogg', 'sounds/song2.ogg' })
-        Mode      = 'synth',
-        Files     = { },
-
```
`~ resources/[selfcode]/rmc_advent/fxmanifest.lua`
```diff
-description 'Adventskalender (24 Türchen) + Weihnachtsbaum mit Musik für ESX'
+description 'Adventskalender (24 Türchen) + Weihnachtsbaum für ESX'
-    'html/script.js',
-    'html/music.js',
-    'html/sounds/*'
+    'html/script.js'
```
`~ resources/[selfcode]/rmc_advent/html/index.html`
```diff
-    <script src="music.js"></script>
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"txadmin":{"channelId":"1552989823604756600","webhookId":"1552989826213617715","url":"https://discord.com/api/webhooks/1552989826213617715/***"},"pepperspray":{"channelId":"1578547769025503283","webhookId":"1578547771214921769","url":"https://discord.
+{"webhooks":{"hotdog":{"webhookId":"1474547103081566412","url":"https://discord.com/api/webhooks/1474547103081566412/***","channelId":"1474547082076622979"},"charsystem":{"webhookId":"1579573034908393602","url":"https://discord.com/api/webhooks/1579573034908393602/***","channelId":"1579573031792148
```
`− resources/[selfcode]/rmc_housing/README.md`
```diff
- Gelöscht
```

## 2026-12-10 21:23 Uhr
**+0** neu · **~4** geändert · **-0** gelöscht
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
-{"client":{"lockDrivingVehiclesNPC":true,"alarmBlip":{"color":1,"sprite":161,"duration":15,"scale":1},"completelyDisableWindowDestroy":false,"isHotwireRequired":true,"use3Dtext":true,"vehicleLockAnim":{"name":"fob_click","duration":800,"dict":"anim@mp_player_intmenu@key_fob@"},"allowAutoOpenDriverD
+{"shared":{"locale":"de","lockpick":{"itemName":"lockpick","loseOnUse":true,"timeToLockpick":30},"alarmRadarBlip":{"interval":2,"sprite":225,"scale":1,"color":1,"duration":60}},"client":{"allowBreakingWindowsOfPlayersOwnedVehicles":true,"canSearchForKeys":false,"canTargetDrivingNPCs":true,"defaultT
```
`~ resources/[okok]/okokBanking/transactions.json`
```diff
+        {
+            "receiver_identifier": "cd_garage",
+            "date": "2026/12/10 - 21:11:19",
+            "receiver_name": "cd_garage",
+            "sender_name": "Fabi Huber",
+            "value": 1500,
+            "reason": "Fahrzeugrückgabegebühr",
+            "type": "withdraw",
+            "sender_identifier": "char1:726b2e82f8613191a738a5158a2b2cd5c7dbeea1"
+        },
```

## 2026-12-10 20:23 Uhr
**+0** neu · **~4** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[okok]/okokBanking/transactions.json`
```diff
-    "char2:5d9a7aa1b89a5c67108c44299d6b73c6e39c062c": [
+    "char1:5d9a7aa1b89a5c67108c44299d6b73c6e39c062c": [
+        {
+            "receiver_identifier": "char1:5d9a7aa1b89a5c67108c44299d6b73c6e39c062c",
+            "sender_identifier": "bank",
+            "receiver_name": "Coco Milano",
+            "sender_name": "Geldbörse",
+            "value": 145000,
+            "reason": "Einzahlung auf Bankkonto",
+            "type": "deposit",
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
-        { coords = vector3(181.38,  -1000.05,  29.29), task = "gardening" },
-        { coords = vector3(188.43,  -1000.38,  29.29), task = "gardening" },
-        { coords = vector3(194.81,  -1002.0,   29.29), task = "gardening" },
-        { coords = vector3(198.97,  -1006.85,  29.29), task = "gardening" },
-        { coords = vector3(201.47,  -1004.37,  29.29), task = "gardening" },
+        { coords = vector3(163.84, -994.15, 30.97), task = "gardening" },
+        { coords = vector3(165.62, -997.97, 30.61), task = "gardening" },
+        { coords = vector3(184.36, -1000.78, 30.43), task = "gardening" },
+        { coords = vector3(194.22, -1005.53, 30.45), task = "gardening" },
+        { coords = vector3(191.57, -1007.14, 30.19), task = "gardening" },
```

## 2026-12-10 19:23 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```

## 2026-12-10 18:23 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```

## 2026-12-10 17:23 Uhr
**+39** neu · **~99** geändert · **-48** gelöscht
`+ backups/rmc_jailsystem-20261210/README.md`
```diff
+ Neue Datei
```
`+ backups/rmc_jailsystem-20261210/client/main.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_jailsystem-20261210/client/work.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_jailsystem-20261210/config.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_jailsystem-20261210/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_jailsystem-20261210/server/main.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_jailsystem-20261210/server/security.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_jailsystem-20261210/server/work.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_jailsystem-20261210/server_config.lua`
```diff
+ Neue Datei
```
`+ backups/rmc_jailsystem-20261210/shared/utils.lua`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/inventoryitem.png`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/AppProvider-BtpfTua4.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Camera-DaVAM_gj.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Clock-C15zV4bF.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Crypto-BHSQWPG7.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Garage-xW1fB-AO.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Home-CYNoaALU.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Instagram-CSCwiqmT.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/LoadingLabel-Bw7BBHj6.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Marketplace-BGi0r95E.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Messages-fhlFLCXl.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Music-Z_hyYTfO.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/NoService-i9Q5Klcx.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Phone-hjODL4Z5.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Services-Bffz4s4T.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Settings-Cy4oVAGs.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Slider-BRVlUnXi.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Switch-Df6ubncc.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Tiktok-CKqI3io7.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Tiktok-CwAg7oHC.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Tinder-BR8SR1nN.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Twitter-2eCUor8k.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/VoiceMemo-By1zKwX8.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Wallet-84uVpAKf.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Weather-ClcFAt9A.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/YellowPages-CHBYkf6N.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/index-BSqV6Koy.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_jailsystem/client/interactions.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_jailsystem/shared/callbacks.lua`
```diff
+ Neue Datei
```
`~ cfg/inventar.cfg`
```diff
- 
-setr ox_inv_log:webhook "https://discord.com/api/webhooks/1493370117948444894/***"
-setr ox_inv_log:server_name "RedMoon City"
-setr ox_inv_log:level "2"
```
`~ cfg/scripte.cfg`
```diff
-ensure [paspel]
-ensure [electus]
-ensure [rm]
-ensure [drc]
-ensure [neox]
```
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/.fxap`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/custom.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/appstore.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/camera.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/clock.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/mail.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/maps.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/messages.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/notes.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/phone.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/voicememo.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/other/crypto.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/other/darkchat.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/other/marketplace.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/other/music.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/other/pages.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/social/instagram.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/social/tiktok.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/social/tinder.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/social/twitter.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/client.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/accountSwitcher.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/airshare.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/backup.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/battery.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/controllerCompatibility.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/customApp.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/errors.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/exports.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/flashlight.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/hearNearby.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/notifications.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/realtime.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/recordNearbyVoices.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/security.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/sound.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/spatialAudio.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/tray/livetray.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/tray/musictray.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/walkableCam.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/webrtc.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/fxmanifest.lua`
```diff
-version "2.9.2"
+version "2.9.3"
```
`~ resources/[lb]/lb-phone/server/apiKeys.lua`
```diff
-INSTAPIC_WEBHOOK = "https://discord.com/api/webhooks/1475576188255867021/***"
+INSTAPIC_WEBHOOK = "https://discord.com/api/webhooks/"
-BIRDY_WEBHOOK = "https://discord.com/api/webhooks/1475576440115433586/***"
+BIRDY_WEBHOOK = "https://discord.com/api/webhooks/"
+-- We recommend Fivemanage for logs
+-- Use code "LBPHONE25" at https://refer.fivemanage.com/lb for 25% off forever
+-- Affiliate link - purchases made through this link will give us a commission at no extra cost to you
-    Default = "https://discord.com/api/webhooks/1417628615243468811/***", -- set to false to disable
-    Calls = "https://discord.com/api/webhooks/1417628615243468811/***",
-    Messages = "https://discord.com/api/webhooks/1417628615243468811/***",
```
`~ resources/[lb]/lb-phone/server/apps/custom.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/appstore.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/camera.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/clock.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/mail.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/maps.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/messages.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/notes.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/phone.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/voicememo.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/other/crypto.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/other/darkchat.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/other/marketplace.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/other/music.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/other/pages.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/social/instagram.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/social/tiktok.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/social/tinder.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/social/twitter.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/accountSwitcher.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/airshare.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/autoDeleteNotifications.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/backup.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/battery.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/bcrypt.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/errors.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/exports.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/notifications.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/realtime.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/security.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/sound.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/speakerphone.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/webrtc.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/server.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/versionCheck.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/shared/escrowed/defaultConfig.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/ui/dist/index.html`
```diff
-      <script type="module" crossorigin src="/ui/dist/assets/index-q_3e6kBS.js"></script>
+      <script type="module" crossorigin src="/ui/dist/assets/index-BSqV6Koy.js"></script>
-      <link rel="modulepreload" crossorigin href="/ui/dist/assets/AppProvider-Bcn_GI4r.js">
+      <link rel="modulepreload" crossorigin href="/ui/dist/assets/AppProvider-BtpfTua4.js">
```
`~ resources/[rcore]/rcore_addon_tattoos_sons-of-anarchy/fxmanifest.lua`
```diff
-
-
-
-
```
`~ resources/[rcore]/rcore_addon_tattoos_valentine/fxmanifest.lua`
```diff
-
-
-
-
```
`~ resources/[rcore]/rcore_addon_tattoos_viking-tattoo/fxmanifest.lua`
```diff
-
-
-
-
-dependency '/assetpacks'
-
+dependency '/assetpacks'
```
`~ resources/[rcore]/rcore_addon_tattoos_yakuza-fb/fxmanifest.lua`
```diff
-dependency '/assetpacks'
-
-shared_scripts {
-    'temp/webpack_bundle.js'
-}
+dependency '/assetpacks'
```
`~ resources/[rcore]/rcore_spray/fxmanifest.lua`
```diff
-
-
-
-
```
`~ resources/[rcore]/rcore_spray_assets/fxmanifest.lua`
```diff
-
-
-
-
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"esx_chat":{"webhookId":"1557386337580220497","url":"https://discord.com/api/webhooks/1557386337580220497/***","channelId":"1557386335512305664"},"freecam_photo":{"webhookId":"1551520460649406564","url":"https://discord.com/api/webhooks/1551520460649406564/***","channelId":"15515197886
+{"categoryId":"1551161549018759170","webhooks":{"txadmin":{"channelId":"1552989823604756600","webhookId":"1552989826213617715","url":"https://discord.com/api/webhooks/1552989826213617715/***"},"pepperspray":{"channelId":"1578547769025503283","webhookId":"1578547771214921769","url":"https://discord.
```
`~ resources/[selfcode]/rmc_jailsystem/README.md`
```diff
-Polizei-Jail für ESX mit ox_target: Zellen im PD und Bolingbroke, Gefängnisarbeit,
+Polizei-Jail für ESX mit interact: Zellen im PD und Bolingbroke, Gefängnisarbeit,
-   ensure ox_lib
-   ensure ox_target
+   ensure interact
-Gefängnis-MLO passen sie nicht. `Debug = true` in der `config.lua` zeigt die ox_target-Zonen an.
+Gefängnis-MLO passen sie nicht. `Debug` ist für spätere Positionsprüfungen reserviert.
-- **Einsperren:** als Polizist mit ox_target auf einen Spieler zielen → „Einsperren“ → Ort, Minuten, Grund.
-- **Am Häftling:** mit ox_target auf einen Häftling zielen → „Haftzeit prüfen“ (Restzeit, Ort, Grund,
+- **Einsperren:** als Polizist mit [E] neben einem Spieler interagieren → „Einsperren“ → Ort, Minuten, Grund.
```
`~ resources/[selfcode]/rmc_jailsystem/client/main.lua`
```diff
-    ox_target (Einsperren, Terminal), Dialoge, Haft-Zustand, Anzeige, Kleidung.
+    Interaktionen über die vorhandene interact-Ressource, Haft-Zustand, Anzeige und Kleidung.
-    if Cfg.Notify == 'ox' then
-        lib.notify({ title = T.Title, description = message, type = typ })
-    else
-        -- ESX kennt nur info / success / error
-        ESX.ShowNotification(message, typ == 'warning' and 'info' or typ)
-    end
+    ESX.ShowNotification(message, typ == 'warning' and 'info' or typ)
+-- Job-Zugriff: Mindest-Rang. action: 'jail' | 'unjail'
```
`~ resources/[selfcode]/rmc_jailsystem/client/work.lua`
```diff
-    local ok, key, value = lib.callback.await('rmc_jail:workStart', false, spotIndex)
+    local ok, key, value = RMC.Callback.Await('rmc_jail:workStart', spotIndex)
-    local finished = lib.progressCircle({
-        duration = Work.Duration,
-        label = T.WorkProgress,
-        position = 'bottom',
-        useWhileDead = false,
-        canCancel = true,
-        disable = { move = true, car = true, combat = true },
-    })
```
`~ resources/[selfcode]/rmc_jailsystem/config.lua`
```diff
-    Debug = false,                       -- zeigt die ox_target-Zonen farbig an
-
-    Notify = 'esx',                       -- 'ox' (lib.notify) | 'esx' (ESX.ShowNotification)
+    Debug = false,
-                coords = vec3(441.2, -978.9, 30.69),
+                coords = vec3(1839.4873, 2581.7344, 45.8905),
-        -- ox_target
+        -- Interaktionshinweise
-        -- ox_target am Häftling: "Haftzeit prüfen"
+        -- Aktionen am Häftling
```
`~ resources/[selfcode]/rmc_jailsystem/fxmanifest.lua`
```diff
-description 'Polizei-Jail mit ox_target: PD-Zellen + Bolingbroke, Gefängnisarbeit, Häftlingskleidung, Ausbruch-Schutz, Anti-Cheat mit EasyAdmin-Ban (ESX)'
+description 'Polizei-Jail mit interact: PD-Zellen + Bolingbroke, Gefängnisarbeit, Häftlingskleidung, Ausbruch-Schutz (ESX)'
-    '@ox_lib/init.lua',
+    'shared/callbacks.lua',
+    'client/interactions.lua',
-    'ox_lib',
-    'ox_target',
+    'interact',
```
`~ resources/[selfcode]/rmc_jailsystem/server/main.lua`
```diff
+-- Das steuert nur, welche Interaktionsoptionen angezeigt werden. Ob eine Aktion erlaubt ist,
-lib.callback.register('rmc_jail:jail', function(src, targetId, minutes, reason, locationKey)
+RMC.Callback.Register('rmc_jail:jail', function(src, targetId, minutes, reason, locationKey)
-lib.callback.register('rmc_jail:getInmates', function(src)
+RMC.Callback.Register('rmc_jail:getInmates', function(src)
-lib.callback.register('rmc_jail:unjail', function(src, sentenceId)
+RMC.Callback.Register('rmc_jail:unjail', function(src, sentenceId)
+-- Polizei: Interaktionen direkt am Häftling (Haftzeit prüfen, Entlassen)
-lib.callback.register('rmc_jail:inmateInfo', function(src, targetId)
+RMC.Callback.Register('rmc_jail:inmateInfo', function(src, targetId)
```
`~ resources/[selfcode]/rmc_jailsystem/server/work.lua`
```diff
-lib.callback.register('rmc_jail:workStart', function(src, spot)
+RMC.Callback.Register('rmc_jail:workStart', function(src, spot)
-lib.callback.register('rmc_jail:workFinish', function(src, spot)
+RMC.Callback.Register('rmc_jail:workFinish', function(src, spot)
```
`~ resources/[vms]/interact/fxmanifest.lua`
```diff
-
-
-
-
```
`− backups/fahrzeugschaden-entfernt-20261203/owned_vehicles.sql`
```diff
- Gelöscht
```
`− backups/fahrzeugschaden-entfernt-20261203/rmc_core/client/mechanic_shop.lua`
```diff
- Gelöscht
```
`− backups/fahrzeugschaden-entfernt-20261203/rmc_core/client/vehicledamage.lua`
```diff
- Gelöscht
```
`− backups/fahrzeugschaden-entfernt-20261203/rmc_core/config.lua`
```diff
- Gelöscht
```
`− backups/fahrzeugschaden-entfernt-20261203/rmc_core/fxmanifest.lua`
```diff
- Gelöscht
```
`− backups/fahrzeugschaden-entfernt-20261203/rmc_core/server/mechanic_shop.lua`
```diff
- Gelöscht
```
`− backups/fahrzeugschaden-entfernt-20261203/rmc_core/server/vehicledamage.lua`
```diff
- Gelöscht
```
`− backups/insurance-abrechnung-20261015-111539/client/versicherung.lua`
```diff
- Gelöscht
```
`− backups/insurance-abrechnung-20261015-111539/config.lua`
```diff
- Gelöscht
```
`− backups/insurance-abrechnung-20261015-111539/server/versicherung.lua`
```diff
- Gelöscht
```
`− backups/insurance-collation-20261015-105453/rmc_insurance_tables.sql`
```diff
- Gelöscht
```
`− backups/insurance-collation-20261015-105453/versicherung.lua`
```diff
- Gelöscht
```
`− backups/insurance-rework-20261015-101318.tar.gz`
```diff
- Gelöscht
```
`− backups/okokNotify-orig-2026-11-21/config.lua`
```diff
- Gelöscht
```
`− backups/okokNotify-orig-2026-11-21/fxmanifest.lua`
```diff
- Gelöscht
```
`− backups/okokNotify-orig-2026-11-21/web/scripts.js`
```diff
- Gelöscht
```
`− backups/okokNotify-orig-2026-11-21/web/sound.mp3`
```diff
- Gelöscht
```
`− backups/okokNotify-orig-2026-11-21/web/styles.css`
```diff
- Gelöscht
```
`− backups/okokNotify-orig-2026-11-21/web/ui.html`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/client/abschleppen.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/client/bell.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/client/changelog.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/client/erdbeben.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/client/force_emote.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/client/jammer.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/client/naturkatastrophen.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/config.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/data/discord_webhooks.json`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/fxmanifest.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/html/photo/index.html`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/html/photo/jammer.js`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/ox_inventory/items.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/server/abschleppen.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/server/bell.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/server/changelog.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/server/erdbeben.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/server/force_emote.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/server/jammer.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/server/naturkatastrophen.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/server/webhook_links.lua`
```diff
- Gelöscht
```
`− backups/rmc_core-module-entfernt-20261203/tabellen_bell_changelog.sql`
```diff
- Gelöscht
```
`− backups/rmc_doors-fix-20261015-092611.tar.gz`
```diff
- Gelöscht
```
`− backups/rmc_doors-skill-20261015-140323.tar.gz`
```diff
- Gelöscht
```
`− backups/webhook-versicherung-20261015-103034/discord_webhooks.json`
```diff
- Gelöscht
```
`− backups/webhook-versicherung-20261015-103034/webhook_links.lua`
```diff
- Gelöscht
```
`− cfg/rechte.cfg.bak-rolesync`
```diff
- Gelöscht
```
`− resources/.claude/settings.local.json`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_core/.claude/settings.local.json`
```diff
- Gelöscht
```

## 2026-12-10 16:23 Uhr
**+34** neu · **~107** geändert · **-8** gelöscht
`+ ox.db`
```diff
+ Neue Datei
```
`+ ox.db-shm`
```diff
+ Neue Datei
```
`+ ox.db-wal`
```diff
+ Neue Datei
```
`+ resources/[cd]/cd_bridge/client/integrations/voip.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/cfxlua-require/.github/FUNDING.yml`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/cfxlua-require/.gitignore`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/cfxlua-require/.luarc.default.jsonc`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/cfxlua-require/LICENSE`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/cfxlua-require/README.md`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/cfxlua-require/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/cfxlua-require/init.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/dist/client.js`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/dist/config.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/dist/dummy.js`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/dist/server/Entity-EyEvSWOK.js`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/dist/server/Ped-y3ROqPc4.js`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/dist/server/callback-Ii_aLvpi.js`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/dist/server/remote-class-D9jSi8j1.js`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/dist/server/server.js`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/dist/server/streaming-Cuw7nJ2T.js`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/dist/server/utils-FqvtmpKf.js`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/modules/Character.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/modules/Game/Entity.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/modules/Game/Ped.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/modules/Game/Player.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/modules/Game/Prop.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/modules/Game/Vehicle.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/modules/Logger.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/modules/RemoteClassConsumer.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/modules/SemVer.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/modules/User.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/resource/db.sql`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/resource/logger/fivemanage.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_lib/resource/logger/server.lua`
```diff
+ Neue Datei
```
`~ cfg/scripte.cfg`
```diff
-
-ensure testresource2
```
`~ resources/[cd]/cd_bridge/.fxap`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_bridge/client/core/callbacks.lua`
```diff
-                error_message = 'timed_out_after_5000ms',
+                error_message = 'timed_out_after_10000ms',
```
`~ resources/[cd]/cd_bridge/client/core/coords.lua`
```diff
+end
+
+-- ┌──────────────────────────────────────────────────────────────────┐
+-- │                           CHECK COORDS                           │
+-- └──────────────────────────────────────────────────────────────────┘
+
+if Cfg.BridgeDebug then
+    local checkCoordsList, checkCoordsIndex = {}, 0
+
+    local function teleportToCheckCoords(index)
```
`~ resources/[cd]/cd_bridge/client/core/freecam.lua`
```diff
-function stopFreecam()
+function stopFreecam(stayInPlace)
-        TeleportEntity(ped, coords, rot.z, {fade = false, skipGroundCheck = false})
+        TeleportEntity(ped, coords, rot.z, {fade = false, skipGroundCheck = stayInPlace == true})
+        local pressStart = nil
-                    stopFreecam()
+                    pressStart = GetGameTimer()
+
+            if pressStart then
+                if not freecamCam then
```
`~ resources/[cd]/cd_bridge/client/core/functions.lua`
```diff
-function PlayAnimation(animDict, animName, duration, loop)
+local animationId = 0
+function PlayAnimation(animDict, animName, duration, loop, flag)
+-- Shows/hides a persistent on-screen prompt.
+-- Uses the configured DrawTextUI; when none is configured, falls back to the standard GTA help text (top-left).
+-- Example: PromptText('show', '[E] Open'), PromptText('hide'). Calling 'show' again just swaps the text.
+local promptTextActive = nil
+function PromptText(action, text)
+    if HasDrawTextUI and HasDrawTextUI() then
+        return DrawTextUI(action, text)
```
`~ resources/[cd]/cd_bridge/client/core/street_names.lua`
```diff
-    local localeKey = streetNames[streetHash]
+    local localeKey = streetNames[streetHash % 0x100000000]
-    local localeKey = zoneNames[GetHashKey(zone)]
+    local localeKey = zoneNames[GetHashKey(zone) % 0x100000000]
-    return ''
+    return GetLabelText(zone)
+end
+
+function GetStreetNameKey(coords)
+    coords = coords or GetEntityCoords(PlayerPedId())
```
`~ resources/[cd]/cd_bridge/client/core/vehicle_functions.lua`
```diff
-local function NormalizeModelHash(hash)
-    hash = math.floor(hash)
-    if hash > 2147483647 then
-        hash = hash - 4294967296
-    elseif hash < -2147483648 then
-        hash = hash + 4294967296
-    end
-    return hash
-end
-
```
`~ resources/[cd]/cd_bridge/client/framework/esx.lua`
```diff
-    if not Player then return end
-    TBL(Player)
+    if not Player or not Player.accounts then return end
+end
+
+-- ┌──────────────────────────────────────────────────────────────────┐
+-- │                              STATUS                              │
+-- └──────────────────────────────────────────────────────────────────┘
+
+local statusValues = {hunger = 100, thirst = 100, stress = 0}
```
`~ resources/[cd]/cd_bridge/client/framework/other.lua`
```diff
+end
+
+-- ┌──────────────────────────────────────────────────────────────────┐
+-- │                              STATUS                              │
+-- └──────────────────────────────────────────────────────────────────┘
+
+function GetPlayerStatus()
+    return {hunger = 100, thirst = 100, stress = 0}
```
`~ resources/[cd]/cd_bridge/client/framework/qbcore.lua`
```diff
-    if not Player then return end
+    if not Player or not Player.money then return end
+end
+
+-- ┌──────────────────────────────────────────────────────────────────┐
+-- │                              STATUS                              │
+-- └──────────────────────────────────────────────────────────────────┘
+
+function GetPlayerStatus()
+    local player = GetPlayer()
```
`~ resources/[cd]/cd_bridge/client/framework/qbox.lua`
```diff
-    if not Player then return end
+    if not Player or not Player.money then return end
+end
+
+-- ┌──────────────────────────────────────────────────────────────────┐
+-- │                              STATUS                              │
+-- └──────────────────────────────────────────────────────────────────┘
+
+function GetPlayerStatus()
+    local player = QBX.PlayerData
```
`~ resources/[cd]/cd_bridge/client/framework/standalone.lua`
```diff
+end
+
+-- ┌──────────────────────────────────────────────────────────────────┐
+-- │                              STATUS                              │
+-- └──────────────────────────────────────────────────────────────────┘
+
+function GetPlayerStatus()
+    return {hunger = 100, thirst = 100, stress = 0}
```
`~ resources/[cd]/cd_bridge/client/framework/vrp.lua`
```diff
+end
+
+-- ┌──────────────────────────────────────────────────────────────────┐
+-- │                              STATUS                              │
+-- └──────────────────────────────────────────────────────────────────┘
+
+function GetPlayerStatus()
+    return {hunger = 100, thirst = 100, stress = 0}
```
`~ resources/[cd]/cd_bridge/client/init.lua`
```diff
+Include('client/integrations/voip.lua')
```
`~ resources/[cd]/cd_bridge/client/integrations/drawtextui.lua`
```diff
+-- Returns true when a supported DrawTextUI resource is configured (not 'none').
+function HasDrawTextUI()
+    return drawTextUIHandler ~= drawTextUIHandlers.none
+end
+
```
`~ resources/[cd]/cd_bridge/client/integrations/hud.lua`
```diff
+    if GetResourceState('cd_hud') == 'started' then
+        if state then
+            TriggerEvent('cd_hud:Player:ShowHud')
+            TriggerEvent('cd_hud:Vehicle:ShowHud')
+        else
+            TriggerEvent('cd_hud:Player:HideHud')
+            TriggerEvent('cd_hud:Vehicle:HideHud')
+        end
+    end
```
`~ resources/[cd]/cd_bridge/client/integrations/vehicle_fuel.lua`
```diff
+
+    return fuel
```
`~ resources/[cd]/cd_bridge/fxmanifest.lua`
```diff
-version '1.5.0'
+version '1.5.1'
```
`~ resources/[cd]/cd_bridge/locales/lua/AR.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['AR'] = { -- arabic
-    -- Codesign Scripts
-    ['title'] = 'العنوان',
-    ['cd_dispatch3d'] = 'الإرسال',
-    ['cd_doorlock'] = 'قفل الأبواب',
-    ['cd_eventcalendar'] = 'تقويم الفعاليات',
-    ['cd_garage'] = 'مرآب',
-    ['cd_mechanic'] = 'ميكانيكي',
```
`~ resources/[cd]/cd_bridge/locales/lua/CZ.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['CZ'] = { -- czech
-    -- Codesign Scripts
-    ['title'] = 'Název',
-    ['cd_dispatch3d'] = 'Dispečink',
-    ['cd_doorlock'] = 'Zámek dveří',
-    ['cd_eventcalendar'] = 'Kalendář událostí',
-    ['cd_garage'] = 'Garáž',
-    ['cd_mechanic'] = 'Mechanik',
```
`~ resources/[cd]/cd_bridge/locales/lua/DE.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['DE'] = { -- german
-    -- Codesign Scripts
-    ['title'] = 'Titel',
-    ['cd_dispatch3d'] = 'Dispatch',
-    ['cd_doorlock'] = 'Türschloss',
-    ['cd_eventcalendar'] = 'Veranstaltungskalender',
-    ['cd_garage'] = 'Garage',
-    ['cd_mechanic'] = 'Mechaniker',
```
`~ resources/[cd]/cd_bridge/locales/lua/DK.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['DK'] = { -- danish
-    -- Codesign Scripts
-    ['title'] = 'Titel',
-    ['cd_dispatch3d'] = 'Dispatch',
-    ['cd_doorlock'] = 'Dørlås',
-    ['cd_eventcalendar'] = 'Begivenhedskalender',
-    ['cd_garage'] = 'Garage',
-    ['cd_mechanic'] = 'Mekaniker',
```
`~ resources/[cd]/cd_bridge/locales/lua/EN.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['EN'] = { -- english
-    -- Codesign Scripts
-    ['title'] = 'Title',
-    ['cd_dispatch3d'] = 'Dispatch',
-    ['cd_doorlock'] = 'Doorlock',
-    ['cd_eventcalendar'] = 'Event Calendar',
-    ['cd_garage'] = 'Garage',
-    ['cd_mechanic'] = 'Mechanic',
```
`~ resources/[cd]/cd_bridge/locales/lua/ES.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['ES'] = { -- spanish
-    -- Codesign Scripts
-    ['title'] = 'Título',
-    ['cd_dispatch3d'] = 'Despacho',
-    ['cd_doorlock'] = 'Cerraduras',
-    ['cd_eventcalendar'] = 'Calendario de Eventos',
-    ['cd_garage'] = 'Garaje',
-    ['cd_mechanic'] = 'Mecánico',
```
`~ resources/[cd]/cd_bridge/locales/lua/FR.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['FR'] = { -- french
-    -- Codesign Scripts
-    ['title'] = 'Titre',
-    ['cd_dispatch3d'] = 'Dispatch',
-    ['cd_doorlock'] = 'Verrouillage',
-    ['cd_eventcalendar'] = 'Calendrier des Événements',
-    ['cd_garage'] = 'Garage',
-    ['cd_mechanic'] = 'Mécanicien',
```
`~ resources/[cd]/cd_bridge/locales/lua/HI.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['HI'] = { -- hindi
-    -- Codesign Scripts
-    ['title'] = 'शीर्षक',
-    ['cd_dispatch3d'] = 'डिस्पैच',
-    ['cd_doorlock'] = 'दरवाज़ा लॉक',
-    ['cd_eventcalendar'] = 'इवेंट कैलेंडर',
-    ['cd_garage'] = 'गैरेज',
-    ['cd_mechanic'] = 'मैकेनिक',
```
`~ resources/[cd]/cd_bridge/locales/lua/IT.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['IT'] = { -- italian
-    -- Codesign Scripts
-    ['title'] = 'Titolo',
-    ['cd_dispatch3d'] = 'Centrale',
-    ['cd_doorlock'] = 'Blocco Porte',
-    ['cd_eventcalendar'] = 'Calendario Eventi',
-    ['cd_garage'] = 'Garage',
-    ['cd_mechanic'] = 'Meccanico',
```
`~ resources/[cd]/cd_bridge/locales/lua/JA.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['JA'] = { -- japanese
-    -- Codesign Scripts
-    ['title'] = 'タイトル',
-    ['cd_dispatch3d'] = 'ディスパッチ',
-    ['cd_doorlock'] = 'ドアロック',
-    ['cd_eventcalendar'] = 'イベントカレンダー',
-    ['cd_garage'] = 'ガレージ',
-    ['cd_mechanic'] = '整備士',
```
`~ resources/[cd]/cd_bridge/locales/lua/KR.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['KR'] = { -- korean
-    -- Codesign Scripts
-    ['title'] = '제목',
-    ['cd_dispatch3d'] = 'Dispatch',
-    ['cd_doorlock'] = '문 잠금',
-    ['cd_eventcalendar'] = '이벤트 달력',
-    ['cd_garage'] = '차고',
-    ['cd_mechanic'] = '정비사',
```
`~ resources/[cd]/cd_bridge/locales/lua/NL.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['NL'] = { -- dutch
-    -- Codesign Scripts
-    ['title'] = 'Titel',
-    ['cd_dispatch3d'] = 'Meldkamer',
-    ['cd_doorlock'] = 'Deurslot',
-    ['cd_eventcalendar'] = 'Evenementenkalender',
-    ['cd_garage'] = 'Garage',
-    ['cd_mechanic'] = 'Monteur',
```
`~ resources/[cd]/cd_bridge/locales/lua/NO.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['NO'] = { -- norwegian
-    -- Codesign Scripts
-    ['title'] = 'Tittel',
-    ['cd_dispatch3d'] = 'Dispatch',
-    ['cd_doorlock'] = 'Dørlås',
-    ['cd_eventcalendar'] = 'Hendelseskalender',
-    ['cd_garage'] = 'Garasje',
-    ['cd_mechanic'] = 'Mekaniker',
```
`~ resources/[cd]/cd_bridge/locales/lua/PL.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['PL'] = { -- polish
-    -- Codesign Scripts
-    ['title'] = 'Tytuł',
-    ['cd_dispatch3d'] = 'Dyspozytornia',
-    ['cd_doorlock'] = 'Zamek drzwi',
-    ['cd_eventcalendar'] = 'Kalendarz Wydarzeń',
-    ['cd_garage'] = 'Garaż',
-    ['cd_mechanic'] = 'Mechanik',
```
`~ resources/[cd]/cd_bridge/locales/lua/PT-BR.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['PT-BR'] = { -- brazilian portuguese
-    -- Codesign Scripts
-    ['title'] = 'Título',
-    ['cd_dispatch3d'] = 'Despacho',
-    ['cd_doorlock'] = 'Fechadura',
-    ['cd_eventcalendar'] = 'Calendário de Eventos',
-    ['cd_garage'] = 'Garagem',
-    ['cd_mechanic'] = 'Mecânico',
```
`~ resources/[cd]/cd_bridge/locales/lua/PT.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['PT'] = { -- portuguese (eu)
-    -- Codesign Scripts
-    ['title'] = 'Título',
-    ['cd_dispatch3d'] = 'Despacho',
-    ['cd_doorlock'] = 'Tranca de Porta',
-    ['cd_eventcalendar'] = 'Calendário de Eventos',
-    ['cd_garage'] = 'Garagem',
-    ['cd_mechanic'] = 'Mecânico',
```
`~ resources/[cd]/cd_bridge/locales/lua/RU.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['RU'] = { -- russian
-    -- Codesign Scripts
-    ['title'] = 'Название',
-    ['cd_dispatch3d'] = 'Диспетчер',
-    ['cd_doorlock'] = 'Замки дверей',
-    ['cd_eventcalendar'] = 'Календарь событий',
-    ['cd_garage'] = 'Гараж',
-    ['cd_mechanic'] = 'Механик',
```
`~ resources/[cd]/cd_bridge/locales/lua/SE.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['SE'] = { -- swedish
-    -- Codesign Scripts
-    ['title'] = 'Titel',
-    ['cd_dispatch3d'] = 'Dispatch',
-    ['cd_doorlock'] = 'Dörrlås',
-    ['cd_eventcalendar'] = 'Evenemangskalender',
-    ['cd_garage'] = 'Garage',
-    ['cd_mechanic'] = 'Mekaniker',
```
`~ resources/[cd]/cd_bridge/locales/lua/TR.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['TR'] = { -- turkish
-    -- Codesign Scripts
-    ['title'] = 'Başlık',
-    ['cd_dispatch3d'] = 'Merkez',
-    ['cd_doorlock'] = 'Kapı Kilidi',
-    ['cd_eventcalendar'] = 'Etkinlik Takvimi',
-    ['cd_garage'] = 'Garaj',
-    ['cd_mechanic'] = 'Tamirci',
```
`~ resources/[cd]/cd_bridge/locales/lua/UA.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['UA'] = { -- ukrainian
-    -- Codesign Scripts
-    ['title'] = 'Заголовок',
-    ['cd_dispatch3d'] = 'Диспетчер',
-    ['cd_doorlock'] = 'Замки дверей',
-    ['cd_eventcalendar'] = 'Календар подій',
-    ['cd_garage'] = 'Гараж',
-    ['cd_mechanic'] = 'Механік',
```
`~ resources/[cd]/cd_bridge/locales/lua/ZH.lua`
```diff
-BridgeLocalesTable = BridgeLocalesTable or {}
-
-BridgeLocalesTable['ZH'] = { -- chinese (simplified)
-    -- Codesign Scripts
-    ['title'] = '标题',
-    ['cd_dispatch3d'] = '调度',
-    ['cd_doorlock'] = '门锁',
-    ['cd_eventcalendar'] = '活动日历',
-    ['cd_garage'] = '车库',
-    ['cd_mechanic'] = '技工',
```
`~ resources/[cd]/cd_bridge/server/core/callbacks.lua`
```diff
-local ROUTES = {}
-
-local function sendClientEvent(eventName, source, ...)
-    local args = {...}
-    local payload = msgpack.pack(args)
-
-    if #payload >= 100000 then
-        TriggerLatentClientEvent(eventName, source, 500000, table.unpack(args))
-    else
-        TriggerClientEvent(eventName, source, table.unpack(args))
```
`~ resources/[cd]/cd_bridge/server/core/debug.lua`
```diff
-local runtimeSide = IsDuplicityVersion() and 'server' or 'client'
-
-local function getFrameworkVersion()
-    if Cfg.Framework == 'esx' then
-        return GetResourceState('es_extended') == 'started' and  GetResourceMetadata('es_extended', 'version', 0) or 'unknown'
-    elseif Cfg.Framework == 'qbcore' then
-        return GetResourceState('qb-core') == 'started' and GetResourceMetadata('qb-core', 'version', 0) or 'unknown'
-    elseif Cfg.Framework == 'qbox' then
-        return GetResourceState('qbx_core') == 'started' and GetResourceMetadata('qbx_core', 'version', 0) or 'unknown'
-    elseif Cfg.Framework == 'vrp' then
```
`~ resources/[cd]/cd_bridge/server/core/startup_config_validation.lua`
```diff
-function GetMissingPreStartItems(resource)
-    while not PreStartItemsChecked[resource] do Wait(100) end
+function GetMissingPreStartItems(resource, timeout)
+    if Cfg.Inventory == 'none' then return {} end
+
+    timeout = GetGameTimer() + (timeout or 60000)
+    while not PreStartItemsChecked[resource] do
+        Wait(100)
+        if GetGameTimer() > timeout then
+            WARN('6283', '[GetMissingPreStartItems] Timed out waiting for the pre start item check of '..tostring(resource)..', skipping missing item checks.')
```
`~ resources/[cd]/cd_bridge/server/framework/esx.lua`
```diff
+
+    elseif money_type == 'black_money' then
+        return Player.getAccount('black_money').money
+
+    elseif money_type == 'black_money' then
+        Player.addAccountMoney('black_money', amount, reason)
+
+    elseif money_type == 'black_money' then
+        Player.removeAccountMoney('black_money', amount, reason)
+        return true
```
`~ resources/[cd]/cd_bridge/server/framework/other.lua`
```diff
+
+    elseif money_type == 'black_money' then
+        return 0
```
`~ resources/[cd]/cd_bridge/server/framework/qbcore.lua`
```diff
+
+    elseif money_type == 'black_money' then
+        return Player.PlayerData.money['black_money'] or 0
+
+    elseif money_type == 'black_money' then
+        Player.Functions.AddMoney('black_money', amount, reason)
+
+    elseif money_type == 'black_money' then
+        Player.Functions.RemoveMoney('black_money', amount, reason)
+        return true
```
`~ resources/[cd]/cd_bridge/server/framework/qbox.lua`
```diff
+
+    elseif money_type == 'black_money' then
+        return exports.qbx_core:GetMoney(source, 'black_money') or 0
+
+    elseif money_type == 'black_money' then
+        exports.qbx_core:AddMoney(source, 'black_money', amount, reason)
+
+    elseif money_type == 'black_money' then
+        exports.qbx_core:RemoveMoney(source, 'black_money', amount, reason)
+        return true
```
`~ resources/[cd]/cd_bridge/server/framework/vrp.lua`
```diff
+
+    elseif money_type == 'black_money' then
+        return 0
```
`~ resources/[cd]/cd_bridge/shared/auto_detect.lua`
```diff
+    },
+    Voip = {
+        'pma-voice',
+        'mumble-voip',
+        'saltychat',
+    Voip = Cfg.Voip,
+    if Cfg.Voip == 'auto_detect' or (Cfg.Voip == 'none' and ConfigBeforeAutoDetect.Voip == 'auto_detect') then
+        Cfg.Voip = detect(AutoDetectResources.Voip, 'none')
+        if RefreshVoipHandler then
+            RefreshVoipHandler()
```
`~ resources/[cd]/cd_bridge/shared/config.lua`
```diff
-Cfg = {}
-
-
-Cfg.Framework = 'auto_detect'
-
-Cfg.Database = 'auto_detect'
-
-Cfg.Language = 'DE'
-
-Cfg.BridgeDebug = false -- General debug prints, plus debug commands for all players. Turn off on a live server.
```
`~ resources/[cd]/cd_bridge/shared/debug.lua`
```diff
-local SIDE = IsDuplicityVersion() and 'server' or 'client'
-
-function PrintDebugErrorCommands()
-    local title = Locale('debug_error_commands')
-    local serverOnly = Locale('command_list_server_only')
-    local serverClient = Locale('command_list_server_client')
-    local clientOnly = Locale('command_list_client_only')
-
-    local sections = {
-        {
```
`~ resources/[cd]/cd_bridge/shared/file_loader.lua`
```diff
+    'client/integrations/voip.lua',
```
`~ resources/[cd]/cd_bridge/shared/functions.lua`
```diff
-    if state == 'missing' or state == 'unknown' then
+    if state == 'missing' then
```
`~ resources/[cd]/cd_garage/.fxap`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/client/garage/inside_garage.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/client/garage/quick_garage.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/client/garage/return_vehicle.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/client/garage/sort_vehicle_data.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/client/garage/store_vehicle.lua`
```diff
+    local plate = data.vehicle and GetPlate(data.vehicle)
-    if storedSuccessfully then
-        local plate = GetPlate(data.vehicle)
-        local vehicleData, vehicleDataIndex = GetVehicleDataFromVehiclePlate(plate)
-        PlayerVehicles[vehicleDataIndex].in_garage = 1
+    if storedSuccessfully and plate then
+        local _, vehicleDataIndex = GetVehicleDataFromVehiclePlate(plate)
+        if not vehicleDataIndex then
+            local cleanPlate = plate:gsub('%s+', '')
+            for index, v in pairs(PlayerVehicles or {}) do
```
`~ resources/[cd]/cd_garage/client/garage/transfer_garage.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/client/main/admin_setup.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/client/main/client.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/compatibility/server/vehicle_keys.lua`
```diff
+    local src = source
+    if not vehicle or not GetPlayerName(src) then return end
+
-    TriggerClientEvent('cd_garage:VehicleKeys:SetVehicleHotwired', source, netId, plate)
+    TriggerClientEvent('cd_garage:VehicleKeys:SetVehicleHotwired', src, netId, plate)
+    local src = source
+    if not vehicle or not GetPlayerName(src) then return end
+
-    TriggerClientEvent('cd_garage:RemoveKeys', source, plate, vehicle)
+    TriggerClientEvent('cd_garage:RemoveKeys', src, plate, vehicle)
```
`~ resources/[cd]/cd_garage/fxmanifest.lua`
```diff
-version '6.3.5'
+version '6.3.7'
```
`~ resources/[cd]/cd_garage/server/features/impound.lua`
```diff
-end)
-
-exports('ApiUnimpound', function(plate, spawnVehicle)
-    local okRun, err = pcall(removeVehicleFromImpound, 0, plate, spawnVehicle == true)
-    if not okRun then print('^3[cd_garage] ApiUnimpound: ' .. tostring(err) .. '^7') end
-    return true
-end)
+end)
```
`~ resources/[cd]/cd_garage/server/features/property_garages.lua`
```diff
-RegisterServerEvent('cd_garage:PropertyGarage:Create', function(newGarageData)
-    CreatePropertyGarage(source, newGarageData)
-end)
-
-function CreatePropertyGarage(src, newGarageData)
-    if not TypeCheck(newGarageData, 'table', '6545', 'data nil or not a table in cd_garage:PropertyGarage:Create') then
-        return
-    end
-
-    local garageId = GenerateUniqueId(12)
```
`~ resources/[cd]/cd_garage/server/features/vehicle_functions.lua`
```diff
-local VehicleSpawnLocks = {}
-function CanVehicleSpawnFromThisGarage(plate, shellCoords, persistantSpawn, garageRaideSpawn)
-    if persistantSpawn then
-        return {
-            result = true
-        }
-    end
-
-    local fakeData = FakePlateTable and FakePlateTable[plate]
-    if fakeData and fakeData.originalplate then
```
`~ resources/[cd]/cd_garage/server/garage/get_vehicles.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/server/garage/return_vehicle.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/server/garage/store_vehicle.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/server/garage/transfer_garage.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/server/main/admin_setup.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[cd]/cd_garage/server/main/server.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_lib/README.md`
```diff
-# ox_lib
+# Ox Framework
-A comprehensive FiveM development library that streamlines resource creation through shared utilities, UI components, and common framework abstractions.
+A development framework for FiveM, providing Lua and TypeScript developers with a modular runtime, reusable APIs, and UI components.
+
+Unlike traditional FiveM frameworks, Ox is designed to work alongside your existing resources and frameworks, including ESX and QBCore, rather than replace or conflict with them. Build secure, maintainable resources with less boilerplate, without locking your code into a particular framework.
-For guidelines to contributing to the project, and to see our Contributor License Agreement, see [CONTRIBUTING.md](./CONTRIBUTING.md)\
+</div>
+
+For guidelines to contributing to the project, and to see our Contributor License Agreement, see [CONTRIBUTING.md](./CONTRIBUTING.md).
```
`~ resources/[manuell_start]/ox_lib/fxmanifest.lua`
```diff
+name 'ox_lib'
+author 'Overextended'
+version '3.43.1'
+license 'LGPL-3.0-or-later'
-lua54 'yes'
-name 'ox_lib'
-author 'Overextended'
-version '3.40.3'
-license 'LGPL-3.0-or-later'
-repository 'https://github.com/overextended/ox_lib'
```
`~ resources/[manuell_start]/ox_lib/imports/callback/client.lua`
```diff
-    if promise then
-        SetTimeout(callbackTimeout, function() promise:reject(("callback event '%s' timed out"):format(key)) end)
+    SetTimeout(callbackTimeout, function()
+        if not pendingCallbacks[key] then return end
+
+        local err = ("callback event '%s' timed out"):format(key)
+        pendingCallbacks[key] = nil
+        if promise then promise:reject(err) else error(err, 2) end
+    end)
+
```
`~ resources/[manuell_start]/ox_lib/imports/callback/server.lua`
```diff
-    if promise then
-        SetTimeout(callbackTimeout, function() promise:reject(("callback event '%s' timed out"):format(key)) end)
+    SetTimeout(callbackTimeout, function()
+        if not pendingCallbacks[key] then return end
+
+        local err = ("callback event '%s' timed out"):format(key)
+        pendingCallbacks[key] = nil
+        if promise then promise:reject(err) else error(err, 2) end
+    end)
+
```
`~ resources/[manuell_start]/ox_lib/imports/class/shared.lua`
```diff
+---@diagnostic disable
-
+---@deprecated
```
`~ resources/[manuell_start]/ox_lib/imports/gameEntity/shared.lua`
```diff
-    https://github.com/overextended/ox_lib
-
-    This file is licensed under LGPL-3.0 or higher <https://www.gnu.org/licenses/lgpl-3.0.en.html>
-
-    Copyright © 2025 Linden <https://github.com/thelindat>
-]]
-
-local isServer = lib.context == 'server'
-local allowStateBagReplication = isServer or not GetConvarBool('sv_stateBagStrictMode', false)
-
```
`~ resources/[manuell_start]/ox_lib/imports/hook/shared.lua`
```diff
+    self.nextHookId = 0
+    self.nextHookId = self.nextHookId + 1
+
-    hook.hookId = ('%s:%s:%s'):format(hook.resource, self.event, idx)
+    hook.hookId = ('%s:%s:%s'):format(hook.resource, self.event, self.nextHookId)
```
`~ resources/[manuell_start]/ox_lib/imports/ped/shared.lua`
```diff
-    https://github.com/overextended/ox_lib
-
-    This file is licensed under LGPL-3.0 or higher <https://www.gnu.org/licenses/lgpl-3.0.en.html>
-
-    Copyright © 2025 Linden <https://github.com/thelindat>
-]]
-
-lib.ped = Class('Ped', lib.gameEntity)
-lib.ped.type = lib.ped.__name
-
```
`~ resources/[manuell_start]/ox_lib/imports/player/shared.lua`
```diff
-    https://github.com/overextended/ox_lib
-
-    This file is licensed under LGPL-3.0 or higher <https://www.gnu.org/licenses/lgpl-3.0.en.html>
-
-    Copyright © 2025 Linden <https://github.com/thelindat>
-]]
-
-local isServer = lib.context == 'server'
-
-lib.player = Class('Player', lib.ped)
```
`~ resources/[manuell_start]/ox_lib/imports/prop/shared.lua`
```diff
-    https://github.com/overextended/ox_lib
+---@see Prop
+---@deprecated
+lib.prop = require 'Ox.Game.Prop'
-    This file is licensed under LGPL-3.0 or higher <https://www.gnu.org/licenses/lgpl-3.0.en.html>
-
-    Copyright © 2025 Linden <https://github.com/thelindat>
-]]
-
-lib.prop = Class('Prop', lib.gameEntity)
```
`~ resources/[manuell_start]/ox_lib/imports/timer/shared.lua`
```diff
-    if self.private.triggerOnEnd then
+    if self.private.triggerOnEnd and self.onEnd then
```
`~ resources/[manuell_start]/ox_lib/imports/uuid/shared.lua`
```diff
-    return version == 7 and (variant & 0x8) == 0x8
+    return version == 7 and (variant & 0xc) == 0x8
```
`~ resources/[manuell_start]/ox_lib/imports/vehicle/shared.lua`
```diff
-    https://github.com/overextended/ox_lib
-
-    This file is licensed under LGPL-3.0 or higher <https://www.gnu.org/licenses/lgpl-3.0.en.html>
-
-    Copyright © 2025 Linden <https://github.com/thelindat>
-]]
-
-
-lib.vehicle = Class('Vehicle', lib.gameEntity)
-lib.vehicle.type = lib.vehicle.__name
```
`~ resources/[manuell_start]/ox_lib/init.lua`
```diff
+    isEnhanced = IsGameEnhancedVersion and IsGameEnhancedVersion() or GetConvar('gamename', '') == 'gta5enhanced'
-if status ~= true then error(status, 2) end
+if status ~= true then error(status, 1) end
+_ENV.lib = lib
-load(LoadResourceFile(lib.name, 'require.lua'), 'require')(lib)
-
-_ENV.lib = lib
-require 'Ox.Class'
+---https://github.com/citizenfx/fivem/pull/3590 (:
+if lib.context == 'client' and cache.game == 'fivem' and (not GetEntitiesInRadius or GetEntitiesInRadius(0.0, 0.0, 0.0, 0.0, 1, false, {}) == nil) then
```
`~ resources/[manuell_start]/ox_lib/locales/cs.json`
```diff
-}
+}
```
`~ resources/[manuell_start]/ox_lib/locales/da.json`
```diff
-}
+}
```
`~ resources/[manuell_start]/ox_lib/locales/el.json`
```diff
-    "language": "Ελληνικά",
-    "settings": "Ρυθμίσεις",
-    "ui": {
-      "cancel": "Ακύρωση",
-      "close": "Κλείσιμο",
-      "confirm": "Επιβεβαίωση",
-      "more": "Περισσότερα...",
-      "settings": {
-        "locale": "Αλλαγή γλώσσας",
-        "locale_description": "Τρέχουσα γλώσσα: ${language} (%s)",
```
`~ resources/[manuell_start]/ox_lib/locales/en.json`
```diff
+  "session": {
+    "verification_failed": "Unable to verify your account. Please try again.",
+    "verification_error": "Failed to check the connection for %s [%d]."
+  },
+  "ban": {
+    "notice": "You have been banned.",
+    "issued_on": "Ban issued on %s UTC.",
+    "issued": "${ban.notice}\n${ban.issued_on}",
+    "multiple": "You have %d active bans.\n${ban.issued_on}",
+    "permanent": "Your ban is permanent.",
```
`~ resources/[manuell_start]/ox_lib/locales/ro.json`
```diff
-    "language": "Română",
-    "settings": "Setări",
-    "ui": {
-      "cancel": "Anulează",
-      "close": "Închide",
-      "confirm": "Confirmă",
-      "more": "Mai multe...",
-      "settings": {
-        "locale": "Schimbă limba",
-        "locale_description": "Limba actuală: ${language} (%s)",
```
`~ resources/[manuell_start]/ox_lib/modules/Class.lua`
```diff
-function Class(name, super)
+local function Class(name, super)
+_ENV.Class = Class
+
```
`~ resources/[manuell_start]/ox_lib/require.lua`
```diff
-    https://github.com/overextended/ox_lib
+-- See https://github.com/overextended/cfxlua-require
-    This file is licensed under LGPL-3.0 or higher <https://www.gnu.org/licenses/lgpl-3.0.en.html>
-
-    Copyright © 2025 Linden <https://github.com/thelindat>
-]]
-
-local lib = lib or ...
-local loaded = {}
-local _require = require
```
`~ resources/[manuell_start]/ox_lib/resource/client.lua`
```diff
+local Vehicle = require 'Ox.Game.Vehicle'
+local Prop = require 'Ox.Game.Prop'
+local GameEntity = require 'Ox.Game.Entity'
-
-    local entity = IsEntityAVehicle(handle) and lib.vehicle:new(handle) or lib.object:new(handle)
+    local entity = GameEntity.fromHandle(handle) --[[@as Prop | Vehicle]]
```
`~ resources/[manuell_start]/ox_lib/resource/init.lua`
```diff
+local loadStatus = 'ox_lib has not yet loaded.'
-lib = setmetatable({
+lib = {
-}, {
+}
+
+lib = setmetatable(lib, {
-            exports(key, fn)
+            AddEventHandler(('__cfx_export_ox_lib_%s'):format(key), function(setCB)
+                setCB(fn)
```
`~ resources/[manuell_start]/ox_lib/resource/interface/client/context.lua`
```diff
+---@field position? 'top-left' | 'top-right' | 'bottom-left' | 'bottom-right'
+            position = data.position,
```
`~ resources/[manuell_start]/ox_lib/resource/interface/client/radial.lua`
```diff
-    local menuResource = currentRadial and currentRadial.resource or item.resource
+    local menuResource = item.resource or currentRadial and currentRadial.resource
```
`~ resources/[manuell_start]/ox_lib/resource/server.lua`
```diff
-
-local ignoreSecurityAdvisory = lib.array.reduce(json.decode(GetConvar('ox:ignoreSecurityAdvisory', "")) or {}, function(acc, value)
-    acc[value] = true
-    return acc
-end, {})
-
-if GetResourceState('qb-core') ~= 'missing' then
-    ignoreSecurityAdvisory.stateBagStrictMode = true
-end
-
```
`~ resources/[manuell_start]/ox_lib/resource/state/server.lua`
```diff
+local Vehicle = require 'Ox.Game.Vehicle'
-    local vehicle = lib.vehicle:new(payload.entityId)
+    local vehicle = Vehicle.fromHandle(payload.entityId)
```
`~ resources/[manuell_start]/ox_lib/resource/vehicleProperties/client.lua`
```diff
+local Vehicle = require 'Ox.Game.Vehicle'
-    local vehicle = lib.vehicle:new(entity)
+    local vehicle = Vehicle.fromHandle(entity)
```
`~ resources/[manuell_start]/oxmysql/dist/build.js`
```diff
+function splitOnce(str, separator) {
+  const index = str.indexOf(separator);
+  return index === -1 ? [str, void 0] : [str.slice(0, index), str.slice(index + 1)];
+}
+__name(splitOnce, "splitOnce");
+function decodeUriComponent(str) {
+  if (!str) return str;
+  try {
+    return decodeURIComponent(str);
+  } catch {
```
`~ resources/[manuell_start]/oxmysql/fxmanifest.lua`
```diff
-version '2.14.3'
+version '2.14.4'
```
`~ resources/[manuell_start]/oxmysql/logger/fivemanage.js`
```diff
-if (!apiKey) return console.warning(`convar "FIVEMANAGE_LOGS_API_KEY" has not been set`);
+if (!apiKey) return console.warn(`convar "FIVEMANAGE_LOGS_API_KEY" has not been set`);
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-10T13:50:09Z","categoryId":"1551161549018759170","webhooks":{"afk":{"url":"https://discord.com/api/webhooks/1512475306554953789/***","channelId":"1512475286229356617","webhookId":"1512475306554953789"},"minijobs":{"url":"https://discord.com/api/webhooks/1570426351809335326/***
+{"webhooks":{"esx_chat":{"webhookId":"1557386337580220497","url":"https://discord.com/api/webhooks/1557386337580220497/***","channelId":"1557386335512305664"},"freecam_photo":{"webhookId":"1551520460649406564","url":"https://discord.com/api/webhooks/1551520460649406564/***","channelId":"15515197886
```
`~ server.cfg`
```diff
(Secrets — Inhalt unterdrückt)
```
`~ server.cfg.bkp`
```diff
(Secrets — Inhalt unterdrückt)
```
`− resources/[manuell_start]/ox_lib/imports/ped/client.lua`
```diff
- Gelöscht
```
`− resources/[manuell_start]/ox_lib/imports/ped/server.lua`
```diff
- Gelöscht
```
`− resources/[manuell_start]/ox_lib/imports/prop/client.lua`
```diff
- Gelöscht
```
`− resources/[manuell_start]/ox_lib/imports/prop/server.lua`
```diff
- Gelöscht
```
`− resources/[manuell_start]/ox_lib/imports/vehicle/client.lua`
```diff
- Gelöscht
```
`− resources/[manuell_start]/ox_lib/imports/vehicle/server.lua`
```diff
- Gelöscht
```
`− resources/[manuell_start]/oxmysql/LICENSE`
```diff
- Gelöscht
```
`− resources/[manuell_start]/oxmysql/README.md`
```diff
- Gelöscht
```

## 2026-12-10 15:24 Uhr
**+30** neu · **~134** geändert · **-32** gelöscht
`+ resources/[lb]/lb-phone/lib/server/events.lua`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/qbxlint.toml`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/AppProvider-Bcn_GI4r.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/AppProvider-CpRv32qy.css`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Camera-pJAORPSQ.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Clock-CBikiqfB.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Crypto-CzUIJFMX.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Garage-qgrjRKex.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Home-CG0ZAkCj.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Instagram-B6ADVaZE.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/LoadingLabel-Ct0vdN0C.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/LoadingLabel-D714m5Ct.css`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Marketplace-CSFjyGFY.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Messages-BIw6M_RP.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Messages-CTd7E2JJ.css`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Music-EGiKPMLW.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Phone-CZeefEkf.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Services-3qcmrld5.css`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Services-BWLYq4gV.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Settings-CdoKFfdx.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Switch-r8bnNmkc.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Tiktok-DLKF7PYu.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Tiktok-YOcEejWc.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Tinder-DAzMn9I6.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Twitter-BsZ_lIdM.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/Twitter-CGoBbQoR.css`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/VoiceMemo-Dx2UkU6I.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/YellowPages-B3hBV9jA.js`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/index-B115Cu3T.css`
```diff
+ Neue Datei
```
`+ resources/[lb]/lb-phone/ui/dist/assets/index-q_3e6kBS.js`
```diff
+ Neue Datei
```
`~ resources/[lb]/lb-phone/.fxap`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/custom.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/appstore.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/camera.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/clock.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/mail.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/maps.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/messages.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/notes.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/phone.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/voicememo.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/default/weather.lua`
```diff
-        local currentWeather, nextWeather, nextWeatherPercent = GetWeatherTypeTransition()
+        local currentWeather, _, _ = GetWeatherTypeTransition()
```
`~ resources/[lb]/lb-phone/client/apps/framework/home/rtx_housing.lua`
```diff
-		Citizen.Wait(500)
+		Wait(500)
-		Citizen.Wait(500)
+		Wait(500)
-		Citizen.Wait(1000)
+		Wait(1000)
```
`~ resources/[lb]/lb-phone/client/apps/framework/services.lua`
```diff
-local function GetCompany(company)
-    for i = 1, #Config.Companies.Services do
-        local jobData = Config.Companies.Services[i]
+---@return ServiceCompany[]
+function FormatServicesForUI()
+    local services = table.deep_clone(Config.Companies.Services)
-        if jobData.job == company then
-            return jobData
-        end
+    for i = 1, #services do
```
`~ resources/[lb]/lb-phone/client/apps/other/crypto.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/other/darkchat.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/other/marketplace.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/other/music.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/other/pages.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/social/instagram.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/social/tiktok.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/social/tinder.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/apps/social/twitter.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/client.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/custom/frameworks/esx/esx.lua`
```diff
-        if not Config.Item.Unique then
-            AwaitCallback("nameNumber:sync")
-        end
-
-if not Config.Item.Unique then
-    AwaitCallback("nameNumber:sync") -- hand over the number of a deleted character with the same name before the phone loads
-end
-
```
`~ resources/[lb]/lb-phone/client/custom/frameworks/esx/item.lua`
```diff
-if Config.Item.Require and not Config.Item.Unique then
-    local hadPhoneItem
-    local reloading = false
-
-    CreateThread(function()
-        while not FrameworkLoaded do
-            Wait(500)
-        end
-
-        Wait(2000)
```
`~ resources/[lb]/lb-phone/client/custom/frameworks/ox.lua`
```diff
-    return AwaitCallback("services:depositMoney", amount)
+    return AwaitCallback("services:depositMoney", amount) or false
-    return AwaitCallback("services:withdrawMoney", amount)
+    return AwaitCallback("services:withdrawMoney", amount) or false
```
`~ resources/[lb]/lb-phone/client/custom/frameworks/qb/services.lua`
```diff
-        return AwaitCallback("services:addMoney", amount)
+        return AwaitCallback("services:addMoney", amount) or false
-        return AwaitCallback("services:removeMoney", amount)
+        return AwaitCallback("services:removeMoney", amount) or false
```
`~ resources/[lb]/lb-phone/client/custom/frameworks/qbox/services.lua`
```diff
-    return AwaitCallback("qbx:services:addMoney", amount)
+    return AwaitCallback("qbx:services:addMoney", amount) or false
-    return AwaitCallback("qbx:services:removeMoney", amount)
+    return AwaitCallback("qbx:services:removeMoney", amount) or false
```
`~ resources/[lb]/lb-phone/client/custom/frameworks/vrp2.lua`
```diff
-if Config.Framework ~= "vrp" then
+if Config.Framework ~= "vrp2" then
-    loaded = true
+    FrameworkLoaded = true
```
`~ resources/[lb]/lb-phone/client/custom/functions/animations.lua`
```diff
+    if LocalPlayer.state.lbTabletOpen then
+        return
+    end
+
-    TaskPlayAnim(playerPed, dict, anim, animData.blendInSpeed or 8.0, animData.blendOutSpeed or -8.0, -1, flag | 8 | 32768 | 1048576, 0, false, false, false)
+    if not LocalPlayer.state.lbTabletOpen then
+        TaskPlayAnim(playerPed, dict, anim, animData.blendInSpeed or 8.0, animData.blendOutSpeed or -8.0, -1, flag | 8 | 32768 | 1048576, 0, false, false, false)
+    end
-    if IsInCall() or InExportCall or (not cameraOpen and IsWalkingCamEnabled()) or not currentAction then
+    if (IsInCall() and not InExportCall) or (not cameraOpen and IsWalkingCamEnabled()) or not currentAction then
```
`~ resources/[lb]/lb-phone/client/custom/functions/cellTowers.lua`
```diff
-        SendNUIAction("updateService", currentService)
```
`~ resources/[lb]/lb-phone/client/custom/functions/entities.lua`
```diff
-    if phoneObjects[source] then
-        debugprint("Phone entity already exists for source " .. source)
-        return
-    end
-
+    if phoneObjects[source] then
+        debugprint("Phone entity already exists for source " .. source)
+        SetModelAsNoLongerNeeded(phoneModel)
+        return
+    end
```
`~ resources/[lb]/lb-phone/client/misc/accountSwitcher.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/airshare.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/backup.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/battery.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/controllerCompatibility.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/customApp.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/errors.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/exports.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/flashlight.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/hearNearby.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/notifications.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/realtime.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/recordNearbyVoices.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/security.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/sound.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/spatialAudio.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/tray/livetray.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/tray/musictray.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/walkableCam.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/client/misc/webrtc.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/config/config.lua`
```diff
-Config.Logs.Enabled = true
+Config.Logs.Enabled = false
-Config.Logs.Avatar = true -- attempt to get the player's avatar for discord logging?
+Config.Logs.Avatar = false -- attempt to get the player's avatar for discord logging?
-Config.Item.Unique = false -- should each phone be unique? https://docs.lbscripts.com/phone/configuration/#unique-phones
+Config.Item.Unique = true -- should each phone be unique? https://docs.lbscripts.com/phone/configuration/#unique-phones
-Config.Companies.MessageOffline = true -- if true, players can message companies even if no one in the company is online
+Config.Companies.MessageOffline = false -- if true, players can message companies even if no one in the company is online
-Config.Companies.SeeEmployees = "none" -- tap a service to see who is on duty. options: "everyone", "employees" or "none"
-Config.Companies.DeleteConversations = true -- allow employees to delete conversations?
```
`~ resources/[lb]/lb-phone/config/locales/README.md`
```diff
-*8/25 locales up to date*
+*10/25 locales up to date*
-- ❌ **it.json**
-- ❌ **ja.json**
+- ✅ **it.json**
+- ✅ **ja.json**
```
`~ resources/[lb]/lb-phone/config/locales/de.json`
```diff
-            "AVAILABLE": "Im Dienst",
-            "ON_DUTY": "im Dienst",
-            "NOBODY_ON_DUTY": "Niemand im Dienst",
+            "AVAILABLE": "Verfügbar",
```
`~ resources/[lb]/lb-phone/config/locales/en.json`
```diff
+            "SENDING": "Sending...",
+            "RETRY": "Retry",
+            "UNKNOWN_ERROR": {
+                "TITLE": "Unknown Error",
+                "DESCRIPTION": "An unknown error occurred"
+            },
-            "AVAILABLE": "On Duty",
-            "ON_DUTY": "on duty",
-            "NOBODY_ON_DUTY": "Nobody is on duty",
+            "AVAILABLE": "Available",
```
`~ resources/[lb]/lb-phone/config/locales/hu.json`
```diff
-            "SEARCH": "Keresés a KLIPY-on",
+            "SEARCH": "Keresés a KLIPY-n",
```
`~ resources/[lb]/lb-phone/config/locales/it.json`
```diff
-    "D": "d",
-    "H": "h",
+    "D": "g",
+    "H": "o",
+    "SECONDS": "secondi",
+    "MINUTES": "minuti",
+    "HOURS": "ore",
-        "Camera": "Camera",
+        "Camera": "Fotocamera",
-        "AppStore": "AppStore",
```
`~ resources/[lb]/lb-phone/config/locales/ja.json`
```diff
+            "ADD_PHOTO": "写真を追加",
+            "REMOVE_PHOTO": "写真を削除",
+            "FAILED_SEND": {
+                "TITLE": "メッセージの送信に失敗しました",
+                "DESCRIPTION": "メッセージの送信に失敗しました",
+                "OK": "OK"
+            },
-            "FAILED_SEND": {
-                "TITLE": "メッセージの送信に失敗しました",
-                "DESCRIPTION": "メッセージの送信に失敗しました",
```
`~ resources/[lb]/lb-phone/fxmanifest.lua`
```diff
-version "2.9.0"
+version "2.9.2"
```
`~ resources/[lb]/lb-phone/lib/client/triggerCallbacks.lua`
```diff
-        local success, errorMessage = pcall(callback.cb, ...)
+        ---@type boolean, string?
+        local success, errorMessage
+
+        if select("#", ...) == 0 then
+            -- NUI callbacks require exactly one argument
+            success, errorMessage = pcall(callback.cb, nil)
+        else
+            success, errorMessage = pcall(callback.cb, ...)
+        end
```
`~ resources/[lb]/lb-phone/lib/server/registerCallbacks.lua`
```diff
-            TriggerClientEvent("lb-phone:cb:response", src, requestId, options and options.defaultReturn or nil)
+            TriggerClientEvent("lb-phone:cb:response", src, requestId, options and options.defaultReturn)
-            TriggerClientEvent("lb-phone:cb:response", src, requestId, options and options.defaultReturn or nil)
+            TriggerClientEvent("lb-phone:cb:response", src, requestId, options and options.defaultReturn)
-    if options and options.defaultReturn and defaultReturn == nil then
+    if options and defaultReturn == nil then
+    elseif options and options.defaultReturn == nil then
+        options = table.clone(options)
+        options.defaultReturn = defaultReturn
```
`~ resources/[lb]/lb-phone/phone.sql`
```diff
-    `title` VARCHAR(50) DEFAULT NULL,
+    `title` VARCHAR(100) DEFAULT NULL,
-    `bio` VARCHAR(100) DEFAULT NULL,
+    `bio` VARCHAR(160) DEFAULT NULL,
-    `content` VARCHAR(1000),
+    `content` VARCHAR(4000),
-    `email` VARCHAR(50) DEFAULT NULL,
+    `email` VARCHAR(100) DEFAULT NULL,
-    `content` VARCHAR(1000),
+    `content` VARCHAR(4000),
```
`~ resources/[lb]/lb-phone/server/apps/custom.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/appstore.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/camera.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/clock.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/mail.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/maps.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/messages.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/notes.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/phone.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/default/voicememo.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/framework/garage.lua`
```diff
+    if type(plate) ~= "string" or not DoesPlayerOwnVehicle(source, plate) then
+        return false
+    end
+
-end)
+end, nil, {
+    preventSpam = true
+})
```
`~ resources/[lb]/lb-phone/server/apps/framework/services.lua`
```diff
-local function GetEmployeeMatchKey(employee)
-    if employee.number then
-        return "n:" .. tostring(employee.number)
+RegisterLegacyCallback("services:getOnline", function(_, cb)
+    if (lastRefresh + refreshInterval) < os.time() and RefreshCompanies then
+        RefreshCompanies()
+        lastRefresh = os.time()
-    return "name:" .. (employee.firstname or "") .. " " .. (employee.lastname or "")
-end
-
```
`~ resources/[lb]/lb-phone/server/apps/framework/wallet.lua`
```diff
-    if #title > 50 then
-        title = title:sub(1, 47) .. "..."
+    title = LimitStringLength(title, 50)
+
+    if logo and not IsTextWithinLimit(logo, 500) then
+        logo = nil
-    amount = tonumber(data.amount)
+    local amount = math.floor(tonumber(data.amount) or 0)
-    if not amount or amount <= 0 then
+    if not IsValidAmount(amount) then
```
`~ resources/[lb]/lb-phone/server/apps/other/crypto.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/other/darkchat.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/other/marketplace.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/other/music.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/other/pages.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/social/instagram.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/social/tiktok.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/social/tinder.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/apps/social/twitter.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/esx/money.lua`
```diff
+---@param amount number
+    amount = math.floor(amount)
+
+    amount = math.floor(amount)
+
-    amount = math.floor(amount + 0.5)
-
+---@param amount number
+    amount = math.floor(amount)
+
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/esx/services.lua`
```diff
-        local count = jobCounts[jobData.job] and jobCounts[jobData.job].onDuty or 0
-        jobData.open = count > 0
-        jobData.onDutyCount = count
+        jobData.open = jobCounts[jobData.job] and jobCounts[jobData.job].onDuty > 0 or false
-            local job = ESX.GetPlayerFromId(source).job.name
+            local job = ESX.GetPlayerFromId(source).job
-        TriggerClientEvent("phone:services:updateOpen", -1, job.name, onDuty > 0, onDuty)
-        shouldRefresh = true
+        if onDuty == 0 or onDuty == 1 then
+            shouldRefresh = true
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/esx/vehicles.lua`
```diff
+---@param source number
+---@param plate string
+---@return boolean
+function DoesPlayerOwnVehicle(source, plate)
+    return MySQL.scalar.await("SELECT 1 FROM owned_vehicles WHERE owner = ? AND plate = ?", { GetIdentifier(source), plate }) ~= nil
+end
+
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/ox.lua`
```diff
-local function GetSourceFromCharacterId(charId)
-    local players = GetPlayers()
-
-    for i = 1, #players do
-        local player = tonumber(players[i])
-
-        if player and GetIdentifier(player) == charId then
-            return player
-        end
-    end
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/qb/commands.lua`
```diff
-    ToggleVerified(app, username, verified)
+    ToggleVerified(app, username, verified or false)
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/qb/mail.lua`
```diff
-RegisterNetEvent("qb-phone:server:sendNewMailToOffline", function(citizenid, data)
-    local phoneNumber = GetEquippedPhoneNumber(citizenid)
+---@param citizenid string
+local function SendQBMailToOffline(citizenid, data)
+    local src = GetSourceFromIdentifier(citizenid)
+    local phoneNumber = src and GetEquippedPhoneNumber(src)
+
+    if not phoneNumber and Config.Item.Unique then
+        phoneNumber = MySQL.scalar.await("SELECT phone_number FROM phone_last_phone WHERE id = ?", { citizenid })
+    elseif not phoneNumber then
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/qb/money.lua`
```diff
+---@param amount number
+    amount = math.floor(amount)
+
-    qPlayer.Functions.AddMoney("bank", math.floor(amount + 0.5), "lb-phone")
+    qPlayer.Functions.AddMoney("bank", amount, "lb-phone")
+
+    amount = math.floor(amount)
+
-    amount = math.floor(amount + 0.5)
-
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/qb/services.lua`
```diff
-            openJobs[job] = (openJobs[job] or 0) + 1
+            if not openJobs[job] then
+                openJobs[job] = true
+            end
-            local count = openJobs[jobData.job] or 0
-            jobData.open = count > 0
-            jobData.onDutyCount = count
+            jobData.open = openJobs[jobData.job] or false
-        local count = jobDutyCounts[jobData.job] or 0
-        jobData.open = count > 0
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/qb/vehicles.lua`
```diff
+---@param source number
+---@param plate string
+---@return boolean
+function DoesPlayerOwnVehicle(source, plate)
+    return MySQL.scalar.await("SELECT 1 FROM player_vehicles WHERE citizenid = ? AND plate = ?", { GetIdentifier(source), plate }) ~= nil
+end
+
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/qbox/mail.lua`
```diff
-RegisterNetEvent("qb-phone:server:sendNewMailToOffline", function(citizenid, data)
-    local phoneNumber = GetEquippedPhoneNumber(citizenid)
+---@param citizenid string
+local function SendQBMailToOffline(citizenid, data)
+    local src = GetSourceFromIdentifier(citizenid)
+    local phoneNumber = src and GetEquippedPhoneNumber(src)
+
+    if not phoneNumber and Config.Item.Unique then
+        phoneNumber = MySQL.scalar.await("SELECT phone_number FROM phone_last_phone WHERE id = ?", { citizenid })
+    elseif not phoneNumber then
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/qbox/money.lua`
```diff
+---@param amount number
+    amount = math.floor(amount)
+
-    qPlayer.Functions.AddMoney("bank", math.floor(amount + 0.5), "lb-phone")
+    qPlayer.Functions.AddMoney("bank", amount, "lb-phone")
+
+    amount = math.floor(amount)
+
-    amount = math.floor(amount + 0.5)
-
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/qbox/services.lua`
```diff
-            openJobs[job] = (openJobs[job] or 0) + 1
+            if not openJobs[job] then
+                openJobs[job] = true
+            end
-            local count = openJobs[jobData.job] or 0
-            jobData.open = count > 0
-            jobData.onDutyCount = count
+            jobData.open = openJobs[jobData.job] or false
-        local count = jobDutyCounts[jobData.job] or 0
-        jobData.open = count > 0
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/qbox/vehicles.lua`
```diff
+---@param source number
+---@param plate string
+---@return boolean
+function DoesPlayerOwnVehicle(source, plate)
+    return MySQL.scalar.await("SELECT 1 FROM player_vehicles WHERE citizenid = ? AND plate = ?", { GetIdentifier(source), plate }) ~= nil
+end
+
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/standalone/services.lua`
```diff
-        jobData.onDutyCount = 0
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/standalone/standalone.lua`
```diff
-            ---@diagnostic disable-next-line: return-type-mismatch
-            return players[i]
+            return tonumber(players[i])
-        return (exports.ox_inventory:Search(source, "count", Config.Item.Name) or 0) > 0
+        return (exports.ox_inventory:Search(source, "count", itemName) or 0) > 0
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/standalone/vehicles.lua`
```diff
+---@param _source number
+---@param _plate string
+---@return boolean
+function DoesPlayerOwnVehicle(_source, _plate)
+    return false
+end
+
```
`~ resources/[lb]/lb-phone/server/custom/frameworks/vrp2.lua`
```diff
+    function lbphone.proxy:getSourceFromIdentifier(identifier)
+        for source, user in pairs(vRP.users_by_source) do
+            if user.cid and "vrp_" .. user.cid == identifier then
+                return source
+            end
+        end
+    end
+
+---@param identifier string
+---@return number?
```
`~ resources/[lb]/lb-phone/server/custom/functions/entities.lua`
```diff
+---@param variation? number
+RegisterNetEvent("phone:setVariation", function(variation)
+    local src = source
+
+    if not Config.Item.Names?[variation] then
+        return
+    end
+
+    Player(src).state.lbPhoneVariation = variation
+end)
```
`~ resources/[lb]/lb-phone/server/custom/functions/functions.lua`
```diff
-    if #username < 3 or #username > 20 then
+    if not IsTextWithinLimit(username, 20, 3) then
+local MAX_PROXIMITY_DISTANCE <const> = 20.0
+
+---@param source number
+---@param target number
+---@return boolean
+function ArePlayersNearby(source, target)
+    if type(target) ~= "number" then
+        return false
```
`~ resources/[lb]/lb-phone/server/custom/uniquePhones/ox_inventory.lua`
```diff
-    local phones = exports.ox_inventory:Search(source, "slots", Config.Item.Name)
-
-    if not phones then
-        return false
-    end
+    local phones = GetPhonesInInventory(source)
```
`~ resources/[lb]/lb-phone/server/misc/accountSwitcher.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/airshare.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/autoDeleteNotifications.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/backup.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/battery.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/bcrypt.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/databaseChecker/databaseChecker.lua`
```diff
-local major, minor, patch = databaseVersion:match("(%d+)%.(%d+)%.(%d+)")
+local majorText, minorText = databaseVersion:match("(%d+)%.(%d+)%.%d+")
+local major, minor = tonumber(majorText), tonumber(minorText)
-major = major and tonumber(major)
-minor = minor and tonumber(minor)
-patch = patch and tonumber(patch)
-
-if not major or not minor or not patch then
+if not major or not minor then
-for tableName, columns in pairs(defaultTables) do
```
`~ resources/[lb]/lb-phone/server/misc/databaseChecker/defaultTables.lua`
```diff
-			columnType = "varchar(500)",
+			columnType = "varchar(4000)",
-			length = 500,
+			length = 4000,
-			columnType = "varchar(1000)",
+			columnType = "varchar(4000)",
-			length = 1000,
+			length = 4000,
-			columnType = "varchar(1000)",
+			columnType = "varchar(4000)",
```
`~ resources/[lb]/lb-phone/server/misc/errors.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/exports.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/notifications.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/realtime.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/security.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/sound.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/speakerphone.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/misc/webrtc.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/server.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/server/versionCheck.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/shared/checks.lua`
```diff
-AddEventHandler("onResourceStop", function()
-    local resource = GetInvokingResource()
-
+AddEventHandler("onResourceStop", function(resource)
```
`~ resources/[lb]/lb-phone/shared/escrowed/defaultConfig.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/shared/functions.lua`
```diff
+---@param value any
+---@return boolean
+function IsValidAmount(value)
+    return type(value) == "number" and value > 0 and value < math.huge
+end
+
+---@param text unknown
+---@param maxLength integer
+---@param minLength? integer
+---@return boolean
```
`~ resources/[lb]/lb-phone/shared/media.lua`
```diff
+---@class PhotoRow
+---@field id number
+---@field link string
+---@field is_video boolean | number
+---@field size number
+---@field metadata? string
+---@field is_favourite boolean | number
+---@field timestamp number
+
+---@class PhotoCursor
```
`~ resources/[lb]/lb-phone/ui/dist/assets/img/cryptogradient.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[lb]/lb-phone/ui/dist/index.html`
```diff
-      <script type="module" crossorigin src="/ui/dist/assets/index-BfKSJiRD.js"></script>
+      <script type="module" crossorigin src="/ui/dist/assets/index-q_3e6kBS.js"></script>
-      <link rel="modulepreload" crossorigin href="/ui/dist/assets/AppProvider-DidzJ1zj.js">
-      <link rel="stylesheet" crossorigin href="/ui/dist/assets/AppProvider-CO75zul6.css">
-      <link rel="stylesheet" crossorigin href="/ui/dist/assets/index-9_3D4AwP.css">
+      <link rel="modulepreload" crossorigin href="/ui/dist/assets/AppProvider-Bcn_GI4r.js">
+      <link rel="stylesheet" crossorigin href="/ui/dist/assets/AppProvider-CpRv32qy.css">
+      <link rel="stylesheet" crossorigin href="/ui/dist/assets/index-B115Cu3T.css">
```
`~ resources/[manuell_start]/ox_inventory/web/images/phone.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_autopilot_taxi/client/taxi.lua`
```diff
-    local style = DF.stopForPeds | DF.steerAroundStationaryCars | DF.steerAroundPeds
+    -- StopForCars ist IMMER gesetzt: ohne das fährt die KI nur Ausweich-Manöver und rammt, wenn die nicht klappen
+    local style = DF.stopForCars | DF.stopForPeds | DF.steerAroundStationaryCars | DF.steerAroundPeds
-    style = style | (Config.Drive.overtake and DF.swerveAroundCars or DF.stopForCars)
+    if Config.Drive.overtake then style = style | DF.swerveAroundCars end
+    Taxi.cruise = nil -- der Abstandsregler setzt sein Tempo gleich neu
-    if #(pos - Taxi.lastMove.pos) > 3.0 then
+    -- Warten an der Ampel oder hinter einem Auto ist kein Festhängen (holdUntil setzt der Abstandsregler)
+    if #(pos - Taxi.lastMove.pos) > 3.0 or (Taxi.holdUntil and now < Taxi.holdUntil) then
+-- ==============================
```
`~ resources/[selfcode]/rmc_autopilot_taxi/config.lua`
```diff
-    speedToPickup  = 55.6,   -- m/s (~200 km/h)
-    speedRide      = 55.6,   -- m/s (~200 km/h)
+    speedToPickup  = 55.6,   -- m/s (~200 km/h) Höchsttempo auf Freeway/Highway
+    speedRide      = 55.6,   -- m/s (~200 km/h) Höchsttempo auf Freeway/Highway
+    speedCity      = 30.0,   -- m/s (~110 km/h) Höchsttempo auf allen anderen Straßen (Stadt, Landstraße)
-    aggressiveness = 0.8,    -- 0.0 - 1.0, höher = beschleunigt härter, trödelt weniger
-    overtake       = true,   -- true = fährt um langsame Autos herum statt dahinter zu warten
+    aggressiveness = 0.4,    -- 0.0 - 1.0, höher = beschleunigt härter, fährt dichter auf (über 0.5 wird es rempelig)
+    overtake       = true,   -- true = überholt langsame Autos (Spurwechsel/Ausweichen), hält aber trotzdem für Autos
-    ignoreTrafficLights = true, -- true = fährt über rote Ampeln (bremst trotzdem für Autos/Fußgänger)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"afk":{"channelId":"1512475286229356617","url":"https://discord.com/api/webhooks/1512475306554953789/***","webhookId":"1512475306554953789"},"clothing_strip":{"channelId":"1551161585614061618","url":"https://discord.com/api/webhooks/155116159246742335
+{"updatedAt":"2026-12-10T13:50:09Z","categoryId":"1551161549018759170","webhooks":{"afk":{"url":"https://discord.com/api/webhooks/1512475306554953789/***","channelId":"1512475286229356617","webhookId":"1512475306554953789"},"minijobs":{"url":"https://discord.com/api/webhooks/1570426351809335326/***
```
`− resources/[lb]/lb-phone/migrate_fixed_numbers.sql`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/server/custom/frameworks/esx/nameNumbers.lua`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/AppProvider-CO75zul6.css`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/AppProvider-DidzJ1zj.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Camera-BNqctqx5.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Clock-Bh_xi_TR.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Crypto-CALxdl_s.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Garage-PktzeUcg.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Home-Be_oJwSF.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Instagram-DuxKYAhK.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Maps-BSJeb_rv.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Maps-DEROcpeG.css`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Maps-geik6FTA.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Marketplace-DMP4jr-5.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Messages-B2OmiHqh.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Messages-CuBpoGEw.css`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Music-DTOq_mgC.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Phone-BX1IJsxM.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Services-B-ZwBTBx.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Services-XV47HNSg.css`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Settings-BTLDlR0K.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Switch-CDoikyUH.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Tiktok-BFg-wlb7.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Tiktok-Dzp1OZUv.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Tinder-CETeSOa2.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Twitter-BFBJFJbJ.css`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/Twitter-BWrYhLFh.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/VoiceMemo-DSP_ePC0.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/YellowPages-ZaM89hq8.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/index-9_3D4AwP.css`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/assets/index-BfKSJiRD.js`
```diff
- Gelöscht
```
`− resources/[lb]/lb-phone/ui/dist/gsearch.html`
```diff
- Gelöscht
```

## 2026-12-10 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-10T05:22:44Z","webhooks":{"me":{"url":"https://discord.com/api/webhooks/1513950212480307490/***","webhookId":"1513950212480307490","channelId":"1513950191936344245"},"minijobs":{"url":"https://discord.com/api/webhooks/1570426351809335326/***"
+{"categoryId":"1551161549018759170","webhooks":{"afk":{"channelId":"1512475286229356617","url":"https://discord.com/api/webhooks/1512475306554953789/***","webhookId":"1512475306554953789"},"clothing_strip":{"channelId":"1551161585614061618","url":"https://discord.com/api/webhooks/155116159246742335
```

## 2026-12-10 06:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-09T23:53:45Z","categoryId":"1551161549018759170","webhooks":{"me":{"webhookId":"1513950212480307490","channelId":"1513950191936344245","url":"https://discord.com/api/webhooks/1513950212480307490/***"},"troll":{"webhookId":"1552971107500433498","channelId":"1552971103910236172"
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-10T05:22:44Z","webhooks":{"me":{"url":"https://discord.com/api/webhooks/1513950212480307490/***","webhookId":"1513950212480307490","channelId":"1513950191936344245"},"minijobs":{"url":"https://discord.com/api/webhooks/1570426351809335326/***"
```

## 2026-12-10 01:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"me":{"webhookId":"1513950212480307490","channelId":"1513950191936344245","url":"https://discord.com/api/webhooks/1513950212480307490/***"},"versicherung":{"webhookId":"1535733186921898004","channelId":"1535733166138990602","url":"https://discord.com/api/webhooks/1535733186921898004/**
+{"updatedAt":"2026-12-09T23:53:45Z","categoryId":"1551161549018759170","webhooks":{"me":{"webhookId":"1513950212480307490","channelId":"1513950191936344245","url":"https://discord.com/api/webhooks/1513950212480307490/***"},"troll":{"webhookId":"1552971107500433498","channelId":"1552971103910236172"
```

## 2026-12-10 00:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"join":{"webhookId":"1552971091771924552","url":"https://discord.com/api/webhooks/1552971091771924552/***","channelId":"1448120760391565352"},"afk":{"webhookId":"1512475306554953789","url":"https://discord.com/api/webhooks/1512475306554953789/***","channelId":"1512475286229356617"},"fr
+{"webhooks":{"me":{"webhookId":"1513950212480307490","channelId":"1513950191936344245","url":"https://discord.com/api/webhooks/1513950212480307490/***"},"versicherung":{"webhookId":"1535733186921898004","channelId":"1535733166138990602","url":"https://discord.com/api/webhooks/1535733186921898004/**
```

## 2026-12-09 23:23 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-            "backupDate": "22_41_04_12_2026",
-            "backupFile": "banlist_22_41_04_12_2026.json",
-            "backupTimestamp": 1796420516,
-            "id": 11
-        },
-        {
-            "backupDate": "22_44_04_12_2026",
-            "backupFile": "banlist_22_44_04_12_2026.json",
-            "backupTimestamp": 1796420641,
-            "id": 11
```
`~ resources/[manuell_start]/es_extended/server/modules/onesync.lua`
```diff
+    local modelName = tostring(vehicleModel) -- für die Fehlermeldung (nach joaat nur noch der Hash)
+    local invoker = GetInvokingResource() or GetCurrentResourceName()
+        local anyPlayer = true
+            else
+                anyPlayer = false
-            return reject("No players found nearby to check vehicle type! Alternatively, you can specify the vehicle type manually.")
+            if not anyPlayer then
+                return reject(("Fahrzeugtyp kann nicht geprüft werden: kein Spieler online (Modell: %s, Resource: %s)"):format(modelName, invoker))
+            end
+            -- Client meldet: Modell existiert nicht (falscher Name oder Addon-Fahrzeug nicht gestreamt)
```

## 2026-12-09 21:23 Uhr
**+0** neu · **~2** geändert · **-2** gelöscht
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
-Config.Flatbed = {
-    Enabled = true,
-    Jobs = { mechanic = true },
-    LoadDurationMs = 0,         -- 0 = direkt in den Alpha-Modus
-    UnloadDurationMs = 2800,
-    MaxLoadDist = 12.0,
-    TargetDistance = 3.5,
-    -- Fahrzeugklassen die NICHT geladen werden (Helis, Boote, Flugzeuge, Züge)
-    BlockedClasses = { [13] = false, [14] = true, [15] = true, [16] = true, [21] = true },
-    Default = { bone = 'bodyshell', offset = { x = 0.0, y = -2.2, z = 0.55 }, rot = { x = 0.0, y = 0.0, z = 0.0 }, loadFromY = -7.8 },
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-09T17:01:16Z","webhooks":{"support":{"url":"https://discord.com/api/webhooks/1552971101741654046/***","channelId":"1552971099317211136","webhookId":"1552971101741654046"},"default":{"url":"https://discord.com/api/webhooks/1551161552537653269/
+{"webhooks":{"join":{"webhookId":"1552971091771924552","url":"https://discord.com/api/webhooks/1552971091771924552/***","channelId":"1448120760391565352"},"afk":{"webhookId":"1512475306554953789","url":"https://discord.com/api/webhooks/1512475306554953789/***","channelId":"1512475286229356617"},"fr
```
`− resources/[selfcode]/rmc_core/client/flatbed.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_core/server/flatbed.lua`
```diff
- Gelöscht
```

## 2026-12-09 20:23 Uhr
**+0** neu · **~4** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_housing/client/garage.lua`
```diff
+-- Charakterwechsel (Logout ohne Disconnect): lokal aufräumen, den Merker aber behalten,
+-- damit derselbe Charakter beim nächsten Einloggen erkannt wird
+function Garage.logout()
+    if not Garage.current then return end
+    clearCars()
+    if exitPoint then exitPoint:remove(); exitPoint = nil end
+    setText(nil)
+    Garage.current = nil
+    Garage.busy = false
+    RestoreMinimap()
```
`~ resources/[selfcode]/rmc_housing/client/main.lua`
```diff
+---------------------------------------------------------------------
+-- Login: erst den Spawn abwarten, dann erkennen, ob der Spieler im Haus war
+---------------------------------------------------------------------
+-- Der Spawn kommt NACH esx:playerLoaded (rmc_charsystem: spawnAt, ESX ohne Multichar: ESX.SpawnPlayer).
+-- Vorher steht der Ped noch in der Charakterauswahl, Position und Routing-Bucket stimmen dann nicht.
+local spawnedAt = -1
+AddEventHandler('rmc_charsystem:client:spawned', function() spawnedAt = GetGameTimer() end)
+AddEventHandler('esx:onPlayerSpawn', function() spawnedAt = GetGameTimer() end)
+
+local function waitForSpawn(loadedAt)
```
`~ resources/[selfcode]/rmc_housing/server/garage.lua`
```diff
-    if x then LastInside[x.identifier] = nil end
+    if x then Housing.setLastInside(x.identifier, nil) end
+-- Charakterwechsel (Logout ohne Disconnect): Garage-Zustand aufräumen, der Merker bleibt für den nächsten Login
+AddEventHandler('esx:playerLogout', function(src)
+    src = tonumber(src)
+    if src then GarageInside[src] = nil end
+end)
+
-    if x then LastInside[x.identifier] = pid end
+    if x then Housing.setLastInside(x.identifier, pid, true) end
```
`~ resources/[selfcode]/rmc_housing/server/main.lua`
```diff
+-- "Zuletzt drinnen" je Charakter: im Speicher und zusätzlich als Server-KVP, damit es auch einen
+-- Server-Neustart übersteht und ohne Merker auf dem Client funktioniert (anderer PC, Cache gelöscht).
+local LAST_KVP = 'rmch_last:'
+
+function Housing.setLastInside(identifier, pid, garage)
+    if not identifier then return end
+    if pid then
+        LastInside[identifier] = { pid = pid, garage = garage == true }
+        SetResourceKvp(LAST_KVP .. identifier, json.encode(LastInside[identifier]))
+    else
```

## 2026-12-09 18:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"poster":{"url":"https://discord.com/api/webhooks/1560007815156998144/***","channelId":"1560007812342489120","webhookId":"1560007815156998144"},"doors":{"url":"https://discord.com/api/webhooks/1559665847771988080/***","channelId":"1559665845330907296"
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-09T17:01:16Z","webhooks":{"support":{"url":"https://discord.com/api/webhooks/1552971101741654046/***","channelId":"1552971099317211136","webhookId":"1552971101741654046"},"default":{"url":"https://discord.com/api/webhooks/1551161552537653269/
```

## 2026-12-09 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"poster":{"url":"https://discord.com/api/webhooks/1560007815156998144/***","channelId":"1560007812342489120","webhookId":"1560007815156998144"},"lager":{"url":"https://discord.com/api/webhooks/1551161582942158879/***","channelId":"1551161580324921455","webhookId":"1551161582942158879"}
+{"categoryId":"1551161549018759170","webhooks":{"poster":{"url":"https://discord.com/api/webhooks/1560007815156998144/***","channelId":"1560007812342489120","webhookId":"1560007815156998144"},"doors":{"url":"https://discord.com/api/webhooks/1559665847771988080/***","channelId":"1559665845330907296"
```

## 2026-12-09 06:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"esx_useractions":{"channelId":"1557386339866120252","url":"https://discord.com/api/webhooks/1557386342755991582/***","webhookId":"1557386342755991582"},"pepperspray":{"channelId":"1578547769025503283","url":"https://discord.com/api/webhooks/1578547771214921769/***","webhookId":"157854
+{"webhooks":{"poster":{"url":"https://discord.com/api/webhooks/1560007815156998144/***","channelId":"1560007812342489120","webhookId":"1560007815156998144"},"lager":{"url":"https://discord.com/api/webhooks/1551161582942158879/***","channelId":"1551161580324921455","webhookId":"1551161582942158879"}
```

## 2026-12-09 03:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[okok]/okokBanking/transactions.json`
```diff
-    "char4:95e98569cca18ee079f5fe27ab54152ede42f277": [
+    "char2:5d9a7aa1b89a5c67108c44299d6b73c6e39c062c": [
-            "reason": "Savings account interest payment (Period 45)",
-            "date": "2026/11/26 - 10:01:09",
-            "type": "interest_savings",
-            "sender_identifier": "bank",
-            "sender_name": "Savings Interest",
-            "receiver_identifier": "char4:95e98569cca18ee079f5fe27ab54152ede42f277",
-            "receiver_name": "Savings Account",
-            "value": 3016
```

## 2026-12-09 02:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"minijobs":{"channelId":"1570426349213188196","url":"https://discord.com/api/webhooks/1570426351809335326/***","webhookId":"1570426351809335326"},"adminjail":{"channelId":"1551161575690211428","url":"https://discord.com/api/webhooks/155116157800979663
+{"webhooks":{"esx_useractions":{"channelId":"1557386339866120252","url":"https://discord.com/api/webhooks/1557386342755991582/***","webhookId":"1557386342755991582"},"pepperspray":{"channelId":"1578547769025503283","url":"https://discord.com/api/webhooks/1578547771214921769/***","webhookId":"157854
```

## 2026-12-08 23:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-        {
-            "backupDate": "22_38_03_12_2026",
-            "backupTimestamp": 1796333881,
-            "backupFile": "banlist_22_38_03_12_2026.json",
-            "id": 11
-        },
-        {
-            "backupDate": "22_40_03_12_2026",
-            "backupTimestamp": 1796334006,
-            "backupFile": "banlist_22_40_03_12_2026.json",
```

## 2026-12-08 22:23 Uhr
**+1** neu · **~1** geändert · **-0** gelöscht
`+ resources/[selfcode]/api_new/server/money.lua`
```diff
+ Neue Datei
```
`~ resources/[selfcode]/api_new/fxmanifest.lua`
```diff
+    'server/money.lua',
```

## 2026-12-08 19:23 Uhr
**+0** neu · **~7** geändert · **-0** gelöscht
`~ resources/[okok]/okokBanking/transactions.json`
```diff
+    "char4:95e98569cca18ee079f5fe27ab54152ede42f277": [
+        {
+            "reason": "Savings account interest payment (Period 45)",
+            "date": "2026/11/26 - 10:01:09",
+            "type": "interest_savings",
+            "sender_identifier": "bank",
+            "sender_name": "Savings Interest",
+            "receiver_identifier": "char4:95e98569cca18ee079f5fe27ab54152ede42f277",
+            "receiver_name": "Savings Account",
+            "value": 3016
```
`~ resources/[selfcode]/rmc_jailsystem/README.md`
```diff
-   ESX-Gruppen `admin` und `superadmin` dürfen die Befehle ohnehin (siehe `server_config.lua`).
+   ESX-Gruppen `owner` und `admin` dürfen die Befehle ohnehin (siehe `server_config.lua` → `AdminGroups`).
+| Kamerafahrt des Intros (from / to / lookAt) | `config.lua` → `Locations.<ort>.intro` |
-- **Gefängnisarbeit:** Häftlinge in Bolingbroke sehen gelbe Marker. Jede erledigte Aufgabe verkürzt die
-  Haft; höchstens 50 % der Strafe lassen sich abarbeiten.
+- **Gefängnisarbeit:** Häftlinge in Bolingbroke sehen gelbe Marker und können dort arbeiten. Standardmäßig
+  (`Work.ReducesTime = false`) verkürzt Arbeit die Haftzeit **nicht**. Mit `ReducesTime = true` zieht jede
+  Aufgabe `ReductionSeconds` ab; höchstens `MaxReductionPercent` % der Strafe lassen sich abarbeiten.
+- **Intro:** Beim Einsperren nach Bolingbroke fährt ein Gefangenenbus mit Sheriff-Eskorte zum Tor
+  (Verfolgerkamera → Nahaufnahme durchs Fenster → Kamera am Tor), mit Kinobalken und Einblendung von
```
`~ resources/[selfcode]/rmc_jailsystem/client/main.lua`
```diff
-local function teleport(coords)
+-- keepFaded = true: Bildschirm bleibt schwarz (das Intro blendet selbst ein)
+local function teleport(coords, keepFaded)
-    DoScreenFadeIn(600)
+    if not keepFaded then
+        DoScreenFadeIn(600)
+    end
+-- ============================================
+-- Intro beim Einsperren
+-- ============================================
```
`~ resources/[selfcode]/rmc_jailsystem/config.lua`
```diff
+    -- ============================================
+    -- Intro beim Einsperren (Kamerafahrt + Einblendung)
+    -- ============================================
+    -- Läuft nur beim frischen Einsperren, nicht nach Relog/Neustart (außer ShowOnRestore).
+    -- Der Spieler steht während des Intros schon in der Zelle, die Haftzeit läuft also normal.
+    Intro = {
+        Enabled = true,
+        -- 'transport' = Fahrt im Gefangenentransporter (wenn beim Ort "transport" eingetragen ist),
+        -- 'flyover'   = nur Kameraflug über den Haftort ("intro" beim Ort)
+        Mode = 'transport',
```
`~ resources/[selfcode]/rmc_jailsystem/server/main.lua`
```diff
+        officer = inmate.officer,
+-- /testjail [ort]: Admin sperrt sich selbst kurz ein (Intro, Zelle, Arbeit, Entlassung testen)
+if SCfg.Commands.testjail then
+    RegisterCommand(SCfg.Commands.testjail, function(src, args)
+        if src == 0 then return print('[rmc_jailsystem] /testjail geht nur im Spiel.') end
+        CreateThread(function()
+            local xPlayer = ESX.GetPlayerFromId(src)
+            local groups = SCfg.TestJailGroups or { owner = true }
+            if not xPlayer or groups[xPlayer.getGroup()] ~= true then
+                return notify(src, T.NoPermission, 'error')
```
`~ resources/[selfcode]/rmc_jailsystem/server/work.lua`
```diff
-    if creditLeft(inmate) <= 0 then
+    -- Deckel nur prüfen, wenn Arbeit überhaupt Haftzeit abzieht
+    if Work.ReducesTime and creditLeft(inmate) <= 0 then
-    local credit = creditLeft(inmate)
+
+    -- Arbeit verkürzt die Haft nicht: Aufgabe zählt als erledigt, Restzeit bleibt unverändert
+    if not Work.ReducesTime then
+        return true, 'WorkDoneNoCredit'
+    end
+
```
`~ resources/[selfcode]/rmc_jailsystem/server_config.lua`
```diff
-    Commands = { jail = 'jail', unjail = 'unjail' },
+    Commands = { jail = 'jail', unjail = 'unjail', testjail = 'testjail', testintro = 'testintro' },
+    TestJailMinutes = 2,                 -- /testjail [ort]: sperrt sich selbst zum Testen ein
+    TestJailGroups = { owner = true },   -- ESX-Gruppen, die /testjail und /testintro nutzen dürfen
-    AdminGroups = { admin = true, superadmin = true },   -- ESX-Gruppen mit Zugriff
+    AdminGroups = { owner = true, admin = true },   -- ESX-Gruppen mit Zugriff auf /jail und /unjail (wie Config.AdminGroups in es_extended)
```

## 2026-12-08 18:23 Uhr
**+10** neu · **~1** geändert · **-0** gelöscht
`+ resources/[selfcode]/rmc_jailsystem/README.md`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_jailsystem/client/main.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_jailsystem/client/work.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_jailsystem/config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_jailsystem/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_jailsystem/server/main.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_jailsystem/server/security.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_jailsystem/server/work.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_jailsystem/server_config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_jailsystem/shared/utils.lua`
```diff
+ Neue Datei
```
`~ resources/[p_scripte]/p_policejob/shared/config.jail.lua`
```diff
-Config.Jail.EnableJail = true -- enable jail system
+Config.Jail.EnableJail = false -- enable jail system
-    enabled = true, -- enable hospital system?
+    enabled = false, -- enable hospital system?
```

## 2026-12-08 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-07T18:59:19Z","webhooks":{"esx_useractions":{"channelId":"1557386339866120252","webhookId":"1557386342755991582","url":"https://discord.com/api/webhooks/1557386342755991582/***"},"esx_jobs":{"channelId":"1557386361172918374","webhookId":"1557386364578955274","url":"https://dis
+{"categoryId":"1551161549018759170","webhooks":{"minijobs":{"channelId":"1570426349213188196","url":"https://discord.com/api/webhooks/1570426351809335326/***","webhookId":"1570426351809335326"},"adminjail":{"channelId":"1551161575690211428","url":"https://discord.com/api/webhooks/155116157800979663
```

## 2026-12-08 01:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[okok]/okokBanking/transactions.json`
```diff
+        {
+            "date": "2026/12/08 - 00:39:30",
+            "type": "withdraw",
+            "value": 500,
+            "reason": "Fahrzeugrückgabegebühr",
+            "receiver_name": "cd_garage",
+            "sender_name": "Sophia Milano",
+            "sender_identifier": "char4:5d9a7aa1b89a5c67108c44299d6b73c6e39c062c",
+            "receiver_identifier": "cd_garage"
+        },
```

## 2026-12-08 00:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[okok]/okokBanking/transactions.json`
```diff
-    "char4:dcdd8750773c33c2ce3ff658853fe0c909367dba": [
+    "char4:ed00a18aa373b82fda2a51a5f23d0c0567f13db9": [
-            "receiver_identifier": "cd_garage",
-            "value": 500,
-            "sender_name": "Dr. Vincent Fischer",
-            "type": "withdraw",
-            "sender_identifier": "char4:dcdd8750773c33c2ce3ff658853fe0c909367dba",
-            "date": "2026/10/18 - 18:10:21",
-            "reason": "Fahrzeugrückgabegebühr",
-            "receiver_name": "cd_garage"
```

## 2026-12-07 23:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-            "id": 11,
-            "backupDate": "22_34_02_12_2026",
-            "backupTimestamp": 1796247240,
-            "backupFile": "banlist_22_34_02_12_2026.json"
-        },
-        {
-            "id": 11,
-            "backupDate": "22_36_02_12_2026",
-            "backupTimestamp": 1796247365,
-            "backupFile": "banlist_22_36_02_12_2026.json"
```

## 2026-12-07 21:23 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[t1ger]/t1ger_mechanic/client/main.lua`
```diff
-    CreateRepairStations()
+    -- CreateRepairStations() -- Repairstation deaktiviert
-    RefreshRepairStations()
+    -- RefreshRepairStations() -- Repairstation deaktiviert
```
`~ resources/[t1ger]/t1ger_mechanic/shared/config.lua`
```diff
-		[1] = {coords = vector3(433.62, -1018.28, 28.84), jobs = {"police", "police2"}, blip = true, free = true},
-		[2] = {coords = vector3(344.39, -553.79, 28.74), jobs = {"ambulance", "ems"}, blip = true, free = true},
-		[3] = {coords = vector3(548.18, -206.17, 54.15), jobs = nil, blip = true},
+		-- [1] = {coords = vector3(433.62, -1018.28, 28.84), jobs = {"police", "police2"}, blip = true, free = true},
+		-- [2] = {coords = vector3(344.39, -553.79, 28.74), jobs = {"ambulance", "ems"}, blip = true, free = true},
+		-- [3] = {coords = vector3(548.18, -206.17, 54.15), jobs = nil, blip = true},
```

## 2026-12-07 20:23 Uhr
**+0** neu · **~18** geändert · **-4** gelöscht
`~ resources/[selfcode]/rmc_charsystem/bridge/client/appearance.lua`
```diff
+--  Open file: the look of the characters, through esx_skin + skinchanger.
+--  This resource has no creator of its own. New characters get the esx_skin menu
+--  right after the identity form, esx_skin saves the look (users.skin).
-local BACKENDS = { 'fivem-appearance', 'esx_skin' }
-
-local function round(v) return math.floor((tonumber(v) or 0) + 0.5) end
-
-function Appearance.Backend()
-    local want = Config.Appearance or 'auto'
-    if want ~= 'auto' then return started(want) and want or nil end
```
`~ resources/[selfcode]/rmc_charsystem/bridge/client/custom.lua`
```diff
+-- Weather / time scripts are paused while the selection, the esx_skin menu and the intro run,
+-- Your HUD: hide it while the selection / esx_skin menu / intro is open.
```
`~ resources/[selfcode]/rmc_charsystem/bridge/server/esx.lua`
```diff
-    if skin.model then return skin, skin.model end                    -- fivem-appearance
-    if skin.sex ~= nil then                                           -- esx_skin / skinchanger
+    if skin.sex ~= nil then -- esx_skin / skinchanger
-    if GetResourceState('esx_skin') == 'started' and GetResourceState('fivem-appearance') == 'started' then
-        print('^3[rmc_charsystem] esx_skin runs next to fivem-appearance. Use one clothing script only (or set Config.Appearance).^0')
+    if GetResourceState('esx_skin') ~= 'started' then
+        print('^1[rmc_charsystem] esx_skin is not running. New characters cannot pick a look without esx_skin + skinchanger.^0')
-function B.SaveSkin(src, model, skin)
-    local xPlayer = ESX.GetPlayerFromId(src)
-    if not xPlayer then return end
```
`~ resources/[selfcode]/rmc_charsystem/client/intro.lua`
```diff
+-- Part 2 (after the esx_skin menu, third person): the character walks to the taxi into the city. Everything
+-- Part 2: into freedom (third person, after the esx_skin menu, the screen is black)
+-- Plays after the esx_skin menu while the screen is black and leaves it black again.
+-- before the esx_skin menu (screen is black): the people and cameras of the arrival go,
+-- so nobody stands in the picture and the camera of esx_skin is the only one
+function Intro.clear()
+    if not active then return end
+    clearScene()
+end
+
```
`~ resources/[selfcode]/rmc_charsystem/client/main.lua`
```diff
+-- Framework specific parts live in bridge/client/*.lua, the look (esx_skin / skinchanger) in bridge/client/appearance.lua.
+-- always closes (the selection and the identity form use the same page)
-            HideHudAndRadarThisFrame()
+            -- not while the esx_skin menu is open: it shows its camera keys as a help text
+            if not CharCreator.skinMenu then HideHudAndRadarThisFrame() end
+    local skin = lib.callback.await('rmc_charsystem:server:getPreview', false, slot)
+    -- the preview only dressed the ped: skinchanger has to know the look too, and must not keep
+    -- anything of the character played before
+    local character = characterByslot(slot)
+    local loaded, hasLook = pcall(Appearance.Load, skin, character and character.gender)
```
`~ resources/[selfcode]/rmc_charsystem/client/register.lua`
```diff
+-- the form is closed by CharCreator.closeUi()
```
`~ resources/[selfcode]/rmc_charsystem/config.lua`
```diff
+--  Multicharacter selection, identity registration and an optional airport
+--  arrival intro. The look is picked in esx_skin (skinchanger). For ESX Legacy.
-    -- cr_done = 'Done, into the city',
+--  Look of new characters: esx_skin + skinchanger
+--  After the identity form the esx_skin menu opens at the selection spot (with the intro: in front
+--  of the airport terminal). esx_skin saves the look, there is no creator in this resource.
-Config.Appearance = 'auto'
+Config.Skin = {
+    lockGender = true,           -- hide "sex" in the menu, the gender comes from the identity form
+    clockHour = 13,              -- in-game hour while the menu is open (good light on the face), nil = unchanged
```
`~ resources/[selfcode]/rmc_charsystem/config_server.lua`
```diff
+--  This file is never sent to the players (identifiers stay private).
-
-ServerConfig.Logs = {
-    webhook = '',                -- https://discord.com/api/webhooks/... (empty = no logs)
-    username = 'Character System',
-    avatar = '',                 -- image URL for the webhook avatar (optional)
-    events = {
-        created = true,          -- a new character was created
-        deleted = true,          -- a character was deleted
-        loaded = false,          -- a player picked a character (can be a lot of messages)
```
`~ resources/[selfcode]/rmc_charsystem/fxmanifest.lua`
```diff
-description 'Multicharacter, identity and appearance creator with an airport arrival intro (ESX Legacy)'
-version '1.1.0'
+description 'Multicharacter and identity with an airport arrival intro, look through esx_skin (ESX Legacy)'
+version '1.2.0'
-    'client/creator.lua',
+    'esx_skin',
+    'skinchanger',
```
`~ resources/[selfcode]/rmc_charsystem/html/index.html`
```diff
-    <link rel="stylesheet" href="css/creator.css?v=152">
-        <!-- step 2: appearance creator, blurred background -->
-        <section class="creator hidden" id="creator">
-            <!-- free area: drag rotates the character, mouse wheel zooms -->
-            <div class="cr-stage" id="crStage"></div>
-
-            <ol class="steps steps-top cr-steps">
-                <li class="done"><b>✓</b><span data-i18n="step_identity"></span></li>
-                <li class="active"><b>2</b><span data-i18n="step_look"></span></li>
-                <li><b>3</b><span data-i18n="step_city"></span></li>
```
`~ resources/[selfcode]/rmc_charsystem/html/js/app.js`
```diff
-// The appearance creator lives in creator.js, the arrival intro overlay in intro.js.
+// The arrival intro overlay lives in intro.js, the delete cinematic in execution.js.
```
`~ resources/[selfcode]/rmc_charsystem/locales/de.lua`
```diff
-    -- Editor
-    cr_done = 'Fertig, ab in die Stadt',
-    cr_face = 'Gesicht',
-    cr_body = 'Oberkörper',
-    cr_full = 'Ganzkörper',
-    cr_hint = 'Ziehen zum Drehen · Mausrad zum Zoomen',
-    cr_rot_left = 'Nach links drehen',
-    cr_rot_right = 'Nach rechts drehen',
-    sec_heritage = 'Herkunft',
-    sec_face = 'Gesicht',
```
`~ resources/[selfcode]/rmc_charsystem/locales/en.lua`
```diff
-    -- creator
-    cr_done = 'Done, into the city',
-    cr_face = 'Face',
-    cr_body = 'Upper body',
-    cr_full = 'Full body',
-    cr_hint = 'Drag to rotate · Mouse wheel to zoom',
-    cr_rot_left = 'Rotate left',
-    cr_rot_right = 'Rotate right',
-    sec_heritage = 'Heritage',
-    sec_face = 'Face',
```
`~ resources/[selfcode]/rmc_charsystem/server/logs.lua`
```diff
+-- Logs through rmc_core (Discord webhook + log API). The webhook URL stays in rmc_core
+-- (key 'charsystem', the channel is created by its Discord auto setup), nothing to configure here.
-local COLORS = { created = 0x2ECC71, deleted = 0xE74C3C, loaded = 0x3498DB }
-local TITLES = { created = 'Character created', deleted = 'Character deleted', loaded = 'Character loaded' }
+local WEBHOOK_KEY = 'charsystem'
-local function identifier(src, kind)
-    local id = GetPlayerIdentifierByType(src, kind)
-    return id and id:gsub('^' .. kind .. ':', '') or nil
+local EVENTS = {
+    created = { title = 'Charakter erstellt', level = 'Success', text = '%s hat den Charakter **%s** erstellt.' },
```
`~ resources/[selfcode]/rmc_charsystem/server/main.lua`
```diff
+-- the client spawned (after the esx_skin menu / at the last position): back to the shared world
-local lastSkinSave = {}
-RegisterNetEvent('rmc_charsystem:server:saveSkin', function(model, skin)
-    local src = source --[[@as integer]]
-    if type(skin) ~= 'table' or not ServerBridge.SaveSkin or not ServerBridge.IsLoggedIn(src) then return end
-    local now = GetGameTimer()
-    if lastSkinSave[src] and now - lastSkinSave[src] < 2000 then return end
-    lastSkinSave[src] = now
-
-    local encoded = json.encode(skin)
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
+            { key = 'charsystem',     name = 'charaktere',      topic = 'Charaktere: erstellt, gelöscht, geladen', label = 'Charaktere' },
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"txadmin":{"url":"https://discord.com/api/webhooks/1552989826213617715/***","channelId":"1552989823604756600","webhookId":"1552989826213617715"},"support":{"url":"https://discord.com/api/webhooks/1552971101741654046/***","channelId":"1552971099317211136","webhookId":"155297110174165404
+{"updatedAt":"2026-12-07T18:59:19Z","webhooks":{"esx_useractions":{"channelId":"1557386339866120252","webhookId":"1557386342755991582","url":"https://discord.com/api/webhooks/1557386342755991582/***"},"esx_jobs":{"channelId":"1557386361172918374","webhookId":"1557386364578955274","url":"https://dis
```
`~ resources/[selfcode]/rmc_core/server/webhook_links.lua`
```diff
+
+    -- rmc_charsystem (leer = Auto-Setup legt #charaktere + Webhook an)
+    charsystem     = '',
```
`− resources/[selfcode]/rmc_charsystem/client/creator.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_charsystem/html/css/creator.css`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_charsystem/html/js/creator.js`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_charsystem/install/README.md`
```diff
- Gelöscht
```
