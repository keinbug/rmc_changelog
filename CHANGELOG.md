# 📋 FiveM Changelog

Automatisch generiert aus `/home/FiveM` — stündlich aktualisiert.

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

## 2026-12-02 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"esx_paycheck":{"url":"https://discord.com/api/webhooks/1557386357381533816/***","webhookId":"1557386357381533816","channelId":"1557386352226598913"},"frak":{"url":"https://discord.com/api/webhooks/1552971096847028264/***","webhookId":"1552971096847028264","channelId":"1552971094267527
+{"categoryId":"1551161549018759170","webhooks":{"minijobs":{"url":"https://discord.com/api/webhooks/1570426351809335326/***","webhookId":"1570426351809335326","channelId":"1570426349213188196"},"sperrzone":{"url":"https://discord.com/api/webhooks/1552971115209564220/***","webhookId":"15529711152095
```

## 2026-12-01 23:23 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-    "lastBackup": 1796074237,
+    "lastBackup": 1796160804,
-            "backupFile": "banlist_22_16_26_11_2026.json",
-            "id": 11,
-            "backupTimestamp": 1795727801,
-            "backupDate": "22_16_26_11_2026"
-        },
-        {
-            "backupFile": "banlist_22_18_26_11_2026.json",
-            "id": 11,
```
`~ resources/[okok]/okokBanking/transactions.json`
```diff
-    "char1:dcdd8750773c33c2ce3ff658853fe0c909367dba": [
+    "char2:726b2e82f8613191a738a5158a2b2cd5c7dbeea1": [
-            "receiver_name": "cd_garage",
-            "sender_identifier": "char1:dcdd8750773c33c2ce3ff658853fe0c909367dba",
-            "sender_name": "Jayden Anderson",
-            "receiver_identifier": "cd_garage",
-            "type": "withdraw",
-            "date": "2026/09/25 - 21:55:44",
-            "reason": "Fahrzeugrückgabegebühr",
-            "value": 500
```

## 2026-12-01 22:18 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_advent/config.lua`
```diff
-    [4]  = { label = '2x Reparaturset',          icon = 'star',  rewards = { { type = 'item', name = 'repairkit', amount = 2 } } },
-    [5]  = { label = 'Schutzweste',              icon = 'bell',  rewards = { { type = 'item', name = 'bulletproof', amount = 1 } } },
+    [4]  = { label = '1x Zelt',          icon = 'star',  rewards = { { type = 'item', name = 'tent_1', amount = 1 } } },
+    [5]  = { label = 'Schutzweste',              icon = 'bell',  rewards = { { type = 'item', name = 'bulletproof', amount = 10 } } },
-    [7]  = { label = '5x Kekse + Kindersekt',    icon = 'snow',  rewards = {
-                { type = 'item', name = 'kekse', amount = 5 },
-                { type = 'item', name = 'kindersekt', amount = 1 },
+    [7]  = { label = '5x Einhorn Cupcake + Kindersekt',    icon = 'snow',  rewards = {
+                { type = 'item', name = 'einhorncupcake', amount = 2 },
+                { type = 'item', name = 'eiscaffee', amount = 2 },
```

## 2026-12-01 18:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-01T09:01:27Z","webhooks":{"join":{"url":"https://discord.com/api/webhooks/1552971091771924552/***","channelId":"1448120760391565352","webhookId":"1552971091771924552"},"default":{"url":"https://discord.com/api/webhooks/1551161552537653269/***","channelId":"1551161550096699392"
+{"webhooks":{"esx_paycheck":{"url":"https://discord.com/api/webhooks/1557386357381533816/***","webhookId":"1557386357381533816","channelId":"1557386352226598913"},"frak":{"url":"https://discord.com/api/webhooks/1552971096847028264/***","webhookId":"1552971096847028264","channelId":"1552971094267527
```

## 2026-12-01 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-11-30T23:03:00Z","webhooks":{"freecam_photo":{"channelId":"1551519788675768410","webhookId":"1551520460649406564","url":"https://discord.com/api/webhooks/1551520460649406564/***"},"ausbluten":{"channelId":"1552971076718297200","webhookId":"1552971079239077968","url":"https://disc
+{"updatedAt":"2026-12-01T09:01:27Z","webhooks":{"join":{"url":"https://discord.com/api/webhooks/1552971091771924552/***","channelId":"1448120760391565352","webhookId":"1552971091771924552"},"default":{"url":"https://discord.com/api/webhooks/1551161552537653269/***","channelId":"1551161550096699392"
```

## 2026-12-01 00:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"freecam_photo":{"url":"https://discord.com/api/webhooks/1551520460649406564/***","channelId":"1551519788675768410","webhookId":"1551520460649406564"},"versicherung":{"url":"https://discord.com/api/webhooks/1535733186921898004/***","channelId":"1535733166138990602","webhookId":"1535733
+{"updatedAt":"2026-11-30T23:03:00Z","webhooks":{"freecam_photo":{"channelId":"1551519788675768410","webhookId":"1551520460649406564","url":"https://discord.com/api/webhooks/1551520460649406564/***"},"ausbluten":{"channelId":"1552971076718297200","webhookId":"1552971079239077968","url":"https://disc
```

## 2026-11-30 23:22 Uhr
**+0** neu · **~3** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-    "lastBackup": 1795987701,
+    "lastBackup": 1796074237,
-            "backupDate": "22_12_25_11_2026",
-            "backupFile": "banlist_22_12_25_11_2026.json",
-            "id": 11,
-            "backupTimestamp": 1795641174
-        },
-        {
-            "backupDate": "22_14_25_11_2026",
-            "backupFile": "banlist_22_14_25_11_2026.json",
```
`~ resources/[manuell_start]/ox_inventory/data/shops.lua`
```diff
-	Ammunation = {
-		name = 'Waffenladen',
-		allowCard = true, -- Kartenzahlung (Bank) erlaubt; false/entfernen = nur Bar
-		blip = {
-			id = 110, colour = 69, scale = 0.8
-		}, inventory = {
-			{ name = 'ammo-9', price = 15, },
-			{ name = 'WEAPON_APPISTOL', price = 40, },
-			{ name = 'WEAPON_KNIFE', price = 2000 },
-            { name = 'bulletproof', price = 2000 },
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"einreise":{"url":"https://discord.com/api/webhooks/1552971088328392714/***","channelId":"1552971085937381431","webhookId":"1552971088328392714"},"versicherung":{"url":"https://discord.com/api/webhooks/1535733186921898004/***","channelId":"1535733166138990602","webhookId":"153573318692
+{"webhooks":{"freecam_photo":{"url":"https://discord.com/api/webhooks/1551520460649406564/***","channelId":"1551519788675768410","webhookId":"1551520460649406564"},"versicherung":{"url":"https://discord.com/api/webhooks/1535733186921898004/***","channelId":"1535733166138990602","webhookId":"1535733
```

## 2026-11-30 22:23 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[okok]/okokBanking/transactions.json`
```diff
+        {
+            "receiver_name": "Fabi Huber",
+            "sender_identifier": "bank",
+            "sender_name": "Geldbörse",
+            "date": "2026/11/30 - 22:03:26",
+            "type": "deposit",
+            "value": 300000,
+            "reason": "Einzahlung auf Bankkonto",
+            "receiver_identifier": "char1:726b2e82f8613191a738a5158a2b2cd5c7dbeea1"
+        },
```

## 2026-11-30 19:23 Uhr
**+0** neu · **~1** geändert · **-2** gelöscht
`~ resources/[okok]/okokBanking/transactions.json`
```diff
-    "char4:95e98569cca18ee079f5fe27ab54152ede42f277": [
+    "char1:dcdd8750773c33c2ce3ff658853fe0c909367dba": [
-            "reason": "Savings account interest payment (Period 45)",
-            "sender_identifier": "bank",
-            "type": "interest_savings",
-            "receiver_name": "Savings Account",
-            "value": 3016,
-            "date": "2026/11/26 - 10:01:09",
-            "receiver_identifier": "char4:95e98569cca18ee079f5fe27ab54152ede42f277",
-            "sender_name": "Savings Interest"
```
`− resources/[selfcode]/ox_inventory_discord_logs/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/ox_inventory_discord_logs/server.lua`
```diff
- Gelöscht
```

## 2026-11-30 17:22 Uhr
**+12** neu · **~2** geändert · **-0** gelöscht
`+ resources/[manuell_start]/ox_inventory/_backup/index.css.bak-20261130-163925`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_advent/client.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_advent/client_tree.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_advent/config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_advent/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_advent/html/index.html`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_advent/html/music.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_advent/html/script.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_advent/html/sounds/LIESMICH.txt`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_advent/html/style.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_advent/server.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_advent/server_tree.lua`
```diff
+ Neue Datei
```
`~ resources/[manuell_start]/ox_inventory/web/build/assets/index.css`
```diff
-@import "https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Rajdhani:wght@600;700&display=swap";body{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale;user-select:none;height:100vh;margin:0;font-family:Inter,Segoe UI,Roboto,sans-serif;background:0 0!import
+@import "https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Rajdhani:wght@600;700&display=swap";body{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale;user-select:none;height:100vh;margin:0;font-family:Inter,Segoe UI,Roboto,sans-serif;background:0 0!import
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-11-30T09:00:51Z","webhooks":{"doors":{"url":"https://discord.com/api/webhooks/1559665847771988080/***","webhookId":"1559665847771988080","channelId":"1559665845330907296"},"versicherung":{"url":"https://discord.com/api/webhooks/15357331869218980
+{"webhooks":{"einreise":{"url":"https://discord.com/api/webhooks/1552971088328392714/***","channelId":"1552971085937381431","webhookId":"1552971088328392714"},"versicherung":{"url":"https://discord.com/api/webhooks/1535733186921898004/***","channelId":"1535733166138990602","webhookId":"153573318692
```

## 2026-11-30 10:22 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"staff":{"webhookId":"1552971123233394708","url":"https://discord.com/api/webhooks/1552971123233394708/***","channelId":"1552971120460828763"},"faction":{"webhookId":"1551161573194731652","url":"https://discord.com/api/webhooks/1551161573194731652/***","channelId":"1551161570439208960"
+{"categoryId":"1551161549018759170","updatedAt":"2026-11-30T09:00:51Z","webhooks":{"doors":{"url":"https://discord.com/api/webhooks/1559665847771988080/***","webhookId":"1559665847771988080","channelId":"1559665845330907296"},"versicherung":{"url":"https://discord.com/api/webhooks/15357331869218980
```

## 2026-11-30 00:19 Uhr
**+241** neu · **~5** geändert · **-0** gelöscht
`+ resources/[selfcode]/rmc_core/client/waffe.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/waffe.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/waffe.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/waffe.lua`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/.fxap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/_manifest.ymf`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_01_cypress/bkr_id1_09.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_01_cypress/bkr_id1_09_interior_v_gun_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_01_cypress/id1_09.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_01_cypress/id1_09_interior_v_gun_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_01_cypress/tstudio_qx_ammunation_01_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_01_cypress/tstudio_qx_ammunation_lod01.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/hei_id2_13.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/hei_id2_13_interior_v_gun2_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/id2_13.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/id2_13_0.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/id2_13_ground_3.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/id2_13_interior_v_gun2_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/tstudio_qx_ammunation_02_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_02_lamesa/tstudio_qx_ammunation_lod02.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/dt1_22.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/dt1_22_bldg2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/dt1_22_grnd.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/dt1_22_grnd_d2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/dt1_22_grnd_detail.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/dt1_22_interior_v_gun_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/hei_dt1_22.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/hei_dt1_22_0.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/hei_dt1_22_interior_v_gun_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/hei_dt1_22_strm_0.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/hi@hei_dt1_22_0.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/tstudio_qx_ammunation_03_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/tstudio_qx_ammunation_ext_legion.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_03_legion/tstudio_qx_ammunation_lod03.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_04_hawick/hei_hw1_07.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_04_hawick/hei_hw1_07_interior_v_gun2_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_04_hawick/tstudio_qx_ammunation_04_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_04_hawick/tstudio_qx_ammunation_lod04.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_05_morningwood/hei_bh1_01.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_05_morningwood/hei_bh1_01_interior_v_gun2_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_05_morningwood/tstudio_qx_ammunation_05_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_05_morningwood/tstudio_qx_ammunation_lod05.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_06_littleseoul/hei_kt1_11.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_06_littleseoul/hei_kt1_11_interior_v_gun2_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_06_littleseoul/tstudio_qx_ammunation_06_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_06_littleseoul/tstudio_qx_ammunation_lod06.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_07_chumash/ch1_11_shp02_blg03.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_07_chumash/hei_ch1_11.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_07_chumash/hei_ch1_11_interior_v_gun2_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_07_chumash/tstudio_qx_ammunation_07_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_07_chumash/tstudio_qx_ammunation_lod07.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_08_easthighway/ch3_03_0.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_08_easthighway/ch3_03_forecrta.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_08_easthighway/hei_ch3_03.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_08_easthighway/hei_ch3_03_interior_v_gun2_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_08_easthighway/tstudio_qx_ammunation_08_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_08_easthighway/tstudio_qx_ammunation_lod08.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/cs4_07_0.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/cs4_07_glue_02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/cs4_07_gun1.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/cs4_07_gun1o001.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/hi@cs4_07_0.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/lr_cs4_07.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/lr_cs4_07_interior_v_gun2_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/lr_cs4_07_strm_0.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/lr_cs4_roads_critical_1.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/tstudio_qx_ammunation_09_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/tstudio_qx_ammunation_ext_sandy.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_09_sandyshores/tstudio_qx_ammunation_lod09.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/cs1_06_0.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/hei_cs1_06.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/hei_cs1_06_interior_v_gun2_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/hi@cs1_06_0.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/tstudio_qx_ammunation_10_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/tstudio_qx_ammunation_ext_paleto.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_10_paletobay/tstudio_qx_ammunation_lod10.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_11_route68/ch1_04b_0.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_11_route68/ch1_04b_land_e.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_11_route68/hei_ch1_04b.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_11_route68/hei_ch1_04b_interior_v_gun2_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_11_route68/tstudio_qx_ammunation_11_milo_.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/tstudio_location_11_route68/tstudio_qx_ammunation_lod11.ymap`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ybn/tstudio_qx_ammunation_col.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ybn/tstudio_qx_ammunation_col2.ybn`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ycd/tstudio_qx_ammunation_r1_waterfall@uv_anim.ycd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_entryframe.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_ext_paleto.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_ext_sandy.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_frames.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_frames2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_l3_fakeplane.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_l3_fakeplane_lod.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_lod1.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_ammusign01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_ammusign02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_bench01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_bench02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_bosschair.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_bullet.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_cashreg.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_coffeshelf.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_door01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_edoor_l.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_edoor_r.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_exitsign.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_faucet.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_flyer01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_flyerstand.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_ledscreen01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_ledscreen02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_ledscreen03.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker03.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker04.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker04_door01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker04_door02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker04_door03.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_locker04_door04.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_lockerdetail01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_officedoor.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_officedoor2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_pistol_50.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_pistol_50_2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_pistolstand.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_rangetarget.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_redbutton.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_safe.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_safedoor.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_sectab01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_sectab02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_serviceshelf01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_serviceshelf02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_sniperrifle_luxe.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_toilet.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_toiletdoor.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_vent_01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_vent_02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_weaponcustomizer.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_weapondoor01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_weapondoor02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_weapondoor03.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_prop_workbench.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_carpet01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_ceiling01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_ceilingdetails.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_construction.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_counter.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_counter_weaponlock.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_counterdetails.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_decals.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_fakedoor.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_fakedoors.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_hallwaycage.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lightpannel.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lightpannel2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lightproxy.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lightswitches.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff02.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff03.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff04.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff05.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff06.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff07.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_lockerstuff08.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_metalbeams.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_mirror01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_officecage.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_officecageglass.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_officedetails01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_officeflag.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_overlays.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_overlays_mlo2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_s2_lightdetails.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_s2_lightpannel.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_spiralstairs.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_walldetails01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_waterfall.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_weapons_counter.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_weapons_counter2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r1_weapons_locker2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r2_bin.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r2_decals.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r2_details01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r2_lightproxy.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r2_mirror01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r2_sink.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_ceilingsdetails.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_clothing.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_clothing_rail.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_decals.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_lightdetails.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_lightpannel.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_lightproxy.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_overlays.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_shelfstuff.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_stairs.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r3_workbench_details.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_ceilingsdetails.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_crackstar.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_decals.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_deta01.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_glasswall.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_glasswall_counter.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_lightproxy.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_metalcounter.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r4_stairs.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r5_ceilingdetails.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r5_decals.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r5_glasswall.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r5_lightproxy.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r5_loosetargets.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r5_overlays.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_bigsign.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_bulletdrop.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_ceilingdetails.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_decals.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_lightdetails.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_lightpannel.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_lightproxy.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_lockerstuff.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_loosetargets.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_overlays.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_sandbags.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_srbooth.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_srbooth_l.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_srbooth_r.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_r6_srdetails.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_shell.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ydr/tstudio_qx_ammunation_shell2.ydr`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytd/tstudio_qx_ammunation_assets_tex.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytd/tstudio_qx_ammunation_int_tex.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytd/tstudio_qx_ammunation_lockerstuff_tex.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytd/tstudio_qx_ammunation_lodtex.ytd`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytyp/tstudio_qx_ammunation_assets.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytyp/tstudio_qx_ammunation_lods.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytyp/tstudio_qx_ammunation_mlo.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytyp/tstudio_qx_ammunation_mlo2.ytyp`
```diff
+ Neue Datei
```
`+ resources/[stream]/[mlo]/[tstudio]/tstudio_ammunation/stream/ytyp/tstudio_qx_ammunation_uvanim.ytyp`
```diff
+ Neue Datei
```
`~ resources/[manuell_start]/ox_inventory/data/shops.lua`
```diff
+			{ name = 'WEAPON_APPISTOL', price = 40, },
-			{ name = 'weapon_pistol', price = 25000, metadata = { registered = false }, license = 'weapon' }
+ 			{ name = 'weapon_appistol', price = 25000, metadata = { registered = true }, license = 'weapon' },
+			{ name = 'weapon_pistol', price = 25000, metadata = { registered = true }, license = 'weapon' }
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
+
+-- ====== WAFFE: AUFSÄTZE & SKINS (/waffe) =====
+-- Waffe in die Hand nehmen -> /waffe -> passende Aufsätze/Skins aus dem Inventar
+-- per Drag & Drop auf die Waffe ziehen. Zum Abbauen ein Teil aus dem Slot zurück
+-- ins Inventar ziehen (oder Rechtsklick). Läuft komplett über ox_inventory
+-- (Item wird verbraucht bzw. zurückgegeben, Metadaten bleiben an der Waffe).
+Config.Waffe = {
+    Enabled = true,
+    Command = 'waffe',
+
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-11-29T21:29:14Z","webhooks":{"versicherung":{"webhookId":"1535733186921898004","url":"https://discord.com/api/webhooks/1535733186921898004/***","channelId":"1535733166138990602"},"default":{"webhookId":"1551161552537653269","url":"https://discor
+{"webhooks":{"staff":{"webhookId":"1552971123233394708","url":"https://discord.com/api/webhooks/1552971123233394708/***","channelId":"1552971120460828763"},"faction":{"webhookId":"1551161573194731652","url":"https://discord.com/api/webhooks/1551161573194731652/***","channelId":"1551161570439208960"
```
`~ resources/[selfcode]/rmc_core/fxmanifest.lua`
```diff
+    'html/photo/waffe.js',
+    'html/photo/waffe.css',
```
`~ resources/[selfcode]/rmc_core/html/photo/index.html`
```diff
+    <link rel="stylesheet" href="waffe.css" />
+    <script src="waffe.js"></script>
```

## 2026-11-29 23:23 Uhr
**+3** neu · **~7** geändert · **-0** gelöscht
`+ resources/[devcore]/devcore_smoke/_backup/dc_hookahs-20261129-222743.sql`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/_backup/hookah.lua.vor-reset-20261129-224822`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/_backup/shops.lua.bak-20261129-231648`
```diff
+ Neue Datei
```
`~ resources/[devcore]/devcore_smoke/configs/config.lua`
```diff
+
+-- ── ox_lib TextUI (Mode = 'oxlib') ───────────────────────────
+-- Mehrere Menüs (z.B. MAIN + STATUS) können gleichzeitig aktiv sein,
+-- ox_lib kann aber nur ein TextUI anzeigen → alle aktiven Menüs werden zusammengefasst.
+local OxMenus, OxMenuOrder, OxLastText = {}, {}, nil
+
+local function OxBuildLines(keydata)
+    local lines = {}
+    if type(keydata) ~= 'table' then
+        if keydata then lines[#lines + 1] = tostring(keydata) end
```
`~ resources/[devcore]/devcore_smoke/configs/hookah.lua`
```diff
-        Scale    = 1.8,    -- vorher 0.2 (viel mehr Qualm)
-        Duration = 7000,   -- ms how long the exhale smoke lasts (vorher 2500)
+        Scale    = 0.2,
+        Duration = 2500,   -- ms how long the exhale smoke lasts
-        Scale = 1.5,   -- vorher 0.35 (viel mehr Qualm)
+        Scale = 0.35,
-        grab_hose   = 'Grab Hose',
-        manage      = 'Manage Hookah',
+        grab_hose   = 'Schlauch nehmen',
+        manage      = 'Shisha verwalten',
```
`~ resources/[devcore]/devcore_smoke/configs/items.lua`
```diff
-        label = 'Cigarette Redwood',
+        label = 'Redwood Zigarette',
-        label = 'Marlboro Cigarette',
+        label = 'Marlboro Zigarette',
-        label = 'Cuban Cigar',
+        label = 'Kubanische Zigarre',
-        label = 'Redwood Cigar',
+        label = 'Redwood Zigarre',
-              --['example_weed'] = { label = 'Example Weed'},
+              --['example_weed'] = { label = 'Beispiel-Weed'},
```
`~ resources/[devcore]/devcore_smoke/configs/ui_config.lua`
```diff
-    Mode = 'ui',
+    -- 'oxlib'          → ox_lib TextUI (lib.showTextUI)
+    Mode = 'oxlib',
+
+    -- Optionen für ox_lib TextUI (nur bei Mode = 'oxlib')
+    -- position: 'left-center' | 'right-center' | 'top-center' | 'bottom-center'
+    OxLib = {
+        position  = 'left-center',
+        icon      = 'smoking',      -- FontAwesome Icon, nil = kein Icon
+        -- style  = { borderRadius = 4, backgroundColor = '#0d1117', color = '#f0f6fc' },
```
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-    "lastBackup": 1795901072,
+    "lastBackup": 1795987701,
-        {
-            "backupDate": "22_10_24_11_2026",
-            "backupFile": "banlist_22_10_24_11_2026.json",
-            "backupTimestamp": 1795554633,
-            "id": 11
-        },
-        {
-            "backupDate": "22_12_24_11_2026",
```
`~ resources/[manuell_start]/ox_inventory/data/shops.lua`
```diff
+			-- Shisha (devcore_smoke)
+			{ name = 'classic_hookah', price = 450 },
+			{ name = 'hookah_wooden_coals', price = 10 },
+			{ name = 'hookah_coconut_coals', price = 15 },
+			{ name = 'hookah_bamboo_coals', price = 20 },
+			-- Shisha-Tabak (devcore_smoke)
+			{ name = 'hookah_blueberry_tobacco', price = 25 },
+			{ name = 'hookah_raspberry_tobacco', price = 25 },
+			{ name = 'hookah_blackberry_tobacco', price = 25 },
+			{ name = 'hookah_cherry_tobacco', price = 25 },
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-11-29T20:44:54Z","webhooks":{"einreise":{"webhookId":"1552971088328392714","channelId":"1552971085937381431","url":"https://discord.com/api/webhooks/1552971088328392714/***"},"versicherung":{"webhookId":"1535733186921898004","channelId":"1535733
+{"categoryId":"1551161549018759170","updatedAt":"2026-11-29T21:29:14Z","webhooks":{"versicherung":{"webhookId":"1535733186921898004","url":"https://discord.com/api/webhooks/1535733186921898004/***","channelId":"1535733166138990602"},"default":{"webhookId":"1551161552537653269","url":"https://discor
```

## 2026-11-29 22:23 Uhr
**+126** neu · **~176** geändert · **-3** gelöscht
`+ resources/[devcore]/devcore_hookah_props/.fxap`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_hookah_props/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_hookah_props/stream/prop_devcore_hookah.ytd`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_hookah_props/stream/prop_devcore_hookah.ytyp`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_hookah_props/stream/prop_devcore_hookah_a_close.ydr`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_hookah_props/stream/prop_devcore_hookah_a_open_clean.ydr`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_hookah_props/stream/prop_devcore_hookah_a_open_ignited.ydr`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_hookah_props/stream/prop_devcore_hookah_handle.ydr`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/_backup/hookah.lua.bak-20261129-221838`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/_backup/hookah.lua.bak-20261129-222024`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/client/hookah.lua`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/client/hookah_utils.lua`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/configs/hookah.lua`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/configs/ui_config.lua`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/server/hookah_server.lua`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/sql/dc_hookahs.sql`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/stream/lightcoal@anim.ycd`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/banana_kush_joint.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/banana_kush_weed.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/blue_dream_joint.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/blue_dream_weed.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/blueberry_liquid.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/bong.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/cherry_liquid.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/cig_marlboro.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/cig_redwood.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/cigar_cuban.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/cigar_redwood.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/classic_hookah.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/classic_lighter.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/gold_lighter.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/hookah_bamboo_coals.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/hookah_blackberry_tobacco.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/hookah_blueberry_tobacco.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/hookah_cherry_tobacco.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/hookah_coconut_coals.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/hookah_raspberry_tobacco.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/hookah_wooden_coals.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/lighter.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/marlboro_pack.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/ocb_paper.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/og_kush_joint.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/og_kush_weed.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/puff_vape.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/purple_haze_joint.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/purple_haze_weed.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/raw_paper.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/redwood_blueberry_chew.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/redwood_cherry_chew.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/redwood_cigar_pack.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/redwood_mint_chew.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/redwood_pack.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/icons/vape.png`
```diff
+ Neue Datei
```
`+ resources/[devcore]/devcore_smoke/ui/index.html`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/_backup/bridge_esx_client.lua.bak-20261129-215209`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/_backup/de.json.bak-20261129-215039`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/_backup/en.json.bak-20261129-215039`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/_backup/locales_de.json.bak-20261129-215411`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/_backup/locales_en.json.bak-20261129-215411`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/_backup/modules_ownedshops_client.lua.bak-20261129-215411`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/_backup/modules_ownedshops_server.lua.bak-20261129-215411`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/_backup/modules_shops_server.lua.bak-20261129-215411`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/data/items.lua.bak-20261129-214250`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/data/liveitems.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/data/liveitems.json.bak`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/data/ownedshops.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/ar.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/cs.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/da.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/de.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/el.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/en.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/es.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/et.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/fi.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/fr.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/hr.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/hu.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/id.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/it.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/ja.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/ko.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/lt.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/nl.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/no.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/pl.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/pt-br.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/pt.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/ro.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/ru.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/sl.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/sr.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/sv.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/tr.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/zh-cn.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/locales/locales/zh-tw.json`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/modules/discordlogs/server.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/modules/liveitems/client.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/modules/liveitems/server.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/modules/liveitems/shared.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/modules/ownedshops/client.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/modules/ownedshops/server.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/modules/throw/client.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/modules/throw/server.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/server_config/discordlogs.lua`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/build.bak-20261129-1716/LICENSE`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/build.bak-20261129-1716/assets/index.css`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/build.bak-20261129-1716/assets/index.js`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/build.bak-20261129-1716/index.html`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/WEAPON_BREAD.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/WEAPON_BRIEFCASE.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/WEAPON_BRIEFCASE_02.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/WEAPON_DAGGER.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/WEAPON_GARBAGEBAG.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/WEAPON_GAS.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/WEAPON_GRENADELAUNCHER_SMOKE.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/WEAPON_HANDCUFFS.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/ammo-firework.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/cigar_redwood.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/redwood_blueberry_chew.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/redwood_cherry_chew.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/redwood_cigar_pack.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/redwood_mint_chew.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/redwood_strawberry_chew.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/redwood_vanilla_chew.png`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/ox_inventory/web/images/test.png`
```diff
+ Neue Datei
```
`~ resources/[devcore]/devcore_smoke/.fxap`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[devcore]/devcore_smoke/bridge/esx/client.lua`
```diff
-if GetResourceState('es_extended') ~= 'started' then return end
-Framework = 'ESX'
-ESX = Config.Export()
-STATE = {
-    ACT = nil,
-    CONTENT = nil,
-    CURRENT_PROP = nil,
-    HIGH = nil,
-    INV = '',
-    LIGHTER = nil,
```
`~ resources/[devcore]/devcore_smoke/bridge/esx/server.lua`
```diff
+function GetPlayerJob(source)
+    local p = ESX.GetPlayerFromId(source)
+    return p and p.job and p.job.name or nil
+end
+
+
+-- ── Hookah usable items ────────────────────────────────────────────────────
+Citizen.CreateThread(function()
+    Wait(500)
+    for itemKey, _ in pairs(Config.Hookah.Items) do
```
`~ resources/[devcore]/devcore_smoke/bridge/qb/client.lua`
```diff
-if GetResourceState('qb-core') ~= 'started'  then return end
-if GetResourceState('qbx_core') ~= 'started' and GetResourceState('qb-core') ~= 'started' then return end
-
-Framework = 'QB'
-QBCore = Config.Export()
-STATE = {}
-showKeyInteract = false
-
-
-Citizen.CreateThread(function()
```
`~ resources/[devcore]/devcore_smoke/bridge/qb/server.lua`
```diff
-if GetResourceState('qb-core') ~= 'started' then return end
-if GetResourceState('qbx_core') ~= 'started' and GetResourceState('qb-core') ~= 'started' then return end
+if GetResourceState('qb-core') ~= 'started' and GetResourceState('qbx_core') ~= 'started' then return end
+function GetPlayerJob(source)
+    local p = QBCore.Functions.GetPlayer(source)
+    return p and p.PlayerData and p.PlayerData.job and p.PlayerData.job.name or nil
+end
+
+
+-- ── Hookah usable items ───────────────────────────────────────────────────────
```
`~ resources/[devcore]/devcore_smoke/client/client.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[devcore]/devcore_smoke/client/functions.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[devcore]/devcore_smoke/client/utils.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[devcore]/devcore_smoke/configs/config.lua`
```diff
-Config = {}
-
-
-Config.Export = function()
-    if Framework == 'ESX'  then -- ESX
-    return exports['es_extended']:getSharedObject()
-    elseif Framework == 'QB'  then -- QB or QBX 
-    return exports['qb-core']:GetCoreObject()
-    end
-end
```
`~ resources/[devcore]/devcore_smoke/configs/items.lua`
```diff
-    --
-                Offset = vector3(0.12, 0.01, 0.02),
-                Rot = vector3(-119.0, 36.0, -32.0),},
+                Offset = vector3(0.114000, 0.021000, 0.000000),
+                Rot = vector3(234.522827, 0.000000, -3.900002),},
-                Offset = vector3(0.12, 0.01, 0.02),
-                Rot = vector3(-119.0, 36.0, -32.0),},
+                Offset = vector3(0.114000, 0.021000, 0.000000),
+                Rot = vector3(234.522827, 0.000000, -3.900002),},
+
```
`~ resources/[devcore]/devcore_smoke/fxmanifest.lua`
```diff
+
-name         'realistic-smoking'
+name         'devcore_smoke'
-version      '3.3'
+version      '4.0'
+ui_page 'ui/index.html'
+
+files {
+	'ui/index.html',
+	'ui/icons/*.png',
```
`~ resources/[devcore]/devcore_smoke/server/server.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/client.lua`
```diff
+require 'modules.liveitems.client'
-			if cache.vehicle then
+			local canOpenGlovebox = (not client.gloveboxseatrestriction and cache.vehicle) or (cache.vehicle and (cache.seat == -1 or cache.seat == 0))
+			if canOpenGlovebox then
-			if cache.vehicle then
+			local canOpenGlovebox = (not client.gloveboxseatrestriction and cache.vehicle) or (cache.vehicle and (cache.seat == -1 or cache.seat == 0))
+			if canOpenGlovebox then
+
+-- Server-Benachrichtigungen laufen über lib.notify (bei ESX → esx_notify)
+RegisterNetEvent('ox_inventory:notify', function(data)
```
`~ resources/[manuell_start]/ox_inventory/data/items.lua`
```diff
-}
+
+	['cigar_redwood'] = {
+		label = 'Redwood Cigar',
+		stack = true,
+		weight = 100,
+		close = true,
+		client = {
+			export = 'devcore_smoke.StartPlayerSmoking'
+		}
```
`~ resources/[manuell_start]/ox_inventory/fxmanifest.lua`
```diff
-version '2.47.9'
+version '2.48.1'
```
`~ resources/[manuell_start]/ox_inventory/init.lua`
```diff
-        enablestealcommand = GetConvarBool('inventory:enablestealcommand', true)
+        enablestealcommand = GetConvarBool('inventory:enablestealcommand', true),
+        gloveboxseatrestriction = GetConvarInt('inventory:gloveboxseatrestriction', 0) == 1
```
`~ resources/[manuell_start]/ox_inventory/locales/de.json`
```diff
-  "place_too_far": "Zu weit entfernt"
+  "place_too_far": "Zu weit entfernt",
+  "give_no_player": "Kein Spieler in der Nähe",
+  "give_help": "~INPUT_PICKUP~ %s übergeben~n~~INPUT_CELLPHONE_CANCEL~ Abbrechen",
+  "give_help_none": "Kein Spieler in der Nähe~n~~INPUT_CELLPHONE_CANCEL~ Abbrechen",
+  "os_not_ready": "Shops werden noch geladen, versuche es gleich nochmal",
+  "os_invalid": "Ungültige Aktion",
+  "os_not_buyable": "Dieser Shop kann nicht gekauft werden",
+  "os_already_owned": "Dieser Shop gehört bereits jemandem",
+  "os_too_far": "Du bist zu weit entfernt",
```
`~ resources/[manuell_start]/ox_inventory/locales/en.json`
```diff
-  "place_too_far": "Too far away"
+  "place_too_far": "Too far away",
+  "give_no_player": "No player nearby",
+  "give_help": "~INPUT_PICKUP~ Give %s~n~~INPUT_CELLPHONE_CANCEL~ Cancel",
+  "give_help_none": "No player nearby~n~~INPUT_CELLPHONE_CANCEL~ Cancel",
+  "os_not_ready": "Shops are still loading, try again shortly",
+  "os_invalid": "Invalid action",
+  "os_not_buyable": "This shop cannot be bought",
+  "os_already_owned": "This shop already has an owner",
+  "os_too_far": "You are too far away",
```
`~ resources/[manuell_start]/ox_inventory/modules/bridge/esx/client.lua`
```diff
-function client.setPlayerStatus(values)
-	for name, value in pairs(values) do
-		if value > 0 then TriggerEvent('esx_status:add', name, value) else TriggerEvent('esx_status:remove', name, -value) end
+if not lib.checkDependency('es_extended', '1.16.0') then
+	---@diagnostic disable-next-line: duplicate-set-field
+	function client.setPlayerStatus(values)
+		for name, value in pairs(values) do
+			if value > 0 then TriggerEvent('esx_status:add', name, value) else TriggerEvent('esx_status:remove', name, -value) end
+		end
+
```
`~ resources/[manuell_start]/ox_inventory/modules/bridge/esx/server.lua`
```diff
+local db = require 'modules.mysql.server'
+
+db.setup({
+	user = { table = 'users', col = 'identifier' },
+	vehicle = { table = 'owned_vehicles', col = 'plate' },
+})
+
+local itemStatuses = {}
+
+for name, item in pairs(lib.load('data.items') or {}) do
```
`~ resources/[manuell_start]/ox_inventory/modules/bridge/nd/server.lua`
```diff
+local db = require 'modules.mysql.server'
+
+db.setup({
+	user = { table = 'nd_characters', col = 'charid' },
+	vehicle = { table = 'nd_vehicles', col = 'id' },
+})
+
```
`~ resources/[manuell_start]/ox_inventory/modules/bridge/ox/server.lua`
```diff
+local db = require 'modules.mysql.server'
+
+db.setup({
+	user = { table = 'character_inventory', col = 'charid' },
+	vehicle = { table = 'vehicles', col = 'id' },
+})
```
`~ resources/[manuell_start]/ox_inventory/modules/bridge/qbx/server.lua`
```diff
+
+local db = require 'modules.mysql.server'
+
+db.setup({
+	user = { table = 'players', col = 'citizenid' },
+	vehicle = { table = 'player_vehicles', col = 'id' },
+})
+
```
`~ resources/[manuell_start]/ox_inventory/modules/hooks/server.lua`
```diff
+---Interner Hook (z.B. für Discord-Logs). fn wird vor der Aktion aufgerufen;
+---danach wird das Event hookId mit (success, payload) ausgelöst.
+---@param event string
+---@param fn fun(payload: table): boolean?
+---@return string hookId
+function server.registerInternalHook(event, fn)
+	if not eventHooks[event] then
+		eventHooks[event] = {}
+	end
+
```
`~ resources/[manuell_start]/ox_inventory/modules/inventory/server.lua`
```diff
+local db = require 'modules.mysql.server'
+---@param invType string
+---@param detailed? boolean return the full inventory instead of only the id
+---@return (string|number)[] | OxInventory[]
+function Inventory.GetInventories(invType, detailed)
+	if type(invType) ~= 'string' then
+		error(('expected invType to be a string (received %s)'):format(type(invType)))
+	end
+
+	local returnData = {}
```
`~ resources/[manuell_start]/ox_inventory/modules/items/shared.lua`
```diff
+-- Live-Items (ingame erstellt, siehe modules/liveitems)
+shared.newItem = newItem
+require('modules.liveitems.shared').registerInitial(ItemList, newItem)
+
```
`~ resources/[manuell_start]/ox_inventory/modules/mysql/server.lua`
```diff
-    local playerTable, playerColumn, vehicleTable, vehicleColumn
-
-    if shared.framework == 'ox' then
-        playerTable = 'character_inventory'
-        playerColumn = 'charid'
-        vehicleTable = 'vehicles'
-        vehicleColumn = 'id'
-    elseif shared.framework == 'esx' then
-        playerTable = 'users'
-        playerColumn = 'identifier'
```
`~ resources/[manuell_start]/ox_inventory/modules/shops/client.lua`
```diff
-if not lib then return end
-
-local shopTypes = {}
-local shops = {}
-local createBlip = require 'modules.utils.client'.CreateBlip
-
-for shopType, shopData in pairs(lib.load('data.shops') or {} --[[@as table<string, OxShop>]]) do
-	local shop = {
-		name = shopData.name,
-		groups = shopData.groups or shopData.jobs,
```
`~ resources/[manuell_start]/ox_inventory/modules/shops/server.lua`
```diff
+local OwnedShops = require 'modules.ownedshops.server'
-				price = (server.randomprices and (not slot.currency or slot.currency == 'money')) and (math.ceil(slot.price * (math.random(80, 120)/100))) or slot.price or 0,
+				price = (server.randomprices and not slot.fixedPrice and (not slot.currency or slot.currency == 'money')) and (math.ceil(slot.price * (math.random(80, 120)/100))) or slot.price or 0,
-			allowCard = properties.allowCard,
-		allowCard = shop.allowCard,
+	-- Kaufbare Shops: Inhaber-Shop nutzt sein eigenes Lager
+	local ownedItems, ownedLabel = OwnedShops.buildItems(shopType, id)
+
+	if ownedItems then
+		shop[id].items = ownedItems
```
`~ resources/[manuell_start]/ox_inventory/modules/utils/client.lua`
```diff
-if not lib then return end
-
-local Utils = {}
-
-function Utils.PlayAnim(wait, dict, name, blendIn, blendOut, duration, flag, rate, lockX, lockY, lockZ)
-    lib.requestAnimDict(dict)
-    TaskPlayAnim(cache.ped, dict, name, blendIn, blendOut, duration, flag, rate, lockX, lockY, lockZ)
-    RemoveAnimDict(dict)
-
-    if wait > 0 then Wait(wait) end
```
`~ resources/[manuell_start]/ox_inventory/server.lua`
```diff
+require 'modules.liveitems.server'
+require 'modules.throw.server'
+require 'modules.discordlogs.server'
+
+            if inv.player.ped == 0 then
+                Wait(0)
+            end
-                    if not data.id then
-                        data.id = (invType == 'glovebox' and 'glove' or 'trunk') .. plate
-                    end
```
`~ resources/[manuell_start]/ox_inventory/web/build/assets/index.css`
```diff
-body{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale;user-select:none;height:100vh;margin:0;font-family:-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Oxygen,Ubuntu,Cantarell,Fira Sans,Droid Sans,Helvetica Neue,sans-serif;background:0 0!important;overflow:hidden!important}#ro
-
-.inventory-control .inventory-control-payment{display:flex;width:100%;gap:4px;padding:4px;box-sizing:border-box;background-color:#0c0c0c66;border-radius:4px}.inventory-control .inventory-control-payment-button{flex:1;color:#ffffff99;text-transform:uppercase;background-color:transparent;border:none;
+@import "https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Rajdhani:wght@600;700&display=swap";body{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale;user-select:none;height:100vh;margin:0;font-family:Inter,Segoe UI,Roboto,sans-serif;background:0 0!import
```
`~ resources/[manuell_start]/ox_inventory/web/build/assets/index.js`
```diff
-var e=Object.create,t=Object.defineProperty,n=Object.getOwnPropertyDescriptor,r=Object.getOwnPropertyNames,i=Object.getPrototypeOf,a=Object.prototype.hasOwnProperty,o=(e,t)=>()=>(t||(e((t={exports:{}}).exports,t),e=null),t.exports),s=(e,i,o,s)=>{if(i&&typeof i==`object`||typeof i==`function`)for(va
+var e=Object.create,t=Object.defineProperty,n=Object.getOwnPropertyDescriptor,r=Object.getOwnPropertyNames,i=Object.getPrototypeOf,a=Object.prototype.hasOwnProperty,o=(e,t)=>()=>(t||(e((t={exports:{}}).exports,t,t.exports),e=null),t.exports),s=(e,i,o,s)=>{if(i&&typeof i==`object`||typeof i==`functi
-`+me+e+he}var _e=!1;function ve(e,t){if(!e||_e)return``;_e=!0;var n=Error.prepareStackTrace;Error.prepareStackTrace=void 0;try{var r={DetermineComponentFrameRoot:function(){try{if(t){var n=function(){throw Error()};if(Object.defineProperty(n.prototype,`props`,{set:function(){throw Error()}}),typeof
+`+ke+e+Ae}var Me=!1;function Ne(e,t){if(!e||Me)return``;Me=!0;var n=Error.prepareStackTrace;Error.prepareStackTrace=void 0;try{var r={DetermineComponentFrameRoot:function(){try{if(t){var n=function(){throw Error()};if(Object.defineProperty(n.prototype,"props",{set:function(){throw Error()}}),typeof
-`+c[r].replace(` at new `,` at `);return e.displayName&&u.includes(`<anonymous>`)&&(u=u.replace(`<anonymous>`,e.displayName)),u}while(1<=r&&0<=i);break}}}finally{_e=!1,Error.prepareStackTrace=n}return(n=e?e.displayName||e.name:``)?ge(n):``}function ye(e,t){switch(e.tag){case 26:case 27:case 5:retur
+`+c[r].replace(` at new `,` at `);return e.displayName&&u.includes(`<anonymous>`)&&(u=u.replace(`<anonymous>`,e.displayName)),u}while(1<=r&&0<=i);break}}}finally{Me=!1,Error.prepareStackTrace=n}return(n=e?e.displayName||e.name:``)?je(n):``}function Pe(e,t){switch(e.tag){case 26:case 27:case 5:retur
-`+e.stack}}var xe=Object.prototype.hasOwnProperty,Se=t.unstable_scheduleCallback,Ce=t.unstable_cancelCallback,we=t.unstable_shouldYield,Te=t.unstable_requestPaint,Ee=t.unstable_now,De=t.unstable_getCurrentPriorityLevel,Oe=t.unstable_ImmediatePriority,ke=t.unstable_UserBlockingPriority,Ae=t.unstable
-`).replace(Md,``)}function Pd(e,t){return t=Nd(t),Nd(e)===t}function Z(e,t,n,r,a,o){switch(n){case`children`:typeof r==`string`?t===`body`||t===`textarea`&&r===``||Gt(e,r):(typeof r==`number`||typeof r==`bigint`)&&t!==`body`&&Gt(e,``+r);break;case`className`:kt(e,`class`,r);break;case`tabIndex`:kt(
-]`).replace(`lheading`,Xh).replace(`|table`,``).replace(`blockquote`,` {0,3}>`).replace(`|fences`,``).replace(`|list`,``).replace(`|html`,``).replace(`|tag`,``).getRegex()},dg=/^\\([!"#$%&'()*+,\-./:;<=>?@\[\]\\^_`{|}~])/,fg=/^(`+)([^`]|[^`][\s\S]*?[^`])\1(?!`)/,pg=/^( {2,}|\\)\n(?!\s*$)/,mg=/^(`+|
-`),n=t.length-1;for(;n>=0&&Hh.blankLine.test(t[n]);)n--;return t.length-n<=2?e:t.slice(0,n+1).join(`
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_ACIDPACKAGE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_ADVANCEDRIFLE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_APPISTOL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_ASSAULTRIFLE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_ASSAULTRIFLE_MK2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_ASSAULTSHOTGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_ASSAULTSMG.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_AUTOSHOTGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_BALL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_BAT.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_BATTLEAXE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_BOTTLE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_BULLPUPRIFLE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_BULLPUPRIFLE_MK2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_BULLPUPSHOTGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_BZGAS.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_CANDYCANE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_CARBINERIFLE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_CARBINERIFLE_MK2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_CERAMICPISTOL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_COMBATMG.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_COMBATMG_MK2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_COMBATPDW.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_COMBATPISTOL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_COMBATSHOTGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_COMPACTLAUNCHER.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_COMPACTRIFLE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_CROWBAR.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_DBSHOTGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_DIGISCANNER.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_DOUBLEACTION.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_EMPLAUNCHER.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_FERTILIZERCAN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_FIREEXTINGUISHER.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_FIREWORK.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_FLARE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_FLAREGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_FLASHLIGHT.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_GADGETPISTOL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_GOLFCLUB.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_GRENADE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_GRENADELAUNCHER.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_GUSENBERG.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_HAMMER.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_HATCHET.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_HAZARDCAN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_HEAVYPISTOL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_HEAVYRIFLE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_HEAVYSHOTGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_HEAVYSNIPER.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_HEAVYSNIPER_MK2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_HOMINGLAUNCHER.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_KNIFE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_KNUCKLE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_MACHETE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_MACHINEPISTOL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_MARKSMANPISTOL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_MARKSMANRIFLE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_MARKSMANRIFLE_MK2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_METALDETECTOR.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_MG.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_MICROSMG.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_MILITARYRIFLE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_MINIGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_MINISMG.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_MOLOTOV.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_MUSKET.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_NAVYREVOLVER.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_NIGHTSTICK.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_PETROLCAN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_PIPEBOMB.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_PISTOL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_PISTOL50.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_PISTOLXM3.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_PISTOL_MK2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_POOLCUE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_PRECISIONRIFLE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_PROXMINE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_PUMPSHOTGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_PUMPSHOTGUN_MK2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_RAILGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_RAILGUNXM3.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_RAYCARBINE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_RAYMINIGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_RAYPISTOL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_REVOLVER.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_REVOLVER_MK2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_RPG.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_SAWNOFFSHOTGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_SMG.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_SMG_MK2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_SMOKEGRENADE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_SNIPERRIFLE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_SNOWBALL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_SNSPISTOL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_SNSPISTOL_MK2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_SPECIALCARBINE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_SPECIALCARBINE_MK2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_STICKYBOMB.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_STONE_HATCHET.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_STUNGUN.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_SWITCHBLADE.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_TECPISTOL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_VINTAGEPISTOL.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/WEAPON_WRENCH.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/advancedkit.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/ammo-9.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/ammo-musket.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/ammo-rifle.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/ammo-rifle2.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/ammo-shotgun.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/armour.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/at_flashlight.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/bandage.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/black_money.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/burger.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/cigarette.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/cocaine.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/donut.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/fries.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/garbage.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/hookah_blackberry_tobacco.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/hookah_blueberry_tobacco.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/hookah_cherry_tobacco.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/hookah_raspberry_tobacco.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/lockpick.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/medikit.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/meth.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/money.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/mustard.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/panties.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/paperbag.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/parachute.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/phone.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/radio.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/readme.md`
```diff
-- All files prefixed with _ammo-_, _at\__, and _WEAPON\__.
+
+- All files prefixed with _ammo-_, \_at\_\_, and \_WEAPON\_\_.
```
`~ resources/[manuell_start]/ox_inventory/web/images/sprunk.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/trash_bread.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/trash_can.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/trash_chips.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/water.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/web/images/weed.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-11-29T17:01:27Z","categoryId":"1551161549018759170","webhooks":{"housing":{"url":"https://discord.com/api/webhooks/1570424984998912021/***","webhookId":"1570424984998912021","channelId":"1570424980183842916"},"staff":{"url":"https://discord.com/api/webhooks/1552971123233394708/**
+{"categoryId":"1551161549018759170","updatedAt":"2026-11-29T20:44:54Z","webhooks":{"einreise":{"webhookId":"1552971088328392714","channelId":"1552971085937381431","url":"https://discord.com/api/webhooks/1552971088328392714/***"},"versicherung":{"webhookId":"1535733186921898004","channelId":"1535733
```
`− resources/[devcore]/devcore_smoke/LICENSE.md`
```diff
- Gelöscht
```
`− resources/[devcore]/devcore_smoke/README.md`
```diff
- Gelöscht
```
`− resources/[manuell_start]/ox_inventory/README.md`
```diff
- Gelöscht
```
