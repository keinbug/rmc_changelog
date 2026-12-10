# 📋 FiveM Changelog

Automatisch generiert aus `/home/FiveM` — stündlich aktualisiert.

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

## 2026-12-07 18:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"freecam_photo":{"url":"https://discord.com/api/webhooks/1551520460649406564/***","channelId":"1551519788675768410","webhookId":"1551520460649406564"},"adminjail":{"url":"https://discord.com/api/webhooks/1551161578009796630/***","channelId":"1551161575690211428","webhookId":"1551161578
+{"webhooks":{"txadmin":{"url":"https://discord.com/api/webhooks/1552989826213617715/***","channelId":"1552989823604756600","webhookId":"1552989826213617715"},"support":{"url":"https://discord.com/api/webhooks/1552971101741654046/***","channelId":"1552971099317211136","webhookId":"155297110174165404
```

## 2026-12-07 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"poster":{"channelId":"1560007812342489120","url":"https://discord.com/api/webhooks/1560007815156998144/***","webhookId":"1560007815156998144"},"esx_jobs":{"channelId":"1557386361172918374","url":"https://discord.com/api/webhooks/1557386364578955274/***","webhookId":"155738636457895527
+{"webhooks":{"freecam_photo":{"url":"https://discord.com/api/webhooks/1551520460649406564/***","channelId":"1551519788675768410","webhookId":"1551520460649406564"},"adminjail":{"url":"https://discord.com/api/webhooks/1551161578009796630/***","channelId":"1551161575690211428","webhookId":"1551161578
```

## 2026-12-07 01:22 Uhr
**+0** neu · **~1** geändert · **-26** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-06T23:01:05Z","webhooks":{"troll":{"url":"https://discord.com/api/webhooks/1552971107500433498/***","channelId":"1552971103910236172","webhookId":"1552971107500433498"},"esx":{"url":"https://discord.com/api/webhooks/1557386326951592027/***","channelId":"1420103430562910370","w
+{"webhooks":{"poster":{"channelId":"1560007812342489120","url":"https://discord.com/api/webhooks/1560007815156998144/***","webhookId":"1560007815156998144"},"esx_jobs":{"channelId":"1557386361172918374","url":"https://discord.com/api/webhooks/1557386364578955274/***","webhookId":"155738636457895527
```
`− resources/[selfcode]/tms-gym/README.md`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/client/boxing.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/client/creator.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/client/exercise.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/client/lift.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/client/main.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/client/membership.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/client/stats.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/config/config.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/config/creator.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/config/locale_de.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/config/locations.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/config/machines.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/config/membership.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/config/stats.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/html/app.js`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/html/index.html`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/html/style.css`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/install/tms_gym.sql`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/server/creator.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/server/exports.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/server/main.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/server/membership.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/server/stats.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/tms-gym/shared/utils.lua`
```diff
- Gelöscht
```

## 2026-12-07 00:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"faction":{"webhookId":"1551161573194731652","channelId":"1551161570439208960","url":"https://discord.com/api/webhooks/1551161573194731652/***"},"chopshop":{"webhookId":"1552971074814218312","channelId":"1552971071882399744","url":"https://discord.com/api/webhooks/1552971074814218312/*
+{"updatedAt":"2026-12-06T23:01:05Z","webhooks":{"troll":{"url":"https://discord.com/api/webhooks/1552971107500433498/***","channelId":"1552971103910236172","webhookId":"1552971107500433498"},"esx":{"url":"https://discord.com/api/webhooks/1557386326951592027/***","channelId":"1420103430562910370","w
```

## 2026-12-06 23:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-        {
-            "id": 11,
-            "backupDate": "22_31_01_12_2026",
-            "backupFile": "banlist_22_31_01_12_2026.json",
-            "backupTimestamp": 1796160679
-        },
-        {
-            "id": 11,
-            "backupDate": "22_33_01_12_2026",
-            "backupFile": "banlist_22_33_01_12_2026.json",
```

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
