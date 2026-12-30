# 📋 FiveM Changelog

Automatisch generiert aus `/home/FiveM` — stündlich aktualisiert.

## 2026-12-30 18:20 Uhr
**+1** neu · **~10** geändert · **-0** gelöscht
`+ resources/[esx_addons]/EasyAdmin/plugins/expose/expose_http_server.js`
```diff
+ Neue Datei
```
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[esx_addons]/EasyAdmin/fxmanifest.lua`
```diff
-    "plugins/**/*_server.lua"
+    "plugins/**/*_server.lua",
+    "plugins/**/*_server.js"
```
`~ resources/[esx_addons]/EasyAdmin/html/app.js`
```diff
+//             POST https://<res>/clipFinished { id, copied, opened }
+        area.style.cssText = 'position:fixed;top:0;left:0;opacity:0;user-select:text';
+        area.focus();
-        document.execCommand('copy');
+        let copied = false;
+        try { copied = document.execCommand('copy'); } catch (error) { /* bleibt false */ }
+        return copied;
+    }
+
+    // Öffnet den Standardbrowser des Spielers (FiveM-Funktion)
```
`~ resources/[esx_addons]/EasyAdmin/language/de.json`
```diff
-    "exposecopylink": "Enter kopiert den Link.",
+    "exposeopenlink": "Enter öffnet den Link im Browser und kopiert ihn.",
+    "uilinkopened": "Link im Browser geöffnet und kopiert.",
+    "uicopyfailed": "Kopieren hat nicht geklappt.",
```
`~ resources/[esx_addons]/EasyAdmin/language/en.json`
```diff
-    "exposecopylink": "Press Enter to copy the link.",
+    "exposeopenlink": "Press Enter to open the link in your browser and copy it.",
+    "uilinkopened": "Link opened in your browser and copied.",
+    "uicopyfailed": "Copying failed.",
```
`~ resources/[esx_addons]/EasyAdmin/plugins/expose/expose_client.lua`
```diff
-local function addError(menu, key, title)
-	addRow(menu, title or GetLocalisedText("exposefailed"), title and "~o~" .. GetLocalisedText("exposefailed") or "", GetLocalisedText(key))
+local function addError(menu, key, title, detail)
+	local description = GetLocalisedText(key) .. (detail and " (" .. detail .. ")" or "")
+	addRow(menu, title or GetLocalisedText("exposefailed"), title and "~o~" .. GetLocalisedText("exposefailed") or "", description)
-		addError(menu, exposes.error, GetLocalisedText("exposeexposes"))
+		addError(menu, exposes.error, GetLocalisedText("exposeexposes"), exposes.detail)
-		addError(menu, customers.error, GetLocalisedText("exposecustomers"))
+		addError(menu, customers.error, GetLocalisedText("exposecustomers"), customers.detail)
-		addError(menu, enty.error, GetLocalisedText("exposeenty"))
```
`~ resources/[esx_addons]/EasyAdmin/plugins/expose/expose_config_server.lua`
```diff
-	apiKey = "***",
+	apiKey = "***",
```
`~ resources/[esx_addons]/EasyAdmin/plugins/expose/expose_server.lua`
```diff
-local API_URL = "https://api.expose-bots.de/v1/"
+local API_PATH = "/v1/" -- Host und TLS: expose_http_server.js
+-- cb(data) bei Erfolg, cb(nil, Sprachschlüssel, Detail) bei Fehler. cb läuft genau einmal.
-	local function finish(data, err)
+	local function finish(data, err, detail, raw)
-		cb(data, err)
+		if err then
+			-- Immer in die Konsole, sonst ist die Ursache nicht zu finden. Der Key steht nie mit drin.
+			local text = tostring(raw or ""):gsub(key:gsub("%p", "%%%0"), "***")
+			print(("^3EasyAdmin EXPOSE: /%s fehlgeschlagen: %s %s^7"):format(endpoint, detail, clean(text, 200)))
```
`~ resources/[esx_addons]/EasyAdmin/shared/util_shared.lua`
```diff
+	RegisterNUICallback("clipFinished", function(data, cb)
+		finishClip(data)
+		cb('ok')
+	end)
+
+-- Kopieren klappt im NUI nur zuverlässig mit Fokus. Den bekommt es kurz und gibt ihn sofort zurück.
+local clipId, clipPending = 0, false
+
+local function sendClip(text, open)
+	if alreadyTyping then return end -- Eingabefenster hat den Fokus gerade selbst
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"esx":{"url":"https://discord.com/api/webhooks/1557386326951592027/***","webhookId":"1557386326951592027","channelId":"1420103430562910370"},"esx_jobs":{"url":"https://discord.com/api/webhooks/1557386364578955274/***","webhookId":"1557386364578955274","channelId":"1557386361172918374"}
+{"updatedAt":"2026-12-30T17:00:44Z","categoryId":"1551161549018759170","webhooks":{"housing":{"channelId":"1570424980183842916","webhookId":"1570424984998912021","url":"https://discord.com/api/webhooks/1570424984998912021/***"},"marriage":{"channelId":"1467556343492640830","webhookId":"146755638203
```

## 2026-12-30 17:21 Uhr
**+36** neu · **~23** geändert · **-3** gelöscht
`+ resources/[esx_addons]/EasyAdmin/LICENSE.md`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/backups/banlist_23_42_23_12_2026.json`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/backups/banlist_23_45_23_12_2026.json`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/backups/banlist_23_46_24_12_2026.json`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/backups/banlist_23_48_24_12_2026.json`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/bot.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/chat_bridge.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/announce.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/ban.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/baninfo.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/cleanup.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/freeze.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/kick.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/mute.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/playerinfo.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/playerlist.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/refreshperms.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/screenshot.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/slap.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/unban.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/unfreeze.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/unmute.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/commands/warn.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/functions.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/logging.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/player_events.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/reports.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/roles.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/dist/server_status.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/plugins/expose/expose_client.lua`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/plugins/expose/expose_config_server.lua`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/plugins/expose/expose_server.lua`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/plugins/expose/expose_shared.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/client/cctv.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/server/cctv.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/server/upload.lua`
```diff
+ Neue Datei
```
`~ resources/[esx_addons]/EasyAdmin/html/menu.lua`
```diff
+	exposecheck = "shield", exposeexposes = "flag", exposecustomers = "user-x", exposeenty = "radar", exposeloading = "clock", exposefailed = "triangle-alert",
```
`~ resources/[esx_addons]/EasyAdmin/language/de.json`
```diff
+    "exposecheck": "Expose-Check",
+    "exposecheckguide": "Fragt Exposes, Cheat-Käufe und Enty-Einträge zur Discord-ID des Spielers ab.",
+    "exposeloading": "Wird abgefragt …",
+    "exposefailed": "Fehler",
+    "exposeexposes": "Exposes",
+    "exposecustomers": "Cheat-Käufer",
+    "exposeenty": "Enty",
+    "exposeproducts": "Produkte: %s",
+    "exposeservers": "Aufgefallen auf: %s",
+    "exposebans": "Anticheat-Banns: %s",
```
`~ resources/[esx_addons]/EasyAdmin/language/en.json`
```diff
+    "exposecheck": "Expose check",
+    "exposecheckguide": "Looks up exposes, cheat purchases and Enty records for the player's Discord ID.",
+    "exposeloading": "Looking up …",
+    "exposefailed": "Error",
+    "exposeexposes": "Exposes",
+    "exposecustomers": "Cheat customer",
+    "exposeenty": "Enty",
+    "exposeproducts": "Products: %s",
+    "exposeservers": "Caught on: %s",
+    "exposebans": "Anticheat bans: %s",
```
`~ resources/[selfcode]/rmc_blitzerapp/client.lua`
```diff
+local abo = { ends = 0, date = nil } -- ends: GetGameTimer(), bis zu dem bezahlt ist
+
+local function hasAbo() return not Config.Abo.Enabled or GetGameTimer() < abo.ends end
-        if not settings.blips or not targets[key] then
+        if not settings.blips or not targets[key] or not hasAbo() then
-    if not settings.blips then return end
+    if not settings.blips or not hasAbo() then return end
-    if not style or not settings.warn or by == GetPlayerServerId(PlayerId()) or not hasPhone() then return end
+    if not style or not settings.warn or not hasAbo() or by == GetPlayerServerId(PlayerId()) or not hasPhone() then return end
+local function phoneNote(title, content)
```
`~ resources/[selfcode]/rmc_blitzerapp/config.lua`
```diff
+-- ============================================================ Abo
+
+Config.Abo = {
+    Enabled = true,                    -- false = App ist kostenlos
+    Price = 5000,                      -- Preis für einen Monat
+    Days = 30,                         -- so viele echte Tage läuft ein Monat
+    Account = 'bank',                  -- 'bank' oder 'money' (Bargeld)
+    RenewDays = 5,                     -- so viele Tage vor Ablauf kann man verlängern
+}
+
```
`~ resources/[selfcode]/rmc_blitzerapp/fxmanifest.lua`
```diff
-version '1.0.0'
+version '1.1.0'
-server_script 'server.lua'
+server_scripts {
+    '@oxmysql/lib/MySQL.lua',
+    'server.lua',
+}
+
+dependencies {
+    'es_extended',
```
`~ resources/[selfcode]/rmc_blitzerapp/server.lua`
```diff
+        exports.rmc_blitzerapp:HasAbo(spieler)                        -- true / false
+local ESX = exports['es_extended']:getSharedObject()
+local ABO = Config.Abo
+
-local function sync(target) TriggerClientEvent('rmc_blitzerapp:reports', target or -1, list()) end
+-- ============================================================ Abo
+
+local subs = {}       -- [source] = { identifier, untilTime }
+local buying = {}     -- [source] = true, solange ein Kauf läuft
+local ready = false
```
`~ resources/[selfcode]/rmc_blitzerapp/ui/app.css`
```diff
+/* ---------- Abo ---------- */
+
+.hero { display: grid; justify-items: center; gap: 0.3rem; margin-top: 1.5rem; text-align: center; }
+.hero .icon { width: 6rem; height: 6rem; margin-bottom: 0.8rem; padding: 1.5rem; border-radius: 1.6rem; background: #e4c48a; color: #1b1713; }
+.perks { display: grid; gap: 0.9rem; margin: 2.2rem 0; list-style: none; }
+.perks li { display: flex; gap: 0.8rem; }
+.perks .icon { color: var(--gold); }
+.price { margin-bottom: 1rem; text-align: center; color: var(--muted); }
+.price b { font: 700 2.6rem/1 'Barlow Condensed', sans-serif; color: var(--text); }
+.buy, .back { width: 100%; min-height: 3.4rem; border-radius: 1rem; }
```
`~ resources/[selfcode]/rmc_blitzerapp/ui/app.js`
```diff
-const state = { page: 'home', settings: {}, items: [], place: '', distances: [], open: null, ready: false };
+const state = { page: 'home', settings: {}, items: [], place: '', distances: [], open: null, ready: false, abo: { active: true }, confirm: false };
+// Kaufen immer in zwei Schritten, damit niemand aus Versehen bezahlt
+function buyNodes(label) {
+    const price = `${Number(state.abo.price || 0).toLocaleString('de-DE')} $`, from = state.abo.cash ? 'in bar' : 'von deinem Konto';
+    const main = el('button', 'buy', state.confirm ? `Ja, ${price} bezahlen` : `${label} für ${price}`);
+    main.onclick = () => {
+        if (!state.confirm) { state.confirm = true; return draw(); }
+        state.confirm = false;
+        call('buy');
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
+            { key = 'expose',         name = 'expose-treffer',  topic = 'EasyAdmin: EXPOSE-Treffer beim Joinen', label = 'Expose' },
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-30T09:01:32Z","webhooks":{"pepperspray":{"url":"https://discord.com/api/webhooks/1578547771214921769/***","webhookId":"1578547771214921769","channelId":"1578547769025503283"},"ausbluten":{"url":"https://discord.com/api/webhooks/15529710792390
+{"webhooks":{"esx":{"url":"https://discord.com/api/webhooks/1557386326951592027/***","webhookId":"1557386326951592027","channelId":"1420103430562910370"},"esx_jobs":{"url":"https://discord.com/api/webhooks/1557386364578955274/***","webhookId":"1557386364578955274","channelId":"1557386361172918374"}
```
`~ resources/[selfcode]/rmc_core/server/webhook_links.lua`
```diff
+
+    -- EasyAdmin EXPOSE-Treffer (leer = Auto-Setup legt #expose-treffer + Webhook an)
+    expose         = '',
```
`~ resources/[selfcode]/rmc_dispatch/client/calls.lua`
```diff
-        count = call.count, responders = call.responders, mine = call.mine, canReply = call.canReply, caller = call.caller, plate = call.plate, track = call.track, dist = distanceTo(call),
+        count = call.count, responders = call.responders, mine = call.mine, canReply = call.canReply, caller = call.caller, plate = call.plate, track = call.track, cam = call.cam, dist = distanceTo(call),
```
`~ resources/[selfcode]/rmc_dispatch/client/main.lua`
```diff
+        StopWatching()
-    Send('config', { statuses = Config.Status, jobs = jobs, cops = cop, keys = Config.Keys, seconds = Config.Ui.PopupSeconds, toastSeconds = Config.Ui.ToastSeconds, top = Config.Ui.Top, blips = showBlips, sound = sound, volumes = Config.Ui.Sounds, blitzer = Config.Blitzer.Enabled })
+    Send('config', { statuses = Config.Status, jobs = jobs, cops = cop, keys = Config.Keys, seconds = Config.Ui.PopupSeconds, toastSeconds = Config.Ui.ToastSeconds, top = Config.Ui.Top, blips = showBlips, sound = sound, volumes = Config.Ui.Sounds, blitzer = Config.Blitzer.Enabled, cctv = Config.Cct
-function OpenTablet()
+function OpenTablet(tab)
+    if Watching then return StopWatching() end -- danach geht das Tablet von selbst wieder auf
-    Send('open', { panic = panicOn })
+    SendCctv()
+    Send('open', { panic = panicOn, tab = tab })
-RegisterCommand('dispatch', OpenTablet, false)
```
`~ resources/[selfcode]/rmc_dispatch/client/photo.lua`
```diff
+        if data.cctv then return TriggerLatentServerEvent('rmc_dispatch:cctvPhoto', 250000, tonumber(data.id), data.image) end
```
`~ resources/[selfcode]/rmc_dispatch/config.lua`
```diff
+-- ============================================================ Überwachungskameras
+
+-- Setzen: Tablet, Reiter „Kameras“ oder /kamera Name. Entfernen: im Tablet oder /kameraweg (nächste im Umkreis von 20 m)
+Config.Cctv = {
+    Enabled = true,
+    MinGrade = 0,              -- ab diesem Rang darf die Polizei Kameras setzen und entfernen (zuschauen dürfen alle Polizisten)
+    AdminGroups = { owner = true },
+    Max = 60,                  -- so viele Kameras insgesamt
+    Model = 'prop_cctv_cam_01a',
+    ModelHeading = 180.0,      -- zeigt das Gehäuse in die falsche Richtung: 0.0, 90.0 oder 270.0 probieren. Das Bild ändert sich dadurch nicht
```
`~ resources/[selfcode]/rmc_dispatch/fxmanifest.lua`
```diff
-version '1.2.0'
+version '1.4.0'
+    'client/cctv.lua',
+    'server/upload.lua',
+    'server/cctv.lua',
```
`~ resources/[selfcode]/rmc_dispatch/html/app.js`
```diff
+    'cctv': '<path d="M16.75 12h3.632a1 1 0 0 1 .894 1.447l-2.034 4.069a1 1 0 0 1-1.708.134l-2.124-2.97"/><path d="M17.106 9.053a1 1 0 0 1 .447 1.341l-3.106 6.211a1 1 0 0 1-1.342.447L3.61 12.3a2.92 2.92 0 0 1-1.3-3.91L3.69 5.6a2.92 2.92 0 0 1 3.92-1.3z"/><path d="M2 19h3.76a2 2 0 0 0 1.8-1.1L9 15"/
+    'trash': '<path d="M10 11v6"/><path d="M14 11v6"/><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6"/><path d="M3 6h18"/><path d="M8 6V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/>',
+    'eye': '<path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0"/><circle cx="12" cy="12" r="3"/>',
+    'bell': '<path d="M10.268 21a2 2 0 0 0 3.464 0"/><path d="M3.262 15.326A1 1 0 0 0 4 17h16a1 1 0 0 0 .74-1.673C19.41 13.956 18 12.499 18 8A6 6 0 0 0 6 8c0 4.499-1.411 5.956-2.738 7.326"/>',
-const state = { me: null, statuses: [], jobs: {}, cops: {}, keys: {}, seconds: 12, calls: [], units: [], selected: null, tab: 'calls', photos: null, sound: true, volumes: {}, blips: true, panic: false, filter: 'all' };
+const state = { me: null, statuses: [], jobs: {}, cops: {}, keys: {}, seconds: 12, calls: [], units: [], selected: null, tab: 'calls', photos: null, cams: [], cam: null, camRemove: false, sound: true, volumes: {}, blips: true, panic: false, filter: 'all' };
-    const isCop = !!state.cops[me.job] && state.blitzer;
-    $('tab-photos').hidden = !isCop;
-    if (!isCop && state.tab === 'photos') setTab('calls');
+    const cop = !!state.cops[me.job], tabs = { photos: cop && state.blitzer, cctv: cop && state.cctv };
```
`~ resources/[selfcode]/rmc_dispatch/html/index.html`
```diff
+    <div id="watch">
+        <div class="watch-info"><b id="watch-name"></b><small id="watch-place"></small></div>
+        <div class="watch-live"><span class="live">LIVE</span><b id="watch-time"></b><small><span id="watch-count"></span>, Zoom <span id="watch-zoom">1,0x</span></small></div>
+        <div id="watch-keys" class="keys"></div>
+    </div>
+    <div id="place"><b id="place-title"></b><div id="place-keys" class="keys"></div></div>
+
+            <button id="tab-cctv">Kameras</button>
+        <div id="view-cctv" class="view" hidden>
+            <section class="col-list">
```
`~ resources/[selfcode]/rmc_dispatch/html/style.css`
```diff
+/* ---------- Kameras ---------- */
+
+#view-cctv { grid-template-columns: minmax(0, 1fr) minmax(0, 1.35fr); }
+#view-cctv .line:first-child { margin-bottom: calc(var(--u) * 1.1); }
+#cam-new { padding-top: calc(var(--u) * 1.3); border-top: 1px solid var(--line); }
+#cam-detail h2 { font-size: calc(var(--u) * 2.9); line-height: 1.1; overflow-wrap: anywhere; }
+.watch-card { width: 100%; display: grid; place-items: center; align-content: center; gap: calc(var(--u) * 0.3); height: calc(var(--u) * 24); margin-top: calc(var(--u) * 1.4); border-radius: calc(var(--u) * 1.2); background: var(--raised); transition: background-color 0.12s; }
+.watch-card:hover { background: #37312a; }
+.watch-card .icon { width: calc(var(--u) * 7); height: calc(var(--u) * 7); margin-bottom: calc(var(--u) * 0.8); padding: calc(var(--u) * 1.7); border-radius: 50%; background: var(--gold); color: var(--ink); }
+.watch-card b { font: 700 calc(var(--u) * 2.3)/1.1 'Barlow Condensed', sans-serif; }
```
`~ resources/[selfcode]/rmc_dispatch/server/blitzer.lua`
```diff
-local API = 'https://api.arkser.com/api/v3/file/base64' -- Fivemanage heißt jetzt Arkser
-local MAX_BYTES = 400 * 1024
-local HINTS = {
-    [0] = 'der Server erreicht api.arkser.com nicht (Firewall/DNS?)', [400] = 'die Anfrage wurde abgelehnt', [401] = 'Schlüssel falsch oder abgelaufen',
-    [403] = 'Schlüssel hat keine Rechte für Medien oder der Speicher ist voll', [413] = 'Bild zu groß',
-}
-
-local function apiKey()
-    local key = FivemanageConfig and FivemanageConfig.ApiKey or ''
-    if key == '' then key = GetConvar('RMC_BLITZER_KEY', '') end
```
`~ resources/[selfcode]/rmc_dispatch/server/fivemanage_config.lua`
```diff
-    ApiKey = '',
+    ApiKey = 'jGJKxDO4SgioDYOfJjAHZj1OTOryeyT1',
```
`~ resources/[selfcode]/rmc_dispatch/server/main.lua`
```diff
-        responders = call.responders, canReply = call.caller ~= nil, caller = call.callerName, track = call.track, plate = call.plate,
+        responders = call.responders, canReply = call.caller ~= nil, caller = call.callerName, track = call.track, plate = call.plate, cam = call.cam,
-        responders = {}, caller = data.caller, callerName = data.callerName and clean(data.callerName, 40) or nil, track = data.track, plate = data.plate, kind = data.kind,
+        responders = {}, caller = data.caller, callerName = data.callerName and clean(data.callerName, 40) or nil, track = data.track, plate = data.plate, kind = data.kind, cam = data.cam,
-Dispatch = { ESX = ESX, notify = notify, limited = limited, clean = clean, units = units, coordsOf = coordsOf }
+-- Für server/blitzer.lua und server/cctv.lua
+Dispatch = { ESX = ESX, notify = notify, limited = limited, clean = clean, units = units, coordsOf = coordsOf, sendCall = sendCall }
-print('^2[rmc_dispatch]^7 Leitstelle bereit (Version 5)')
+print('^2[rmc_dispatch]^7 Leitstelle bereit (Version 7)')
```
`− resources/[selfcode]/rmc_core/config.lua.bak-hornboost-20261230`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_core/config.lua.bak-owner-20261229`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_core/fxmanifest.lua.bak-owner-20261229`
```diff
- Gelöscht
```

## 2026-12-30 16:21 Uhr
**+20** neu · **~7** geändert · **-0** gelöscht
`+ resources/[selfcode]/rmc_blitzerapp/client.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/server.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/ui/app.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/ui/app.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/ui/fonts/barlow-600.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/ui/fonts/barlow-condensed-700.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/ui/icon.svg`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/ui/icons.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/ui/index.html`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/ui/overlay.html`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/ui/sounds/blitzer.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/ui/sounds/blitzer.ogg`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/ui/sounds/warn_sound.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_blitzerapp/ui/sounds/warn_sound.ogg`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/html/sounds/dispatch.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/html/sounds/dispatch.ogg`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/html/sounds/panic.mp3`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/html/sounds/panic.ogg`
```diff
+ Neue Datei
```
`~ resources/[selfcode]/rmc_dispatch/client/detect.lua`
```diff
+local cameraList = {} -- wie vom Server geschickt, für andere Scripts
+
+-- Alle Blitzer: { { id, x, y, z, limit, name }, … }   (nutzt die BlitzerApp)
+exports('GetBlitzer', function() return cameraList end)
+    cameraList = list or {}
```
`~ resources/[selfcode]/rmc_dispatch/client/main.lua`
```diff
-    Send('config', { statuses = Config.Status, jobs = jobs, cops = cop, keys = Config.Keys, seconds = Config.Ui.PopupSeconds, toastSeconds = Config.Ui.ToastSeconds, top = Config.Ui.Top, blips = showBlips, sound = sound, blitzer = Config.Blitzer.Enabled })
+    Send('config', { statuses = Config.Status, jobs = jobs, cops = cop, keys = Config.Keys, seconds = Config.Ui.PopupSeconds, toastSeconds = Config.Ui.ToastSeconds, top = Config.Ui.Top, blips = showBlips, sound = sound, volumes = Config.Ui.Sounds, blitzer = Config.Blitzer.Enabled })
```
`~ resources/[selfcode]/rmc_dispatch/config.lua`
```diff
+    Sounds = {                 -- html/sounds/dispatch.mp3 und panic.mp3
+        Dispatch = 50,         -- Lautstärke in Prozent: neuer Einsatz
+        Panic = 60,            -- Lautstärke in Prozent: Panic und Kollege am Boden
+        DispatchSeconds = 7,   -- der Einsatz-Ton dauert gut 6 Sekunden, mit z. B. 2 wird er früher beendet
+    },
```
`~ resources/[selfcode]/rmc_dispatch/fxmanifest.lua`
```diff
-version '1.1.0'
+version '1.2.0'
+    'html/sounds/*.mp3',
+    'html/sounds/*.ogg',
```
`~ resources/[selfcode]/rmc_dispatch/html/app.js`
```diff
-const state = { me: null, statuses: [], jobs: {}, cops: {}, keys: {}, seconds: 12, calls: [], units: [], selected: null, tab: 'calls', photos: null, sound: true, blips: true, panic: false, filter: 'all' };
+const state = { me: null, statuses: [], jobs: {}, cops: {}, keys: {}, seconds: 12, calls: [], units: [], selected: null, tab: 'calls', photos: null, sound: true, volumes: {}, blips: true, panic: false, filter: 'all' };
-let audio = null;
-function tone(freq, start, length, volume, type) {
-    const osc = audio.createOscillator(), gain = audio.createGain(), at = audio.currentTime + start;
-    osc.type = type || 'sine';
-    osc.frequency.setValueAtTime(freq, at);
-    gain.gain.setValueAtTime(0.0001, at);
-    gain.gain.exponentialRampToValueAtTime(volume, at + 0.015);
-    gain.gain.setValueAtTime(volume, at + length * 0.7);
```
`~ resources/[selfcode]/rmc_dispatch/server/blitzer.lua`
```diff
+-- Alle Blitzer für andere Server-Scripts: { { id, x, y, z, limit, name }, … }
+exports('GetBlitzer', cameraList)
+
```
`~ resources/[selfcode]/rmc_dispatch/server/main.lua`
```diff
-print('^2[rmc_dispatch]^7 Leitstelle bereit (Version 3)')
+print('^2[rmc_dispatch]^7 Leitstelle bereit (Version 5)')
```

## 2026-12-30 15:21 Uhr
**+27** neu · **~2** geändert · **-0** gelöscht
`+ resources/[selfcode]/rmc_dispatch/client/calls.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/client/detect.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/client/main.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/client/photo.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/html/app.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/html/fonts/barlow-600.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/html/fonts/barlow-condensed-700.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/html/index.html`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/html/logo.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/html/style.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/server/blitzer.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/server/fivemanage_config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_dispatch/server/main.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/client.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/html/app.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/html/fonts/barlow-600.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/html/fonts/barlow-condensed-700.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/html/index.html`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/html/logo.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/html/style.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/items/funk_einbau.png`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/items/items.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/server.lua`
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

## 2026-12-30 14:20 Uhr
**+0** neu · **~0** geändert · **-5** gelöscht
`− resources/[selfcode]/rmc_aduty_test/README.md`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_aduty_test/client/main.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_aduty_test/config.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_aduty_test/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_aduty_test/server/main.lua`
```diff
- Gelöscht
```

## 2026-12-30 10:20 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-30T00:12:00Z","webhooks":{"afk":{"webhookId":"1512475306554953789","channelId":"1512475286229356617","url":"https://discord.com/api/webhooks/1512475306554953789/***"},"esx_paycheck":{"webhookId":"1557386357381533816","channelId":"1557386352226598913","url":"https://discord.com
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-30T09:01:32Z","webhooks":{"pepperspray":{"url":"https://discord.com/api/webhooks/1578547771214921769/***","webhookId":"1578547771214921769","channelId":"1578547769025503283"},"ausbluten":{"url":"https://discord.com/api/webhooks/15529710792390
```

## 2026-12-30 02:21 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[okok]/okokBanking/transactions.json`
```diff
-    "char2:95e98569cca18ee079f5fe27ab54152ede42f277": [
+    "char4:f6a7d1d68111745581e11c74b2f45c0a9822fca5": [
+        {
+            "sender_identifier": "char4:f6a7d1d68111745581e11c74b2f45c0a9822fca5",
+            "value": 500,
+            "receiver_identifier": "cd_garage",
+            "type": "withdraw",
+            "sender_name": "Sofia Rossi",
+            "reason": "Fahrzeugrückgabegebühr",
+            "receiver_name": "cd_garage",
```

## 2026-12-30 01:21 Uhr
**+9** neu · **~5** geändert · **-12** gelöscht
`+ resources/[selfcode]/rmc_aduty_test/README.md`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_aduty_test/client/main.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_aduty_test/config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_aduty_test/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_aduty_test/server/main.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/client/personalmenu.lua.bak-hornboost-20261230`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/client/vip.lua.bak-hornboost-20261230`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/config.lua.bak-hornboost-20261230`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/vip.lua.bak-hornboost-20261230`
```diff
+ Neue Datei
```
`~ resources/[selfcode]/rmc_core/client/personalmenu.lua`
```diff
+        { id = 'hornboost', label = 'Hornboost', icon = 'gauge', keep = true, locked = vipLocked('hornboost'),
+            desc = owned.hornboost and ('Hupen gibt Schub, %s'):format(owned.hornboost) or 'Hupen gibt Schub',
+            toggle = RmcVip.hornBoostEnabled(), run = RmcVip.toggleHornBoost },
```
`~ resources/[selfcode]/rmc_core/client/vip.lua`
```diff
-    rmc_core – VIP (Client): Haustier, Neon-Show, Feuerwerk
+    rmc_core – VIP (Client): Haustier, Neon-Show, Feuerwerk, Hornboost
+-- ============================================================ Hornboost
+-- Hupen (INPUT_VEH_HORN) gibt einen kurzen Schub. Die Schleife läuft nur, wenn freigeschaltet und eingeschaltet.
+
+local HB = C.HornBoost or {}
+local HB_KVP = 'rmc_vip_hornboost'
+local HB_BLOCKED = HB.BlockedClasses or {}
+local hornBoostOn = GetResourceKvpString(HB_KVP) ~= '0'
+local hornLoop = nil      -- Token der laufenden Schleife
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
+-- Vergeben:  /vip geben [ID] [haustier|neon|feuerwerk|hornboost|alle] [Tage]   ohne Tage = für immer
+    -- F5 → VIP → Hornboost: jedes Hupen (E) gibt dem Auto einen Schub
+    HornBoost = {
+        GainKmh = 70,            -- so viel schneller wird das Auto pro Boost
+        DurationMs = 350,        -- über diese Zeit verteilt (kleiner = ruckartiger)
+        HoldMs = 1500,           -- danach so lange mehr Motorleistung, damit das Tempo bleibt
+        HoldPower = 3.0,         -- 1.0 = normal, Nitro hat 2.2
+        ScreenEffect = true,     -- Turbo-Effekt wie in GTA-Rennen
+        CooldownSeconds = 0,     -- Pause zwischen zwei Boosts, 0 = so oft man will
+        MinSpeedKmh = 10,        -- im Stand und rückwärts passiert nichts
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-29T22:36:07Z","webhooks":{"einreise":{"url":"https://discord.com/api/webhooks/1552971088328392714/***","channelId":"1552971085937381431","webhookId":"1552971088328392714"},"freecam_photo":{"url":"https://discord.com/api/webhooks/1551520460649406564/***","channelId":"1551519788
+{"updatedAt":"2026-12-30T00:12:00Z","webhooks":{"afk":{"webhookId":"1512475306554953789","channelId":"1512475286229356617","url":"https://discord.com/api/webhooks/1512475306554953789/***"},"esx_paycheck":{"webhookId":"1557386357381533816","channelId":"1557386352226598913","url":"https://discord.com
```
`~ resources/[selfcode]/rmc_core/server/vip.lua`
```diff
-    /vip geben [ID] [haustier|neon|feuerwerk|alle] [Tage]    Tage weglassen oder 0 = für immer
-    /vip nehmen [ID] [haustier|neon|feuerwerk|alle]
+    /vip geben [ID] [haustier|neon|feuerwerk|hornboost|alle] [Tage]    Tage weglassen oder 0 = für immer
+    /vip nehmen [ID] [haustier|neon|feuerwerk|hornboost|alle]
-local ORDER = { 'haustier', 'neon', 'feuerwerk' }
+local ORDER = { 'haustier', 'neon', 'feuerwerk', 'hornboost' }
-local USAGE = ('Benutzung: /%s geben [ID] [haustier|neon|feuerwerk|alle] [Tage], /%s nehmen [ID] [Funktion], /%s liste [ID]'):format(COMMAND, COMMAND, COMMAND)
+local USAGE = ('Benutzung: /%s geben [ID] [haustier|neon|feuerwerk|hornboost|alle] [Tage], /%s nehmen [ID] [Funktion], /%s liste [ID]'):format(COMMAND, COMMAND, COMMAND)
```
`− resources/[selfcode]/rmc_funk/client.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_funk/config.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_funk/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_funk/html/app.js`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_funk/html/fonts/barlow-600.woff2`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_funk/html/fonts/barlow-condensed-700.woff2`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_funk/html/index.html`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_funk/html/logo.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_funk/html/style.css`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_funk/items/funk_einbau.png`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_funk/items/items.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_funk/server.lua`
```diff
- Gelöscht
```

## 2026-12-30 00:21 Uhr
**+12** neu · **~4** geändert · **-0** gelöscht
`+ resources/[selfcode]/rmc_funk/client.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/html/app.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/html/fonts/barlow-600.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/html/fonts/barlow-condensed-700.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/html/index.html`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/html/logo.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/html/style.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/items/funk_einbau.png`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/items/items.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_funk/server.lua`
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
-        {
-            "id": 11,
-            "backupTimestamp": 1798152407,
-            "backupFile": "banlist_23_46_24_12_2026.json",
-            "backupDate": "23_46_24_12_2026"
-        },
-        {
-            "id": 11,
-            "backupTimestamp": 1798152532,
-            "backupFile": "banlist_23_48_24_12_2026.json",
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"basicneeds":{"webhookId":"1552971931869777932","url":"https://discord.com/api/webhooks/1552971931869777932/***","channelId":"1417917687723724872"},"clothing_strip":{"webhookId":"1551161592467423353","url":"https://discord.com/api/webhooks/1551161592467423353/***","channelId":"15511615
+{"updatedAt":"2026-12-29T22:36:07Z","webhooks":{"einreise":{"url":"https://discord.com/api/webhooks/1552971088328392714/***","channelId":"1552971085937381431","webhookId":"1552971088328392714"},"freecam_photo":{"url":"https://discord.com/api/webhooks/1551520460649406564/***","channelId":"1551519788
```

## 2026-12-29 21:21 Uhr
**+0** neu · **~3** geändert · **-0** gelöscht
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
+        {
+            "date": "2026/12/29 - 20:42:44",
+            "sender_identifier": "char4:f6a7d1d68111745581e11c74b2f45c0a9822fca5",
+            "type": "withdraw",
+            "receiver_name": "cd_garage",
+            "reason": "Fahrzeugrückgabegebühr",
+            "receiver_identifier": "cd_garage",
+            "sender_name": "Sofia Rossi",
+            "value": 500
+        },
```

## 2026-12-29 20:21 Uhr
**+8** neu · **~9** geändert · **-0** gelöscht
`+ resources/[selfcode]/rmc_core/client/owner_panel.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/config.lua.bak-owner-20261229`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/fxmanifest.lua.bak-owner-20261229`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/index.html.bak-owner-20261229`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/ownerpanel.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/ownerpanel.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/owner_panel.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/webhook_links.lua.bak-pawn-20261229`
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
`~ resources/[jaksam_scripte]/drugs_creator/current_config.json`
```diff
-{"client":{"heightToSell":600,"sellUseWholeOcean":{"plane":true,"boat":true},"alarmPoliceInBoat":true,"narcosBlip":{"color":1,"sprite":480,"name":"Narcos","scale":1},"sellArea":{"plane":{"radius":5,"coords":{"z":39.51,"x":1602.84,"y":3207.02}},"boat":{"radius":1,"coords":{"z":39.51,"x":1602.84,"y":
+{"server":{"canNPCAttackPlayer":true,"npcSellingMinimumPolice":2,"minNPCSellQuantity":2,"narcosSellingMinimumPolice":0,"drugsEffects":{"apexin":{"intensityContribution":0,"maxPuffs":0,"timeline":[{"params":{"multiplier":1.3},"start":0,"type":"sprint_speed","id":"tlmsxdu6zw1","duration":30},{"params
```
`~ resources/[jaksam_scripte]/robberies_creator/current_config.json`
```diff
-{"shared":{"modules":{"textui":"ox_lib","dispatch":"codesign","progressbar":"ox_lib","logs":"jaksam"},"isNpcMuggingEnabled":true,"secondsToMug":45,"locale":"de"},"server":{"specificWebhooks":[],"maxMinutesDifferenceForCargoRobberies":10,"drill":{"requiredForCargoRobbery":true,"loseOnUse":true,"name
+{"server":{"canReceiveMultipleTimesTheSameItem":true,"gasMask":{"loseOnUse":true,"duration":120,"name":"gas_mask"},"canAlwaysCarryItem":false,"maxMinutesDifferenceForCargoRobberies":10,"globalMinutesTimeout":0,"svNpcMugging":{"minimumPolice":2,"minutesAfterAutomaticallyRunAway":15,"maximumObjectsAm
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
+-- NPC-Ankauf und Fraktions-Lager. Eigener Webhook (nicht Config.Webhook), URL in server/webhook_links.lua.
-        Url    = 'https://discord.com/api/webhooks/1512466608293941378/***',
+        Url    = '',  -- URL serverseitig in server/webhook_links.lua (Key: pawn)
+
+-- ====== OWNER-BEREICH ======
+-- /owner: Spielerinfos, Kick und Bann (Server und Discord), Timeout, Rollen, Bannlisten, Protokoll.
+-- Token und GuildId kommen aus server/discord_config.lua. Der Bot braucht dafür auf Discord die Rechte
+-- „Mitglieder kicken“, „Mitglieder bannen“, „Mitglieder im Timeout“ und „Rollen verwalten“,
+-- und seine Rolle muss über den Rollen der Spieler stehen.
+Config.OwnerPanel = {
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"marriage":{"webhookId":"1467556382038429901","url":"https://discord.com/api/webhooks/1467556382038429901/***","channelId":"1467556343492640830"},"frak":{"webhookId":"1552971096847028264","url":"https://discord.com/api/webhooks/1552971096847028264/***
+{"webhooks":{"basicneeds":{"webhookId":"1552971931869777932","url":"https://discord.com/api/webhooks/1552971931869777932/***","channelId":"1417917687723724872"},"clothing_strip":{"webhookId":"1551161592467423353","url":"https://discord.com/api/webhooks/1551161592467423353/***","channelId":"15511615
```
`~ resources/[selfcode]/rmc_core/fxmanifest.lua`
```diff
+    'html/photo/ownerpanel.js',
+    'html/photo/ownerpanel.css',
```
`~ resources/[selfcode]/rmc_core/html/photo/index.html`
```diff
+    <link rel="stylesheet" href="ownerpanel.css" />
+    <script src="ownerpanel.js"></script>
```
`~ resources/[selfcode]/rmc_core/server/webhook_links.lua`
```diff
+    pawn           = 'https://discord.com/api/webhooks/1512466608293941378/***',
+
+    if Config.Pawn then
+        ensureTable(Config.Pawn, 'Webhook').Url = Links.pawn or ''
+    end
```

## 2026-12-29 19:21 Uhr
**+0** neu · **~3** geändert · **-0** gelöscht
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
-    "char1:dcdd8750773c33c2ce3ff658853fe0c909367dba": [
-        {
-            "sender_identifier": "char1:dcdd8750773c33c2ce3ff658853fe0c909367dba",
-            "receiver_name": "cd_garage",
-            "type": "withdraw",
-            "sender_name": "Jayden Anderson",
-            "date": "2026/09/25 - 21:55:44",
-            "receiver_identifier": "cd_garage",
-            "value": 500,
-            "reason": "Fahrzeugrückgabegebühr"
```

## 2026-12-29 18:20 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-29T09:00:56Z","webhooks":{"clothing_strip":{"channelId":"1551161585614061618","url":"https://discord.com/api/webhooks/1551161592467423353/***","webhookId":"1551161592467423353"},"esx_useractions":{"channelId":"1557386339866120252","url":"https://discord.com/api/webhooks/155738
+{"categoryId":"1551161549018759170","webhooks":{"marriage":{"webhookId":"1467556382038429901","url":"https://discord.com/api/webhooks/1467556382038429901/***","channelId":"1467556343492640830"},"frak":{"webhookId":"1552971096847028264","url":"https://discord.com/api/webhooks/1552971096847028264/***
```

## 2026-12-29 15:21 Uhr
**+2** neu · **~14** geändert · **-0** gelöscht
`+ resources/[selfcode]/rmc_autopilot_taxi/ui/assets/manrope-LICENSE.txt`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_autopilot_taxi/ui/assets/manrope.woff2`
```diff
+ Neue Datei
```
`~ resources/[selfcode]/flurfunk/README.md`
```diff
+## Nachrichten aus anderen Resources
+
+Andere Resources können serverseitig in einen Kanal schreiben, auf den der Empfänger nicht antworten kann:
+
+```lua
+exports.flurfunk:sendChannelMessage(phoneNumber, {
+    channel = "autopilot",          -- feste ID, max. 19 Zeichen (a-z, 0-9, _ und -)
+    name = "AutoPilot",
+    text = "Danke für deine Fahrt!",
+    avatar = "https://…",           -- optional
```
`~ resources/[selfcode]/flurfunk/client/client.lua`
```diff
-            local body = message.type == "text" and message.content or texts[message.type]
+            local body = info.preview or message.type == "text" and message.content or texts[message.type]
```
`~ resources/[selfcode]/flurfunk/server/server.lua`
```diff
+    if chat.type == "channel" then return nil, "readOnly" end
+
+-- Kanäle ----------------------------------------------------------------------------
+
+---Nachricht eines Dienstes (Taxi, Bank, ...) an eine Nummer. Der Empfänger kann nicht antworten.
+---Nur serverseitig: exports.flurfunk:sendChannelMessage(number, { channel, name, text, avatar?, preview? })
+---@param number string
+---@param data { channel: string, name: string, text: string, avatar?: string, preview?: string }
+---@return boolean ok
+exports("sendChannelMessage", function(number, data)
```
`~ resources/[selfcode]/flurfunk/ui/dev.js`
```diff
-        5: [message(5, '5550133', 'text', 'Streife 2 übernimmt Vinewood.', 300)]
+        5: [message(5, '5550133', 'text', 'Streife 2 übernimmt Vinewood.', 300)],
+        6: [message(6, '@autopilot', 'text', 'Danke für deine Fahrt, Alex!\n\n📍 Von: Vespucci Blvd\n🏁 Nach: Legion Square\n💳 Preis: $184 (Bank)\n👤 Begleitet von: Omar Haddad\n⭐ Deine Bewertung: ★★★★★', 120)]
-        { id: 5, type: 'group', work: true, name: 'LSPD', description: 'Interner Chat des Los Santos Police Department', role: 'admin', pinned: false, muted: false, unread: 1, createdAt: now, members: [member(ME, 'admin'), member('5550133'), member('5550144')] }
+        { id: 5, type: 'group', work: true, name: 'LSPD', description: 'Interner Chat des Los Santos Police Department', role: 'admin', pinned: false, muted: false, unread: 1, createdAt: now, members: [member(ME, 'admin'), member('5550133'), member('5550144')] },
+        { id: 6, type: 'channel', name: 'AutoPilot', role: 'member', description: '', pinned: false, muted: false, unread: 1, createdAt: now, members: [member(ME)] }
```
`~ resources/[selfcode]/flurfunk/ui/locales.js`
```diff
-        search: 'Suchen', all: 'Alle', unread: 'Ungelesen', groups: 'Gruppen', work: 'Arbeit', workGroup: 'Arbeitsgruppe', workHint: 'Mitglied wird man automatisch über den Job.',
+        search: 'Suchen', all: 'Alle', unread: 'Ungelesen', groups: 'Gruppen', work: 'Arbeit', workGroup: 'Arbeitsgruppe', channel: 'Offizieller Kanal', channelInfo: 'Über diesen Kanal bekommst du automatische Nachrichten.', readOnly: 'Auf diesen Kanal kannst du nicht antworten.', workHint: 'Mitgl
-            notMember: 'Diese Person oder du ist nicht mehr in diesem Chat.', notAdmin: 'Das dürfen nur Admins.', nameMissing: 'Gib einen Namen ein.', noMembers: 'Wähle mindestens eine Person aus, die du hinzufügen kannst.', groupFull: 'Die Gruppe ist voll.',
+            notMember: 'Diese Person oder du ist nicht mehr in diesem Chat.', notAdmin: 'Das dürfen nur Admins.', readOnly: 'Auf diesen Kanal kannst du nicht antworten.', nameMissing: 'Gib einen Namen ein.', noMembers: 'Wähle mindestens eine Person aus, die du hinzufügen kannst.', groupFull: 'Di
-        search: 'Search', all: 'All', unread: 'Unread', groups: 'Groups', work: 'Work', workGroup: 'Work group', workHint: 'Membership follows your job automatically.',
+        search: 'Search', all: 'All', unread: 'Unread', groups: 'Groups', work: 'Work', workGroup: 'Work group', channel: 'Official channel', channelInfo: 'This channel sends you automatic messages.', readOnly: 'You cannot reply to this channel.', workHint: 'Membership follows your job automaticall
-            notMember: 'This person or you are no longer in this chat.', notAdmin: 'Only admins can do that.', nameMissing: 'Enter a name.', noMembers: 'Choose at least one person you can add.', groupFull: 'The group is full.',
+            notMember: 'This person or you are no longer in this chat.', notAdmin: 'Only admins can do that.', readOnly: 'You cannot reply to this channel.', nameMissing: 'Enter a name.', noMembers: 'Choose at least one person you can add.', groupFull: 'The group is full.',
```
`~ resources/[selfcode]/flurfunk/ui/script.js`
```diff
-    const titleOf = (chat) => (chat.type === 'group' ? chat.name : nameOf(peerOf(chat)));
+    const titleOf = (chat) => (chat.type === 'direct' ? nameOf(peerOf(chat)) : chat.name);
-    const chatAvatar = (chat, size) => (chat.type === 'group' ? avatar({ key: 'g' + chat.id, name: chat.name, src: chat.avatar, group: true, work: chat.work }, size) : personAvatar(peerOf(chat), size));
+    const chatAvatar = (chat, size) => (chat.type === 'direct' ? personAvatar(peerOf(chat), size) : avatar({ key: 'g' + chat.id, name: chat.name, src: chat.avatar, group: true, work: chat.work }, size));
-            const status = typing || (group ? current.members.map((member) => nameOf(member.number)).join(', ')
+            const status = current.type === 'channel' ? T.channel : typing || (group ? current.members.map((member) => nameOf(member.number)).join(', ')
-            actions.replaceChildren(...(group ? [] : [iconButton('phone', T.call, () => createCall({ number: peerOf(current) }))]));
+            actions.replaceChildren(...(current.type !== 'direct' ? [] : [iconButton('phone', T.call, () => createCall({ number: peerOf(current) }))]));
-            if (closed || !current || current.type === 'group' || !state.visible) return;
+            if (closed || !current || current.type !== 'direct' || !state.visible) return;
```
`~ resources/[selfcode]/rmc_autopilot_taxi/README.md`
```diff
+- Optional: `flurfunk` für die Quittung nach der Fahrt (Nur-Lese-Kanal, `Config.Receipt`)
+
+8. Fahrt einmalig mit 1 bis 5 Sternen bewerten. Danach kommt die Quittung mit Strecke, Preis, Begleitung und Sternen in Flurfunk. Ohne Bewertung wird sie nach `Config.Receipt.autoSend` Sekunden ohne Sterne verschickt.
+
+## Fahr-KI
+- Bremst sanft vor Ziel, Kurven und Kreuzungen und sofort vor Autos, Fußgängern und Querverkehr.
+- Hält am rechten Fahrbahnrand mit Warnblinker und kommt nach, wenn der Fahrgast vor dem Einsteigen weiterläuft.
+- Steht etwas im Weg: warten (`blockPatience`), hupen, zurücksetzen, neu ansetzen. Umgesetzt wird erst beim dritten Mal.
```
`~ resources/[selfcode]/rmc_autopilot_taxi/client/app.lua`
```diff
-        ride = BuildTaxiPayload()
+        ride = BuildTaxiPayload(),
+        receipt = serverCallback('rmc_taxi:getReceipt')
+RegisterNUICallback('getReceipt', function(_, cb)
+    cb(serverCallback('rmc_taxi:getReceipt') or false)
+end)
+
+-- Ohne stars wird die Fahrt ohne Bewertung abgeschlossen
+RegisterNUICallback('rate', function(data, cb)
+    local ok, err = serverCallback('rmc_taxi:rate', type(data) == 'table' and data.stars or nil)
```
`~ resources/[selfcode]/rmc_autopilot_taxi/client/taxi.lua`
```diff
+-- Haltepunkt am rechten Fahrbahnrand, aus Fahrtrichtung `from` gesehen. Ohne Treffer: Fahrbahnmitte.
+local function curbPoint(coords, from)
+    local found, node, heading = GetClosestVehicleNodeWithHeading(coords.x, coords.y, coords.z, NODE_ROAD, 3.0, 0)
+    if not found then return roadNode(coords) end
+    if not Config.Drive.curbside then return node end
+
+    local rad = math.rad(heading)
+    if -math.sin(rad) * (node.x - from.x) + math.cos(rad) * (node.y - from.y) < 0.0 then
+        heading = (heading + 180.0) % 360.0 -- wir kommen aus der anderen Richtung
+        rad = math.rad(heading)
```
`~ resources/[selfcode]/rmc_autopilot_taxi/config.lua`
```diff
+-- ==============================
+--  Fahrtbegleitung + Quittung
+-- ==============================
+-- Jede Fahrt wird aus der Leitstelle von einer dieser Personen begleitet (Vorname Nachname)
+Config.Attendants = {
+    'Youssef Al-Masri',
+    'Omar Haddad',
+    'Karim Nassar',
+    'Layla Mansour',
+    'Samir Khalil',
```
`~ resources/[selfcode]/rmc_autopilot_taxi/server/main.lua`
```diff
+-- rides[src] = { price, account, attendant, state = 'booked'|'riding', plate, netId, driverNetId, label, coords, shares }
+-- receipts[src] = abgeschlossene Fahrt, die noch nicht bewertet wurde. Genau eine Bewertung pro Fahrt.
+local receipts = {}
+local lastAttendant = {}
+-- ==============================
+--  Quittung + Bewertung
+-- ==============================
+
+local ACCOUNT_LABELS = { bank = 'Bank', money = 'Bar', black_money = 'Schwarzgeld' }
+
```
`~ resources/[selfcode]/rmc_autopilot_taxi/ui/app.js`
```diff
+// Was der Autopilot gerade tut (payload.assist)
+const ASSIST = {
+    pedestrian: 'Bremst für Fußgänger',
+    crossing: 'Lässt Querverkehr vor',
+    traffic: 'Hält Abstand zum Verkehr',
+    blocked: 'Fahrbahn blockiert',
+    light: 'Wartet an der Ampel',
+    junction: 'Kreuzung voraus',
+    curve: 'Kurve voraus',
+    arriving: 'Gleich am Ziel'
```
`~ resources/[selfcode]/rmc_autopilot_taxi/ui/index.html`
```diff
-        <link rel="preconnect" href="https://fonts.googleapis.com" />
-        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
-        <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Manrope:wght@500;700;800&display=swap" rel="stylesheet" />
-        <div class="app" id="app" data-view="welcome">
-            <div class="bg-glow"></div>
-            <div class="bg-grain"></div>
+        <svg width="0" height="0" style="position: absolute" aria-hidden="true">
+            <symbol id="i-back" viewBox="0 0 24 24"><path d="M15 5l-7 7 7 7" /></symbol>
+            <symbol id="i-next" viewBox="0 0 24 24"><path d="M5 12h14M13 6l6 6-6 6" /></symbol>
+            <symbol id="i-refresh" viewBox="0 0 24 24"><path d="M20 12a8 8 0 11-2.300-5.600M20 4v5h-5" /></symbol>
```
`~ resources/[selfcode]/rmc_autopilot_taxi/ui/style.css`
```diff
-* {
-    margin: 0;
-    padding: 0;
-    box-sizing: border-box;
-    -webkit-tap-highlight-color: transparent;
-}
+@font-face { font-family: 'Manrope'; src: url('assets/manrope.woff2') format('woff2'); font-weight: 200 800; }
-html,
-body {
-    width: 100%;
```

## 2026-12-29 14:21 Uhr
**+2** neu · **~10** geändert · **-0** gelöscht
`+ resources/[selfcode]/flurfunk/ui/recorder.html`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/ui/recorder.js`
```diff
+ Neue Datei
```
`~ resources/[selfcode]/flurfunk/README.md`
```diff
-- **`Config.AllowedMediaHosts` ausfüllen.** Ist die Liste leer, sind Bilder von jeder https-Adresse erlaubt. Ein Cheater könnte dann Links zu seinem eigenen Server verschicken und IP-Adressen von Mitspielern sammeln. Trag den Upload-Anbieter aus deiner LB-Phone-Config und den GIF-Anbieter ein.
+- **`Config.AllowedMediaHosts` ausfüllen.** Ist die Liste leer, sind Bilder von jeder https-Adresse erlaubt. Gruppenbilder lassen sich per URL setzen, und Cheater können beliebige Links verschicken. So könnte jemand auf seinen eigenen Server verlinken und IP-Adressen von Mitspielern sammeln. Tra
+- **Mikrofon:** Bei der ersten Sprachnachricht fragt FiveM jeden Spieler einmal pro Server, ob `flurfunk` das Mikrofon nutzen darf. Mit F8 öffnen und auf „Allow“ klicken.
+- **Arbeitsgruppen:** Jobnamen und Ränge in `Config.WorkGroups` mit deiner Tabelle `jobs`/`job_grades` abgleichen.
+## Arbeitsgruppen
+
+LSPD (`police`) und LSMD (`ambulance`) sind voreingestellt, weitere Jobs trägst du in `Config.WorkGroups` ein. Die Mitglieder folgen dem ESX-Job: Wer eingestellt wird, ist sofort drin, wer den Job verliert, sofort raus. War jemand beim Jobverlust offline, gilt das ab dem nächsten Login. Neue Mitg
+
+| `ui/recorder.js` | Sprachaufnahme im eigenen NUI-Fenster, weil LB Phone das Mikrofon nicht an Apps weitergibt |
```
`~ resources/[selfcode]/flurfunk/client/client.lua`
```diff
-    de = { image = "📷 Foto", video = "🎬 Video", gif = "GIF", voice = "🎤 Sprachnachricht", location = "📍 Standort", added = "%s hat dich zur Gruppe hinzugefügt" },
-    en = { image = "📷 Photo", video = "🎬 Video", gif = "GIF", voice = "🎤 Voice message", location = "📍 Location", added = "%s added you to the group" }
+    de = { image = "📷 Foto", video = "🎬 Video", gif = "GIF", voice = "🎤 Sprachnachricht", location = "📍 Standort", added = "%s hat dich zur Gruppe hinzugefügt", work = "Du bist jetzt in dieser Arbeitsgruppe" },
+    en = { image = "📷 Photo", video = "🎬 Video", gif = "GIF", voice = "🎤 Voice message", location = "📍 Location", added = "%s added you to the group", work = "You are now in this work group" }
-        notify(data.group, texts.added:format(data.by), data.avatar)
+        notify(data.group, data.by and texts.added:format(data.by) or texts.work, data.avatar)
```
`~ resources/[selfcode]/flurfunk/config.lua`
```diff
+-- Arbeitsgruppen --------------------------------------------------------------
+-- Wer einen der Jobs hat, ist automatisch Mitglied und fliegt beim Jobwechsel
+-- wieder raus. Niemand kann von Hand hinzugefügt oder entfernt werden.
+--   id          eindeutig, nach dem Livegang nicht mehr ändern (max. 40 Zeichen)
+--   name        Anzeigename (max. 40 Zeichen)
+--   jobs        ESX-Jobnamen, auch Off-Duty-Jobs. Fehlt der Off-Duty-Job hier,
+--               verlässt man die Gruppe bei jedem Dienstende.
+--   adminGrades ESX-Rangnamen (grade_name), die Bild und Beschreibung ändern
+--               und fremde Nachrichten löschen dürfen
+Config.WorkGroups = {
```
`~ resources/[selfcode]/flurfunk/fxmanifest.lua`
```diff
-ui_page "ui/index.html"
+-- Unsichtbares Fenster nur für Sprachaufnahmen. Die App selbst lädt LB Phone aus ui/index.html.
+ui_page "ui/recorder.html"
```
`~ resources/[selfcode]/flurfunk/server/bridge.lua`
```diff
-function Bridge.GetCharacterName(src)
+local function getPlayer(src)
-    local xPlayer = ESX and ESX.GetPlayerFromId(src)
+    return ESX and ESX.GetPlayerFromId(src)
+end
+
+---Charaktername aus ESX, dient als erster Profilname
+---@param src number
+---@return string?
+function Bridge.GetCharacterName(src)
```
`~ resources/[selfcode]/flurfunk/server/server.lua`
```diff
+-- Arbeitsgruppen sind normale Gruppen mit festem direct_key, z. B. "job:police"
+local workGroups = {} -- [direct_key] = { chatId, jobs, adminGrades }
+
+-- Arbeitsgruppen ------------------------------------------------------------------
+
+local function toSet(list)
+    local set = {}
+    for _, value in ipairs(list or {}) do set[value] = true end
+    return set
+end
```
`~ resources/[selfcode]/flurfunk/ui/dev.js`
```diff
+    document.head.append(Object.assign(document.createElement('script'), { src: 'recorder.js' }));
-        4: [message(4, '5550133', 'text', 'Danke dir!', 86400 * 3)]
+        4: [message(4, '5550133', 'text', 'Danke dir!', 86400 * 3)],
+        5: [message(5, '5550133', 'text', 'Streife 2 übernimmt Vinewood.', 300)]
-        { id: 4, type: 'direct', role: 'member', description: '', pinned: false, muted: false, unread: 0, createdAt: now, members: [member(ME), member('5550133')] }
+        { id: 4, type: 'direct', role: 'member', description: '', pinned: false, muted: false, unread: 0, createdAt: now, members: [member(ME), member('5550133')] },
+        { id: 5, type: 'group', work: true, name: 'LSPD', description: 'Interner Chat des Los Santos Police Department', role: 'admin', pinned: false, muted: false, unread: 1, createdAt: now, members: [member(ME, 'admin'), member('5550133'), member('5550144')] }
-        updateGroup({ chatId, name, description }) { Object.assign(chat(chatId), { name, description }); return true; },
+        updateGroup({ chatId, name, description, avatar }) { Object.assign(chat(chatId), { name, description, avatar: avatar ?? chat(chatId).avatar }); return true; },
```
`~ resources/[selfcode]/flurfunk/ui/locales.js`
```diff
-        search: 'Suchen', all: 'Alle', unread: 'Ungelesen', groups: 'Gruppen',
+        search: 'Suchen', all: 'Alle', unread: 'Ungelesen', groups: 'Gruppen', work: 'Arbeit', workGroup: 'Arbeitsgruppe', workHint: 'Mitglied wird man automatisch über den Job.',
-        profile: 'Profil', name: 'Name', about: 'Info', aboutHint: 'Was gibt’s Neues?', yourNumber: 'Deine Nummer', save: 'Speichern', saved: 'Gespeichert', cancel: 'Abbrechen', changePhoto: 'Foto ändern', removePhoto: 'Foto entfernen',
-        recording: 'Aufnahme läuft', sending: 'Wird gesendet …', back: 'Zurück', send: 'Senden', attach: 'Anhängen', more: 'Mehr', close: 'Schließen', play: 'Abspielen', retry: 'Erneut versuchen', loadFailed: 'Flurfunk konnte nicht laden',
+        profile: 'Profil', name: 'Name', about: 'Info', aboutHint: 'Was gibt’s Neues?', yourNumber: 'Deine Nummer', save: 'Speichern', saved: 'Gespeichert', cancel: 'Abbrechen', changePhoto: 'Foto ändern', removePhoto: 'Foto entfernen', imageUrl: 'Bild per URL', apply: 'Übernehmen',
+        recording: 'Aufnahme läuft', micPrompt: 'Drück F8 und erlaube das Mikrofon.', sending: 'Wird gesendet …', back: 'Zurück', send: 'Senden', attach: 'Anhängen', more: 'Mehr', close: 'Schließen', play: 'Abspielen', retry: 'Erneut versuchen', loadFailed: 'Flurfunk konnte nicht laden',
-            badLink: 'Medien aus dieser Quelle sind nicht erlaubt.', tooFast: 'Nicht so schnell. Warte ein paar Sekunden.', blocked: 'Du kannst dieser Person nicht schreiben.', youBlocked: 'Hebe zuerst die Blockierung auf.', empty: 'Die Nachricht ist leer.',
-            mic: 'Kein Zugriff auf das Mikrofon.', upload: 'Die Aufnahme konnte nicht hochgeladen werden.', kicked: 'Du bist nicht mehr in dieser Gruppe.'
+            badLink: 'Medien aus dieser Quelle sind nicht erlaubt.', badUrl: 'Der Link muss mit https:// beginnen.', noImage: 'Unter diesem Link wurde kein Bild gefunden.', tooFast: 'Nicht so schnell. Warte ein paar Sekunden.', blocked: 'Du kannst dieser Person nicht schreiben.', youBlocked: 'Hebe 
+            mic: 'Kein Zugriff auf das Mikrofon. Erlaube es in der FiveM-Abfrage.', micMissing: 'Kein Mikrofon gefunden.', workGroup: 'Mitglieder dieser Gruppe bestimmt der Job.', upload: 'Die Aufnahme konnte nicht hochgeladen werden.', kicked: 'Du bist nicht mehr in dieser Gruppe.'
```
`~ resources/[selfcode]/flurfunk/ui/script.js`
```diff
+        link: '<path d="M10 14a4 4 0 0 0 6 .5l3-3a4.200 4.200 0 0 0-6-6l-1.500 1.500M14 10a4 4 0 0 0-6-.5l-3 3a4.200 4.200 0 0 0 6 6l1.500-1.500"/>',
-        const label = /^[+\d]/.test(entry.name) ? '#' : initials.join('').toUpperCase();
+        const label = entry.work ? [...words[0]].slice(0, 4).join('') : /^[+\d]/.test(entry.name) ? '#' : initials.join('').toUpperCase();
-        return h('div.avatar', { class: `${size} ${entry.group ? 'group' : ''}`, style: `background:${COLORS[hash(entry.key) % COLORS.length]}` }, label, image);
+        return h('div.avatar', { class: `${size} ${entry.group ? 'group' : ''} ${entry.work ? 'work' : ''}`, style: `background:${COLORS[hash(entry.key) % COLORS.length]}` }, label, image);
-    const chatAvatar = (chat, size) => (chat.type === 'group' ? avatar({ key: 'g' + chat.id, name: chat.name, src: chat.avatar, group: true }, size) : personAvatar(peerOf(chat), size));
+    const chatAvatar = (chat, size) => (chat.type === 'group' ? avatar({ key: 'g' + chat.id, name: chat.name, src: chat.avatar, group: true, work: chat.work }, size) : personAvatar(peerOf(chat), size));
-            chips.replaceChildren(...['all', 'unread', 'groups'].map((key) =>
+            const hasWork = state.chats.some((chat) => chat.work);
+            if (!hasWork && state.filter === 'work') state.filter = 'all';
```
`~ resources/[selfcode]/flurfunk/ui/styles.css`
```diff
+.note { padding: 0 1.1rem .5rem; font-size: .86rem; color: var(--muted); }
+.avatar.work { font-size: .92rem; }
+.avatar.s.work { font-size: .7rem; }
+.avatar.l.work { font-size: 1.9rem; }
```

## 2026-12-29 13:21 Uhr
**+17** neu · **~3** geändert · **-41** gelöscht
`+ resources/[selfcode]/flurfunk/README.md`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/client/client.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/fxmanifest.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/install.sql`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/server/bridge.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/server/server.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/ui/assets/figtree-LICENSE.txt`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/ui/assets/figtree.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/ui/assets/icon.svg`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/ui/assets/screenshot-dark.png`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/ui/assets/screenshot-light.png`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/ui/dev.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/ui/index.html`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/ui/locales.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/ui/script.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/flurfunk/ui/styles.css`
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
`~ resources/[okok]/okokBanking/transactions.json`
```diff
-    "char4:dcdd8750773c33c2ce3ff658853fe0c909367dba": [
+    "char1:dcdd8750773c33c2ce3ff658853fe0c909367dba": [
-            "reason": "Fahrzeugrückgabegebühr",
-            "value": 500,
-            "sender_identifier": "char4:dcdd8750773c33c2ce3ff658853fe0c909367dba",
-            "type": "withdraw",
+            "sender_identifier": "char1:dcdd8750773c33c2ce3ff658853fe0c909367dba",
-            "date": "2026/10/18 - 18:10:21",
-            "sender_name": "Dr. Vincent Fischer",
-            "receiver_identifier": "cd_garage"
```
`− rmc_boom/Config.lua`
```diff
- Gelöscht
```
`− rmc_boom/client/Modules/Functions.lua`
```diff
- Gelöscht
```
`− rmc_boom/client/client.lua`
```diff
- Gelöscht
```
`− rmc_boom/client/client_edit.lua`
```diff
- Gelöscht
```
`− rmc_boom/fxmanifest.lua`
```diff
- Gelöscht
```
`− rmc_boom/server/Modules/Functions.lua`
```diff
- Gelöscht
```
`− rmc_boom/server/server.lua`
```diff
- Gelöscht
```
`− rmc_boom/server/server_edit.lua`
```diff
- Gelöscht
```
`− rmc_boom/web/.gitignore`
```diff
- Gelöscht
```
`− rmc_boom/web/build/assets/index.24025d92.js`
```diff
- Gelöscht
```
`− rmc_boom/web/build/assets/index.2eb3bfef.css`
```diff
- Gelöscht
```
`− rmc_boom/web/build/index.html`
```diff
- Gelöscht
```
`− rmc_boom/web/index.html`
```diff
- Gelöscht
```
`− rmc_boom/web/package-lock.json`
```diff
- Gelöscht
```
`− rmc_boom/web/package.json`
```diff
- Gelöscht
```
`− rmc_boom/web/src/App.css`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/App.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Common/Cover.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Common/Cover.tsx.bak-playlistfix`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Main/DisplayPlaylist/DisplayPlaylist.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Main/DisplayPlaylist/DisplayPlaylist.tsx.bak-playlistfix`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Main/DisplayPlaylist/PlaylistMenu/AddModal/AddModal.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Main/DisplayPlaylist/PlaylistMenu/PlaylistMenu.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Main/Library/Library.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Main/Library/LibraryMenu/LibraryMenu.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Main/Library/LibraryMenu/ModalAddPlaylist/ModalAddPlaylist.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Main/Library/LibraryMenu/ModalImportPlaylist/ModalImportPlaylist.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Main/Main.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Main/Main.tsx.bak-playlistfix`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Navbar/Navbar.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/components/Repros/Repros.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/hooks/useNuiEvent.ts`
```diff
- Gelöscht
```
`− rmc_boom/web/src/main.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/providers/VisibilityProvider.tsx`
```diff
- Gelöscht
```
`− rmc_boom/web/src/utils/debugData.ts`
```diff
- Gelöscht
```
`− rmc_boom/web/src/utils/fetchNui.ts`
```diff
- Gelöscht
```
`− rmc_boom/web/src/utils/misc.ts`
```diff
- Gelöscht
```
`− rmc_boom/web/src/vite-env.d.ts`
```diff
- Gelöscht
```
`− rmc_boom/web/tsconfig.json`
```diff
- Gelöscht
```
`− rmc_boom/web/tsconfig.node.json`
```diff
- Gelöscht
```
`− rmc_boom/web/vite.config.ts`
```diff
- Gelöscht
```

## 2026-12-29 12:21 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```

## 2026-12-29 10:20 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-29T01:09:20Z","webhooks":{"esx_jobs":{"webhookId":"1557386364578955274","url":"https://discord.com/api/webhooks/1557386364578955274/***","channelId":"1557386361172918374"},"joinleave":{"webhookId":"1570427416076091415","url":"https://discord.com/api/webhooks/157042741607609141
+{"updatedAt":"2026-12-29T09:00:56Z","webhooks":{"clothing_strip":{"channelId":"1551161585614061618","url":"https://discord.com/api/webhooks/1551161592467423353/***","webhookId":"1551161592467423353"},"esx_useractions":{"channelId":"1557386339866120252","url":"https://discord.com/api/webhooks/155738
```

## 2026-12-29 03:21 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```

## 2026-12-29 02:21 Uhr
**+0** neu · **~21** geändert · **-11** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[manuell_start]/ox_inventory/client.lua`
```diff
-			if entityType == 3 then
+			if not shared.target and entityType == 3 then
```
`~ resources/[manuell_start]/ox_inventory/init.lua`
```diff
+-- No we're not going to support qtarget any longer.
+if shared.target and GetResourceState('ox_target') ~= 'started' then
+    shared.target = false
+    warn('ox_target is not loaded - it should start before ox_inventory')
+end
+
```
`~ resources/[manuell_start]/ox_inventory/modules/crafting/client.lua`
```diff
-local Target = require 'modules.rmc.client'
-    				Target:addBoxZone(zone)
+    				exports.ox_target:addBoxZone(zone)
```
`~ resources/[manuell_start]/ox_inventory/modules/inventory/client.lua`
```diff
-local Target = require 'modules.rmc.client'
-Target:addModel(Inventory.Dumpsters, {
-    icon = 'fas fa-dumpster',
-    label = locale('search_dumpster'),
-    onSelect = function(data) return Inventory.OpenDumpster(data.entity) end,
-    distance = 2
-})
-
-    Target:addGlobalVehicle({
+    exports.ox_target:addModel(Inventory.Dumpsters, {
```
`~ resources/[manuell_start]/ox_inventory/modules/rmc/client.lua`
```diff
-    Oberfläche von rmc_core statt ox_target und ox_lib
+    Oberfläche von rmc_core für die Shops und Menüs
-    - ox_target:                    Schild im Raum mit Taste E
+    - Shops:                        Schild im Raum mit Taste E
+      (Automaten, Mülltonnen, Kofferraum, Spinde, Werkbänke und geworfene Items bleiben bei ox_target)
+-- Schilder im Raum für Shops
-local models = {}  -- [name] = { hashes, options, live = { [Objekt] = id } }
-local globals = {} -- Einträge für Fahrzeuge
-function Target:removeModel(_, name)
-    local entry = models[name]
```
`~ resources/[manuell_start]/ox_inventory/modules/shops/client.lua`
```diff
-	shop.model = shopData.model -- Automaten gehen immer, auch ohne inventory:target
+	shop.model = shopData.model -- Automaten laufen über ox_target
-		if shop.model then
+		if shop.model and GetResourceState('ox_target') == 'started' then
-			Target:removeModel(shop.model, shop.name)
-			Target:addModel(shop.model, {
+			exports.ox_target:removeModel(shop.model, shop.name)
+			exports.ox_target:addModel(shop.model, {
-                            }),
+                            }, Target),
```
`~ resources/[manuell_start]/ox_inventory/modules/throw/client.lua`
```diff
-    - Geworfene Items liegen 10 Minuten und werden mit E am Schild aufgehoben
+    - Geworfene Items liegen 10 Minuten und können per ox_target aufgehoben werden
-local Target = require 'modules.rmc.client'
+local useTarget = GetResourceState('ox_target') == 'started'
-    if not entry.entity then return end
+    if not entry.entity or not useTarget then return end
-    Target:addLocalEntity(entry.entity, {
+    exports.ox_target:addLocalEntity(entry.entity, {
-        Target:removeLocalEntity(entry.entity)
+        if useTarget then exports.ox_target:removeLocalEntity(entry.entity) end
```
`~ resources/[manuell_start]/ox_inventory/modules/utils/client.lua`
```diff
-local Target = require 'modules.rmc.client'
+-- Replace ox_inventory notify with ox_lib (backwards compatibility)
+---@param target? table anderer Anbieter statt ox_target (Shops: modules/rmc/client.lua)
-function Utils.CreateBoxZone(data, options)
+function Utils.CreateBoxZone(data, options, target)
-    return Target:addBoxZone(data)
+    return (target or exports.ox_target):addBoxZone(data)
```
`~ resources/[prsim]/prism_loadingscreen/web/dist/music.mp3`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_charsystem/client/execution.lua`
```diff
-    CharCreator.stopMusic()
```
`~ resources/[selfcode]/rmc_charsystem/client/main.lua`
```diff
-            music = Config.Music,
-local function stopMusic()
-    SendNUIMessage({ action = 'stopMusic' })
-end
-CharCreator.stopMusic = stopMusic
-
-    stopMusic()
-        stopMusic()
```
`~ resources/[selfcode]/rmc_charsystem/config.lua`
```diff
-Config.Music = {
-    volume = 0.3,                -- start volume 0.0 - 1.0 (the player remembers the last setting)
-    shuffle = false,
-    tracks = {
-        { title = 'Chill Musik', artist = 'RMC', file = 'music/music.mp3' },
-    },
-}
-
```
`~ resources/[selfcode]/rmc_charsystem/fxmanifest.lua`
```diff
-    'html/music/*.mp3',
```
`~ resources/[selfcode]/rmc_charsystem/html/css/style.css`
```diff
-.btn:focus-visible, .link:focus-visible, .slot-card:focus-visible, .scene:focus-visible, .player-btn:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; }
+.btn:focus-visible, .link:focus-visible, .slot-card:focus-visible, .scene:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; }
-/* ---------- Musik ---------- */
-
-.player { position: absolute; top: 3.2rem; right: 4.4rem; width: 36rem; padding: 1.3rem 1.6rem 1.4rem; border-radius: 1.4rem; background: var(--panel); transition: opacity 0.3s; }
-#app.registering .player { opacity: 0; pointer-events: none; }
-.player-head { display: flex; align-items: center; gap: 1.3rem; }
-
-.cover { flex: none; display: flex; align-items: center; gap: 0.3rem; height: 2.6rem; }
-.cover span { width: 0.35rem; height: 100%; border-radius: 0.2rem; background: var(--accent); transform: scaleY(0.2); }
```
`~ resources/[selfcode]/rmc_charsystem/html/index.html`
```diff
-        <!-- music player: compact card top right, progress + volume open on hover -->
-        <section class="player hidden" id="player">
-            <div class="player-head">
-                <div class="cover" id="cover">
-                    <span></span><span></span><span></span><span></span>
-                </div>
-                <div class="player-info">
-                    <div class="player-title" id="trackTitle"></div>
-                    <div class="player-artist" id="trackArtist"></div>
-                </div>
```
`~ resources/[selfcode]/rmc_charsystem/html/js/app.js`
```diff
-// rmc_charsystem NUI: character selection (slots), identity form and music player.
+// rmc_charsystem NUI: character selection (slots) and identity form.
-    // no music from the identity form on, it starts again with 'open'
-    music.off = true;
-    if (!music.audio.paused) stopMusic();
-
-// ---------------------------------------------------------------------------
-// Music player (top right). Keeps playing while the selection is open and
-// fades out with 'stopMusic' when the player spawns.
-// ---------------------------------------------------------------------------
```
`~ resources/[selfcode]/rmc_core/client/kontextmenu.lua`
```diff
+local VERSION = 3
+local opening = nil -- Menü, das gerade aufgeht
+    opening = nil
-    local menu = current
-    if not menu then return '', {} end
+    local menu = current or opening
+    if not menu then
+        -- Nie ein leeres Menü stehen lassen
+        print('^3[rmc_core:kontextmenu]^7 Menü ohne Inhalt geschlossen')
+        SetTimeout(0, function() if not current then RmcMenu.close() end end)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"troll":{"url":"https://discord.com/api/webhooks/1552971107500433498/***","channelId":"1552971103910236172","webhookId":"1552971107500433498"},"hotdog":{"url":"https://discord.com/api/webhooks/1474547103081566412/***","channelId":"1474547082076622979","webhookId":"1474547103081566412"}
+{"updatedAt":"2026-12-29T01:09:20Z","webhooks":{"esx_jobs":{"webhookId":"1557386364578955274","url":"https://discord.com/api/webhooks/1557386364578955274/***","channelId":"1557386361172918374"},"joinleave":{"webhookId":"1570427416076091415","url":"https://discord.com/api/webhooks/157042741607609141
```
`~ resources/[selfcode]/rmc_core/server/arkser_config.lua`
```diff
-    ApiKey = '',
+    ApiKey = 'TPVx6kd4se4SGifp58XFKj3paawpiNSj', -- API-Key vom Typ „Media“ (arkser.com → Dashboard → API-Key)
```
`− resources/[selfcode]/MugShotBase64/client.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/MugShotBase64/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/MugShotBase64/html/img/failSafe.png`
```diff
- Gelöscht
```
`− resources/[selfcode]/MugShotBase64/html/index.html`
```diff
- Gelöscht
```
`− resources/[selfcode]/MugShotBase64/html/js/body-pix@2.0`
```diff
- Gelöscht
```
`− resources/[selfcode]/MugShotBase64/html/js/models/group1-shard1of1.bin`
```diff
- Gelöscht
```
`− resources/[selfcode]/MugShotBase64/html/js/models/model-stride16.json`
```diff
- Gelöscht
```
`− resources/[selfcode]/MugShotBase64/html/js/script.js`
```diff
- Gelöscht
```
`− resources/[selfcode]/MugShotBase64/html/js/tfjs@1.2`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_charsystem/html/music/README.txt`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_charsystem/html/music/music.mp3`
```diff
- Gelöscht
```

## 2026-12-29 01:21 Uhr
**+7** neu · **~22** geändert · **-0** gelöscht
`+ resources/[manuell_start]/ox_inventory/modules/rmc/client.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/client/interact.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/client/kontextmenu.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/client/taskbar.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/interact.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/interact.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/interact.lua`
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
`~ resources/[manuell_start]/ox_inventory/client.lua`
```diff
+require 'modules.rmc.client' -- Menüs, Texte und Schilder von rmc_core
-			if not shared.target and entityType == 3 then
+			if entityType == 3 then
```
`~ resources/[manuell_start]/ox_inventory/data/items.lua`
```diff
-['redpods'] = {
+	['redpods'] = {
+	['powerbank'] = {
+    label = 'PowerBank',
+    weight = 60,
+    stack = false, -- alle PowerBanks haben ihren eigenen Akku
+    close = true,
+    description = 'Portable Auflader für elektronische Geräte.',
+	},
+
```
`~ resources/[manuell_start]/ox_inventory/data/shops.lua`
```diff
+			{ name = 'redpods', price = 1000 },
+			{ name = 'powerbank', price = 250 },
```
`~ resources/[manuell_start]/ox_inventory/fxmanifest.lua`
```diff
-    'interact',
```
`~ resources/[manuell_start]/ox_inventory/init.lua`
```diff
-if shared.target and GetResourceState('ox_target') ~= 'started' then
-    shared.target = false
-    warn('ox_target is not loaded - it should start before ox_inventory')
-end
-
```
`~ resources/[manuell_start]/ox_inventory/modules/crafting/client.lua`
```diff
+local Target = require 'modules.rmc.client'
-    				exports.ox_target:addBoxZone(zone)
+    				Target:addBoxZone(zone)
```
`~ resources/[manuell_start]/ox_inventory/modules/inventory/client.lua`
```diff
+local Target = require 'modules.rmc.client'
-if shared.target then
-    exports.ox_target:addModel(Inventory.Dumpsters, {
-        icon = 'fas fa-dumpster',
-        label = locale('search_dumpster'),
-        onSelect = function(data) return Inventory.OpenDumpster(data.entity) end,
-        distance = 2
-    })
+Target:addModel(Inventory.Dumpsters, {
+    icon = 'fas fa-dumpster',
```
`~ resources/[manuell_start]/ox_inventory/modules/ownedshops/client.lua`
```diff
-    Kaufbare Shops – Clientteil (Verwaltung über ox_lib)
+    Kaufbare Shops – Clientteil (Menüs über rmc_core, siehe modules/rmc/client.lua)
+                arrow = true,
+            arrow = true,
+            arrow = true,
```
`~ resources/[manuell_start]/ox_inventory/modules/shops/client.lua`
```diff
+local Target = require 'modules.rmc.client'
-        exports['interact']:Close()
+        lib.hideTextUI()
-            if activeShopPoint then exports['interact']:Close() end
-            exports['interact']:Open('E', point.shopLabel)
+            lib.showTextUI(('[E] %s'):format(point.shopLabel))
+	shop.model = shopData.model -- Automaten gehen immer, auch ohne inventory:target
+
-		shop.model = shopData.model
-		exports.ox_target:addLocalEntity(entity, {
```
`~ resources/[manuell_start]/ox_inventory/modules/throw/client.lua`
```diff
-    - Geworfene Items liegen 10 Minuten und können per ox_target aufgehoben werden
+    - Geworfene Items liegen 10 Minuten und werden mit E am Schild aufgehoben
-local useTarget = GetResourceState('ox_target') == 'started'
+local Target = require 'modules.rmc.client'
-    if not entry.entity or not useTarget then return end
+    if not entry.entity then return end
-    exports.ox_target:addLocalEntity(entry.entity, {
+    Target:addLocalEntity(entry.entity, {
-        if useTarget then exports.ox_target:removeLocalEntity(entry.entity) end
+        Target:removeLocalEntity(entry.entity)
```
`~ resources/[manuell_start]/ox_inventory/modules/utils/client.lua`
```diff
+local Target = require 'modules.rmc.client'
+-- Alte Meldungen von ox_inventory (backwards compatibility)
-    return exports.ox_target:addBoxZone(data)
+    return Target:addBoxZone(data)
```
`~ resources/[okok]/okokBanking/cl_utils.lua`
```diff
-        if Config.okokTextUI then
-            exports['okokTextUI']:Open(_L(localKey).text, _L(localKey).color, _L(localKey).position, false)
-        else
-            ESX.ShowHelpNotification(_L(localKey).text)
-        end
+        exports['rmc_core']:ShowTextUI(_L(localKey).text)
-        if Config.okokTextUI then
-            exports['okokTextUI']:Close()
-        end
+        exports['rmc_core']:HideTextUI()
```
`~ resources/[okok]/okokBanking/config.lua`
```diff
-Config.UseTargetOnBank = true       -- use target system instead of TextUI on Banks
+Config.UseTargetOnBank = false       -- use target system instead of TextUI on Banks
```
`~ resources/[selfcode]/rmc_core/client/personalmenu.lua`
```diff
+    local top = menuStack[#menuStack]
+    if RmcMenu and RmcMenu.onClose then RmcMenu.onClose(top) end
-    local title, items, empty, banner = Pages[name]()
+    local title, items, empty, banner, options = Pages[name]()
+    options = options or {}
-            active = item.active, locked = item.locked, page = item.page and true or nil, actions = actions, slider = item.slider,
+            active = item.active, locked = item.locked, page = item.page and true or nil, actions = actions, slider = item.slider, image = item.image, info = item.info,
-    SendNUIMessage({ action = 'personal:page', id = name, title = title, items = list, empty = empty, banner = banner, root = #menuStack == 1, direction = direction })
+    SendNUIMessage({ action = 'personal:page', id = options.id or name, title = title, items = list, empty = empty, banner = banner, root = options.root == nil and #menuStack == 1 or options.root == true, direction = direction })
+function RmcMenu.close()
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
+-- Interact-Schild im Raum und Taskbar (client/interact.lua, client/taskbar.lua; Beispiele stehen dort oben)
+Config.Interact = {
+    Distance = 2.0,                      -- so nah muss man sein, damit das Schild aufgeht
+    ShowDistance = 6.0,                  -- ab hier sieht man den kleinen Punkt
+    Tilt = 14.0,                         -- wie schräg das Schild steht (Grad), 0 = gerade
+    TestCommand = 'uitest',              -- stellt einen Test-NPC vor dich, false = aus
+    TestGroups = { owner = true },
+}
+
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-28T20:11:19Z","webhooks":{"freecam_photo":{"url":"https://discord.com/api/webhooks/1551520460649406564/***","webhookId":"1551520460649406564","channelId":"1551519788675768410"},"charsystem":{"url":"https://discord.com/api/webhooks/1579573034908393602/***","webhookId":"15795730
+{"webhooks":{"troll":{"url":"https://discord.com/api/webhooks/1552971107500433498/***","channelId":"1552971103910236172","webhookId":"1552971107500433498"},"hotdog":{"url":"https://discord.com/api/webhooks/1474547103081566412/***","channelId":"1474547082076622979","webhookId":"1474547103081566412"}
```
`~ resources/[selfcode]/rmc_core/fxmanifest.lua`
```diff
+    'html/photo/interact.js',
+    'html/photo/interact.css',
```
`~ resources/[selfcode]/rmc_core/html/photo/index.html`
```diff
+    <link rel="stylesheet" href="interact.css" />
+    <script src="interact.js"></script>
```
`~ resources/[selfcode]/rmc_core/html/photo/personalmenu.css`
```diff
+/* Nachfrage: ganzer Text statt zwei Zeilen */
+.pm-banner.note { align-items: flex-start; }
+.pm-banner.note .pm-disc { width: calc(var(--u) * 4.4); height: calc(var(--u) * 4.4); }
+.pm-banner.note b { display: block; overflow: visible; font-size: calc(var(--u) * 1.6); }
+
+.pm-icon.has-image { width: calc(var(--u) * 3.6); height: calc(var(--u) * 3.6); }
+.pm-icon img { display: block; width: 100%; height: 100%; object-fit: contain; }
+.pm-row.info { color: var(--text); }
+.pm-row.info .pm-icon { color: var(--gold); }
```
`~ resources/[selfcode]/rmc_core/html/photo/personalmenu.js`
```diff
+        'shopping-basket': '<path d="m15 11-1 9"/><path d="m19 11-4-7"/><path d="M2 11h20"/><path d="m3.5 11 1.6 7.4a2 2 0 0 0 2 1.6h9.8a2 2 0 0 0 2-1.6l1.7-7.4"/><path d="M4.5 15.5h15"/><path d="m5 11 4-7"/><path d="m9 11 1 9"/>',
+        'store': '<path d="M15 21v-5a1 1 0 0 0-1-1h-4a1 1 0 0 0-1 1v5"/><path d="M17.774 10.31a1.12 1.12 0 0 0-1.549 0 2.5 2.5 0 0 1-3.451 0 1.12 1.12 0 0 0-1.548 0 2.5 2.5 0 0 1-3.452 0 1.12 1.12 0 0 0-1.549 0 2.5 2.5 0 0 1-3.77-3.248l2.889-4.184A2 2 0 0 1 7 2h10a2 2 0 0 1 1.653.873l2.895 4.192a2.
+        'clipboard-list': '<rect width="8" height="4" x="8" y="2" rx="1" ry="1"/><path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"/><path d="M12 11h4"/><path d="M12 16h4"/><path d="M8 11h.01"/><path d="M8 16h.01"/>',
+        'package-open': '<path d="M12 22v-9"/><path d="M15.17 2.21a1.67 1.67 0 0 1 1.63 0L21 4.57a1.93 1.93 0 0 1 0 3.36L8.82 14.79a1.66 1.66 0 0 1-1.64 0L3 12.43a1.93 1.93 0 0 1 0-3.36z"/><path d="M20 13v3.87a2.06 2.06 0 0 1-1.11 1.83l-6 3.08a1.93 1.93 0 0 1-1.78 0l-6-3.08A2.06 2.06 0 0 1 4 16.87V
+        'banknote': '<rect width="20" height="12" x="2" y="6" rx="2"/><circle cx="12" cy="12" r="2"/><path d="M6 12h.01M18 12h.01"/>',
+        'credit-card': '<rect width="20" height="14" x="2" y="5" rx="2"/><line x1="2" x2="22" y1="10" y2="10"/><path d="M6 14h2"/>',
+        'tag': '<path d="M12.586 2.586A2 2 0 0 0 11.172 2H4a2 2 0 0 0-2 2v7.172a2 2 0 0 0 .586 1.414l8.704 8.704a2.426 2.426 0 0 0 3.42 0l6.58-6.58a2.426 2.426 0 0 0 0-3.42z"/><circle cx="7.5" cy="7.5" r=".5" fill="currentColor"/>',
+        'arrow-down': '<path d="M12 5v14"/><path d="m19 12-7 7-7-7"/>',
+        'arrow-up': '<path d="m5 12 7-7 7 7"/><path d="M12 19V5"/>',
+        'boxes': '<path d="M2.97 12.92A2 2 0 0 0 2 14.63v3.24a2 2 0 0 0 .97 1.71l3 1.8a2 2 0 0 0 2.06 0L12 19v-5.5l-5-3z"/><path d="m7 16.5-4.74-2.85"/><path d="m7 16.5 5-3"/><path d="M7 16.5v5.17"/><path d="M12 13.5V19l3.97 2.38a2 2 0 0 0 2.06 0l3-1.8a2 2 0 0 0 .97-1.71v-3.24a2 2 0 0 0-.97-1.71L17
```

## 2026-12-29 00:21 Uhr
**+2** neu · **~17** geändert · **-29** gelöscht
`+ resources/[manuell_start]/ox_inventory/web/images/redpods.png`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/items-redpods/powerbank.png`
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
-            "backupTimestamp": 1798065779,
-            "backupDate": "23_42_23_12_2026",
-            "backupFile": "banlist_23_42_23_12_2026.json"
+            "backupTimestamp": 1798152407,
+            "backupFile": "banlist_23_46_24_12_2026.json",
+            "backupDate": "23_46_24_12_2026"
-            "backupTimestamp": 1798065904,
-            "backupDate": "23_45_23_12_2026",
-            "backupFile": "banlist_23_45_23_12_2026.json"
+            "backupTimestamp": 1798152532,
```
`~ resources/[manuell_start]/ox_inventory/data/items.lua`
```diff
+['redpods'] = {
+    label = 'RedPods',
+    weight = 60,
+    stack = false, -- alle RedPods haben ihren eigenen Akku
+    close = true,
+    description = 'Kabellose Kopfhörer. Die Musik läuft nach dem Aussteigen im Ohr weiter.',
+	},
+
```
`~ resources/[manuell_start]/ox_inventory/web/images/boombox.png`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/client/carradio.lua`
```diff
+-- ---------- Streamermodus: gar keine Musik laden, nur Bescheid sagen ----------
+
+local STREAMER_KVP = 'rmc_core_streamermodus'
+local streamer = GetResourceKvpString(STREAMER_KVP) == '1'
+local heard = {}            -- [id] = true, solange die Quelle in Hörweite ist
+local nextStreamerNote = 0
+LocalPlayer.state:set('streamermodus', streamer, false) -- für andere Scripts lesbar
+
+function RmcStreamerMode()
+    return streamer
```
`~ resources/[selfcode]/rmc_core/client/personalmenu.lua`
```diff
+        { id = 'streamer', label = 'Streamermodus', icon = 'volume-x', desc = 'Keine Musik aus Autos, RedPods und Boomboxen', toggle = RmcStreamerMode(), keep = true,
+            run = function() RmcSetStreamerMode(not RmcStreamerMode()) end },
```
`~ resources/[selfcode]/rmc_core/client/redpods.lua`
```diff
+local infoAt = -10000
+    infoAt = GetGameTimer()
+-- Akku-Text für Menü und Musik-Anzeige, nil = Akku ausgeschaltet oder noch unbekannt
+function RmcPodsAkku()
+    return info.akku and ('%d %%'):format(info.akku) or nil
+end
+
+RegisterNetEvent('rmc_core:redpods:battery', function(akku, charging)
+    info.akku, info.charging = akku, charging == true
+    if RmcMenu then RmcMenu.refresh('pods') end
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
+    Battery = {                          -- Akku, steht als Metadaten am Item
+        Enabled = true,
+        PlayMinutes = 90,                -- so lange reicht ein voller Akku
+        ChargeMinutes = 15,              -- so lange dauert das Laden von 0 auf 100 %
+        LowWarning = 20,                 -- Meldung, wenn der Akku auf so viel Prozent fällt
+        Powerbank = 'powerbank',         -- Item zum Laden, bleibt in der Tasche
+        TestSpeed = 30,                  -- im Testmodus (/redpods) geht alles so viel schneller
+    },
+        SelectDistance = 15.0,           -- so nah müssen Personen sein, um freigegeben zu werden
+        EveryoneByDefault = false,       -- true = am Anfang dürfen alle in der Nähe bedienen
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-28T21:31:42Z","categoryId":"1551161549018759170","webhooks":{"join":{"channelId":"1448120760391565352","webhookId":"1552971091771924552","url":"https://discord.com/api/webhooks/1552971091771924552/***"},"poster":{"channelId":"1560007812342489120","webhookId":"15600078151569981
+{"updatedAt":"2026-12-28T20:11:19Z","webhooks":{"freecam_photo":{"url":"https://discord.com/api/webhooks/1551520460649406564/***","webhookId":"1551520460649406564","channelId":"1551519788675768410"},"charsystem":{"url":"https://discord.com/api/webhooks/1579573034908393602/***","webhookId":"15795730
```
`~ resources/[selfcode]/rmc_core/html/photo/personalmenu.js`
```diff
+        'users': '<path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><path d="M16 3.128a4 4 0 0 1 0 7.744"/><path d="M22 21v-2a4 4 0 0 0-3-3.87"/><circle cx="9" cy="7" r="4"/>',
+        'volume-x': '<path d="M11 4.702a.7.7 0 0 0-1.203-.498L6.413 7.587A1.4 1.4 0 0 1 5.416 8H3a1 1 0 0 0-1 1v6a1 1 0 0 0 1 1h2.416a1.4 1.4 0 0 1 .997.413l3.383 3.384A.7.7 0 0 0 11 19.298z"/><path d="m16.5 14.5 5-5"/><path d="m16.5 9.5 5 5"/>',
+        'battery': '<path d="M22 14v-4"/><rect x="2" y="6" width="16" height="12" rx="2"/>',
+        'battery-charging': '<path d="m11 7-3 5h4l-3 5"/><path d="M14.856 6H16a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2h-2.935"/><path d="M22 14v-4"/><path d="M5.14 18H4a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h2.936"/>',
```
`~ resources/[selfcode]/rmc_core/html/photo/radiohud.css`
```diff
-.rh-key { flex: 1; display: flex; align-items: center; justify-content: center; gap: calc(var(--u) * 0.8); height: calc(var(--u) * 3.4); border-radius: calc(var(--u) * 0.7); background: var(--raised); transition: background-color 0.18s, color 0.18s; }
+.rh-key { flex: 1; display: flex; align-items: center; justify-content: center; gap: calc(var(--u) * 0.6); height: calc(var(--u) * 3.4); border-radius: calc(var(--u) * 0.7); background: var(--raised); transition: background-color 0.18s, color 0.18s; }
+.rh-hide { color: var(--muted); }
-.rh:not(.has-list) .rh-key:not([data-key='pause']) { display: none; }
+.rh:not(.has-list) .rh-key:not([data-key='pause']):not(.rh-hide) { display: none; }
```
`~ resources/[selfcode]/rmc_core/html/photo/radiohud.js`
```diff
+        'eye-off': '<path d="M10.733 5.076a10.744 10.744 0 0 1 11.205 6.575 1 1 0 0 1 0 .696 10.8 10.8 0 0 1-1.444 2.49"/><path d="M14.084 14.158a3 3 0 0 1-4.242-4.242"/><path d="M17.479 17.499a10.75 10.75 0 0 1-15.417-5.151 1 1 0 0 1 0-.696 10.75 10.75 0 0 1 4.446-5.143"/><path d="m2 2 20 20"/>',
+            <div class="rh-key rh-hide"><kbd>↓</kbd>${icon('eye-off')}</div>
```
`~ resources/[selfcode]/rmc_core/items-redpods/items.lua`
```diff
+-- Diese drei Einträge in ox_inventory/data/items.lua einfügen (vor die letzte Klammer).
+-- redpods.png, powerbank.png und boombox.png kommen nach ox_inventory/web/images.
-    stack = true,
+    stack = false, -- alle RedPods haben ihren eigenen Akku
+['powerbank'] = {
+    label = 'Powerbank',
+    weight = 300,
+    stack = true,
+    close = true,
+    description = 'Lädt deine RedPods nach und nach auf.',
```
`~ resources/[selfcode]/rmc_core/server/arkser_config.lua`
```diff
-    ApiKey = 'TPVx6kd4se4SGifp58XFKj3paawpiNSj',
+    ApiKey = '',
```
`~ resources/[selfcode]/rmc_core/server/carradio.lua`
```diff
+function RmcMusic.isRunning(id)
+    return RmcMusic.isPlaying(id) and not radios[id].paused
+end
+
```
`~ resources/[selfcode]/rmc_core/server/redpods.lua`
```diff
+             Wer sie bedienen darf, wählt der Besitzer im Menü der Boombox.
+    Akku: steht als Metadaten (akku) am Item und liegt damit im Inventar in der Datenbank.
+          Er sinkt nur, solange Musik läuft, und lädt mit einer Powerbank nach und nach auf.
+local BAT = C.Battery or {}
+local access = {}   -- [Besitzer] = { all = bool, players = { [ID] = true } }, gilt bis zum Verlassen des Servers
+local function hasPowerbank(src) return hasItem(src, BAT.Powerbank or 'powerbank') end
+-- ============================================================ Akku
+
+local BATTERY = BAT.Enabled ~= false
+local TICK = 5000
```
`− resources/[manuell_start]/ox_inventory/fxmanifest.lua.bak-20261220-interact-shop`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/Config.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/Media.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/client/Modules/Functions.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/client/client.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/client/client_edit.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/server/Modules/Functions.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/server/links.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/server/server.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/server/server_edit.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/app.js`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/art/asphalt.svg`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/art/coast.svg`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/art/neon.svg`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/engine.js`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/fonts/Inter_400Regular.ttf`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/fonts/Inter_700Bold.ttf`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/fonts/SpaceGrotesk_700Bold.ttf`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/fonts/inter-OFL.txt`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/fonts/space-grotesk-OFL.txt`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/icons.js`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/index.html`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/mix-backup.js`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/music/asphalt.ogg`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/music/coast.ogg`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/music/neon.ogg`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/music/test.ogg`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_boom/web/build/style.css`
```diff
- Gelöscht
```

## 2026-12-28 23:21 Uhr
**+8** neu · **~20** geändert · **-1** gelöscht
`+ resources/[selfcode]/rmc_core/client/redpods.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/items-redpods/boombox.png`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/items-redpods/items.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/items-redpods/redpods.png`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/redpods.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_doors/client/bells.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_doors/html/bells.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_doors/server/bells.lua`
```diff
+ Neue Datei
```
`~ resources/[selfcode]/rmc_core/client/carradio.lua`
```diff
+local Boombox = Config.Redpods and Config.Redpods.Boombox or {}
-local currentVehicleNetId = nil
+local currentId = nil     -- Quelle, die im Menü gerade bedient wird
+local currentPage = 'radio'
+local clocks = {}         -- [id] = { elapsed, at, paused }: Stelle im Lied, für verspätetes Einschalten
+local boxes = {}          -- ['box:<Nr>'] = { id, owner, coords, h }, kommt aus client/redpods.lua
+
+-- Quellen: Fahrzeug (netId als Zahl), eigene RedPods ('pods:<ID>') oder Boombox ('box:<Nr>')
+local function kindOf(id)
+    if type(id) == 'number' then return 'vehicle' end
```
`~ resources/[selfcode]/rmc_core/client/personalmenu.lua`
```diff
+    if RmcPodsAvailable and RmcPodsAvailable() then
+        items[#items + 1] = { id = 'music', label = 'RedPods und Boombox', icon = 'headphones', page = 'music' }
+    end
-RmcMenu = {}
+RmcMenu = { pages = Pages }
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
+-- ====== REDPODS UND BOOMBOX ======
+-- RedPods: Item in der Tasche, aus dem Auto steigen, Musik läuft im Ohr weiter (nur für einen selbst).
+-- Boombox: aufstellen, alle in der Nähe hören mit und können eigene Titel abspielen.
+-- Beide Items müssen in ox_inventory/data/items.lua stehen (Vorlage: Ordner items-redpods).
+Config.Redpods = {
+    Enabled = true,
+    Item = 'redpods',
+    Command = 'redpods',                 -- Testmodus ohne Items
+    TestGroups = { owner = true },       -- wer den Befehl nutzen darf
+    Boombox = {
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-28T21:08:46Z","categoryId":"1551161549018759170","webhooks":{"frak":{"channelId":"1552971094267527169","webhookId":"1552971096847028264","url":"https://discord.com/api/webhooks/1552971096847028264/***"},"esx_useractions":{"channelId":"1557386339866120252","webhookId":"15573863
+{"updatedAt":"2026-12-28T21:31:42Z","categoryId":"1551161549018759170","webhooks":{"join":{"channelId":"1448120760391565352","webhookId":"1552971091771924552","url":"https://discord.com/api/webhooks/1552971091771924552/***"},"poster":{"channelId":"1560007812342489120","webhookId":"15600078151569981
```
`~ resources/[selfcode]/rmc_core/html/photo/personalmenu.js`
```diff
+        'headphones': '<path d="M3 14h3a2 2 0 0 1 2 2v3a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-7a9 9 0 0 1 18 0v7a2 2 0 0 1-2 2h-1a2 2 0 0 1-2-2v-3a2 2 0 0 1 2-2h3"/>',
+        'boom-box': '<path d="M4 9V5a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v4"/><path d="M8 8v1"/><path d="M12 8v1"/><path d="M16 8v1"/><rect width="20" height="12" x="2" y="9" rx="2"/><circle cx="8" cy="15" r="2"/><circle cx="16" cy="15" r="2"/>',
+        'pencil': '<path d="M21.174 6.812a1 1 0 0 0-3.986-3.987L3.842 16.174a2 2 0 0 0-.5.83l-1.321 4.352a.5.5 0 0 0 .623.622l4.353-1.32a2 2 0 0 0 .83-.497z"/><path d="m15 5 4 4"/>',
+        'package': '<path d="M11 21.73a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73z"/><path d="M12 22V12"/><polyline points="3.29 7 12 12 20.71 7"/><path d="m7.5 4.27 9 5.15"/>',
```
`~ resources/[selfcode]/rmc_core/server/arkser_config.lua`
```diff
-    ApiKey = '',
+    ApiKey = 'TPVx6kd4se4SGifp58XFKj3paawpiNSj',
```
`~ resources/[selfcode]/rmc_core/server/carradio.lua`
```diff
+-- Eine Quelle ist ein Fahrzeug (netId als Zahl), die RedPods eines Spielers ('pods:<ID>')
+-- oder eine Boombox ('box:<Nr>'). Die letzten beiden kommen aus server/redpods.lua.
+--
+RmcMusic = { access = {} } -- access[art] = function(src, id) -> darf steuern?, Meldung
+
+local function kindOf(id)
+    if type(id) == 'number' then return 'vehicle' end
+    return type(id) == 'string' and #id < 24 and id:match('^(%a+):%d+$') or nil
+end
+
```
`~ resources/[selfcode]/rmc_doors/client/creator.lua`
```diff
-    if placing then return end
+    if placing or RMC.placing then return end
-    if placing then return end
+    if placing or RMC.placing then return end
```
`~ resources/[selfcode]/rmc_doors/client/debug.lua`
```diff
-    if door.bell then parts[#parts + 1] = Locale('badge_bell') end
```
`~ resources/[selfcode]/rmc_doors/client/main.lua`
```diff
-    'broken', 'bell',
+    'broken',
-local function ringBell(door)
-    if RMC.uiOpen or RMC.placing or RMC.busy then return end
-    TriggerServerEvent('rmc_doors:ring', door.id)
-end
-
-RegisterNetEvent('rmc_doors:rung', function(id, name, allowed, near, ringer)
+-- Ton einer gesetzten Klingel (client/bells.lua); source braucht nur coords.
+function RMC.PlayBell(source, allowed, near, ringer)
```
`~ resources/[selfcode]/rmc_doors/config.lua`
```diff
+--  ZUGRIFF: Codes, Schlüssel, Klingeln, Zeitpläne
+--- Ton und Wartezeit der gesetzten Klingeln (/doors > Klingeln).
+---   Mp3       eigener Klingelton aus dem Ordner audio/ (mp3 oder ogg). Ihn hören nur Spieler mit einem der
+---             eingetragenen Jobs, und nur in der Nähe der Klingel.
+---               Volume  Lautstärke direkt an der Klingel (0.0 bis 1.0), wird mit der Entfernung leiser
+---               Range   Meter um die Klingel, in denen man es hört; 0 = überall in voller Lautstärke
-    RingTime = 60,
+--- Gesetzte Klingeln (/doors > Klingeln): frei platzierte Punkte ohne Tür, mit Name und Jobs.
+--- Cooldown, Klingelton und Lautstärke kommen aus Config.Bell.
+---   Distance     so nah muss man zum Klingeln stehen (Meter)
```
`~ resources/[selfcode]/rmc_doors/fxmanifest.lua`
```diff
-version '1.3.0'
+version '1.4.0'
+    'client/bells.lua',
+    'server/bells.lua',
+    'html/bells.js',
```
`~ resources/[selfcode]/rmc_doors/html/app.js`
```diff
-const FILTERS = ['all', 'locked', 'open', 'pin', 'lockpick', 'broken', 'schedule', 'bell', 'key'];
+const FILTERS = ['all', 'locked', 'open', 'pin', 'lockpick', 'broken', 'schedule', 'key'];
+    showBellViews(view);
-        case 'bell': return !!door.bell;
-        if (door.bell) badges.append(badge(t('badge_bell')));
-function addJobRow(name, grade) {
+function addJobRow(name, grade, target = jobsEl) {
-    jobsEl.appendChild(row);
+    target.appendChild(row);
-    $('f-bell').checked = !!(door && door.bell);
```
`~ resources/[selfcode]/rmc_doors/html/index.html`
```diff
+                <div id="tabs" class="tabs" role="tablist" data-tab="doors">
+                    <span class="tabs-thumb" aria-hidden="true"></span>
+                    <button type="button" id="tab-doors" role="tab" aria-selected="true" data-i18n="bells_tab_doors">Türen</button>
+                    <button type="button" id="tab-bells" role="tab" aria-selected="false" data-i18n="bells_tab">Klingeln</button>
+                </div>
+                <div id="bells-view" class="layout hidden">
+                    <div class="toolbar">
+                        <label class="search">
+                            <svg viewBox="0 0 24 24" aria-hidden="true" fill="none">
+                                <circle cx="11" cy="11" r="6.5" stroke="currentColor" stroke-width="1.6"/>
```
`~ resources/[selfcode]/rmc_doors/html/style.css`
```diff
+
+/* ---------- 1.4.0: Umschalter Türen / Klingeln ---------- */
+
+.tabs {
+    position: relative;
+    display: grid;
+    grid-template-columns: 1fr 1fr;
+    padding: 3px;
+    border-radius: 10px;
+    border: 1px solid var(--line);
```
`~ resources/[selfcode]/rmc_doors/locales/de.lua`
```diff
-    bell_notify = 'Es klingelt: %s  (/%s)',
-    locks_ringing = 'Es klingelt',
-    badge_bell = 'Klingel',
-    filter_bell = 'Klingel',
-    ui_bell = 'Klingel',
+    -- 1.4.0: gesetzte Klingeln ----------------------------------------------
+    bells_marker = 'Klingel: %s',
+    bells_notify = 'Es klingelt: %s',
+    bells_prompt = '[E] Klingeln',
+    bells_place_hint = '**Klingel setzen**  \n[Linksklick] Hier ansetzen, dann feinjustieren  \n[Mausrad] Drehen (15°)  \n[ESC] Abbrechen',
```
`~ resources/[selfcode]/rmc_doors/locales/en.lua`
```diff
-    bell_notify = 'Doorbell: %s  (/%s)',
-    locks_ringing = 'Ringing',
-    badge_bell = 'Bell',
-    filter_bell = 'Bell',
-    ui_bell = 'Doorbell',
+    -- 1.4.0: placed bells ---------------------------------------------------
+    bells_marker = 'Bell: %s',
+    bells_notify = 'Doorbell: %s',
+    bells_prompt = '[E] Ring bell',
+    bells_place_hint = '**Place bell**  \n[Left click] Put it here, then fine-tune  \n[Mouse wheel] Rotate (15°)  \n[ESC] Cancel',
```
`~ resources/[selfcode]/rmc_doors/server/extras.lua`
```diff
+--  rmc_doors: Schloss-Reparatur, Schlüssel für Chef-Ränge
-local lastRing = {}     -- source -> GetGameTimer()
-local lastDoorRing = {} -- türId -> GetGameTimer()
-
-RegisterNetEvent('rmc_doors:ring', function(id)
-    local src = source
-    if not S.isReady() then return end
-
-    id = tonumber(id)
-    local door = id and S.doors[id] or nil
```
`~ resources/[selfcode]/rmc_doors/server/main.lua`
```diff
-local ringing = {}     -- türId -> os.time() des letzten Klingelns
-        bell = flag(data.bell),
-        bell = door.bell,
-        bell = door.bell,
+-- Fernsteuerung (/locks): Job der Tür oder eingetragener Charakter.
-    local ringTime = tonumber(Config.Bell and Config.Bell.RingTime) or 60
-    local now = os.time()
-                ringing = ringing[id] ~= nil and ringing[id] + ringTime > now,
-        if a.ringing ~= b.ringing then return a.ringing end
-    ringing[id] = nil
```
`~ resources/[selfcode]/rmc_doors/sql/rmc_doors.sql`
```diff
+
+CREATE TABLE IF NOT EXISTS `rmc_doors_bells` (
+    `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
+    `name` varchar(80) NOT NULL,
+    `data` longtext NOT NULL,
+    PRIMARY KEY (`id`)
+) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```
`− resources/[selfcode]/rmc_doors/_backup_1.2.0.tar.gz`
```diff
- Gelöscht
```

## 2026-12-28 22:21 Uhr
**+2** neu · **~146** geändert · **-13** gelöscht
`+ resources/[selfcode]/rmc_core/html/photo/radiohud.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/radiohud.js`
```diff
+ Neue Datei
```
`~ cfg/inventar.cfg`
```diff
-set inventory:accounts ["money"]
+set inventory:accounts ["money","black_money"]
```
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/.fxap`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/_modules/stash/jaksam_inventory/sv_stash.lua`
```diff
-    -- The inventory knows gangs by their bare name, the owner prefix stays inside jobs_creator
+    -- Gangs stay here too by their bare name: an inventory without allowedGangs keeps refusing them instead of opening them to everyone
-        gradeId = tonumber(gradeId)
+        local gradeId = tonumber(gradeId)
+-- Gang markers: the inventory checks them with its gangs module, { gang = true } for every grade or { gang = { ["2"] = true } }
+local function extractAllowedGangsFromMarker(marker)
+    local gangName = JobsCreator.getGangFromOwnerKey(marker.job_name)
+    if not gangName then return nil end
+
+    local grades = {}
```
`~ resources/[jaksam_scripte]/jobs_creator/_modules/stash/ox-inventory/sv_stash.lua`
```diff
-    weight = 10000000000,
+    weight = 1000000000,
-        gradeId = tonumber(gradeId)
+        local gradeId = tonumber(gradeId)
-RegisterNetEvent(Utils.eventsPrefix .. ":refreshMarkers", registerStashes)
-RegisterNetEvent(Utils.eventsPrefix .. ":serverConfigLoadedOnStart", registerStashes)
+AddEventHandler(Utils.eventsPrefix .. ":refreshMarkers", registerStashes)
+AddEventHandler(Utils.eventsPrefix .. ":serverConfigLoadedOnStart", registerStashes)
-RegisterNetEvent(Utils.eventsPrefix .. ":framework:ready", registerStashItemFilterHook)
+AddEventHandler(Utils.eventsPrefix .. ":framework:ready", registerStashItemFilterHook)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/actions.lua`
```diff
-function getClosestPlayerId(maxDistance)
-    maxDistance = maxDistance or 2.0
-
-    local plyPed = PlayerPedId()
-    local plyCoords = GetEntityCoords(plyPed)
-
-    local closestPlayerId, closestDistance = ESX.Game.GetClosestPlayer(plyCoords)
-
-    if(closestPlayerId == PlayerId()) then
-        closestPlayerId, closestDistance = ESX.Game.GetClosestPlayer()
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/billing.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/checkidentity.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/checkvehicleowner.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/handcuffs.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/heal.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/impoundvehicle.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/licenses.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/lockpick.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/placeableobjects.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/repairvehicle.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/revive.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/rob.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/actions/washvehicle.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/main.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/armory.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/boss.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/crafting_table.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/delivery.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/harvest.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/job_outfit.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/job_shop.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/market.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/permanent_garage.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/process.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/safe.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/shop.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/stash.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/teleport.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/temporary_garage.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/wardrobe.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/markers/weapon_upgrader.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/client/multijob.lua`
```diff
-    local commandName = config.multijob.command
-    if not commandName or commandName == "" then return end
+    -- A typed "/jobs" would register a command literally named "/jobs", never reachable from chat
+    local commandName = (config.multijob.command or ""):gsub("^[%s/]+", ""):gsub("%s+$", "")
+    if commandName == "" then return end
```
`~ resources/[jaksam_scripte]/jobs_creator/client/nui_callbacks.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/current_config.json`
```diff
-{"shared":{"resetEmployeeWorkTimeEveryNDays":0,"dutyToggleDistance":20,"locale":"de","dutyFromActionsMenu":false,"externalScriptsNames":{"ox_inventory":"ox_inventory","billing_ui":"billing_ui","es_extended":"es_extended","qb-clothing":"qb-clothing","qb-target":"qb-target","qb-vehiclekeys":"qb-vehic
+{"shared":{"dutyCommand":"","multijob":{"sharedAccess":false,"maxJobs":3,"switchGoesOnDuty":true,"allowLeaveJob":true,"command":"jobs","enabled":false,"autoCapture":true},"dutyToggleArea":"marker","externalScriptsNames":{"qb-clothing":"qb-clothing","ox_target":"ox_target","esx_skin":"esx_skin","esx
```
`~ resources/[jaksam_scripte]/jobs_creator/fxmanifest.lua`
```diff
-version '9.0.2'
+version '9.1.2'
-data_file 'DLC_ITYP_REQUEST' 'stream/L1_1.ytyp' 
+-- stream* is stream on Legacy and stream_enhanced on Enhanced: a fixed path breaks the other build
+data_file 'DLC_ITYP_REQUEST' 'stream*/L1_1.ytyp'
-    'stream/L1_1.ytyp',
-    'stream/L1_1.ydr',
+    'stream*/L1_1.ytyp',
+    'stream*/L1_1.ydr',
```
`~ resources/[jaksam_scripte]/jobs_creator/html/index.js`
```diff
-async function getCurrentCoordsAndHeading() {
-	return new Promise((resolve, reject) => {
-		$.post(`https://${resName}/get-current-coords`, {}, function (coords) {
-			resolve(coords);
-		});
-	});
-}
-
-function toggleNpcInputs(isEnabled) {
-	$("#edit-marker-npc").prop("checked", isEnabled);
```
`~ resources/[jaksam_scripte]/jobs_creator/html/menu_translations/en.json`
```diff
+    "boss_menu:id_card": "ID card",
+    "boss_menu:id_card_give": "Give ID card",
+    "boss_menu:id_card_hint": "A photo ID with their current rank, any older one stops being valid",
+    "boss_menu:id_card_off_duty": "The employee has to be connected and on duty to get an ID card",
```
`~ resources/[jaksam_scripte]/jobs_creator/html/menu_translations/it.json`
```diff
+    "boss_menu:id_card": "Tesserino",
+    "boss_menu:id_card_give": "Dai il tesserino",
+    "boss_menu:id_card_hint": "Un documento con foto e il grado attuale, quello vecchio smette di valere",
+    "boss_menu:id_card_off_duty": "Il dipendente deve essere connesso e in servizio per ricevere il tesserino",
```
`~ resources/[jaksam_scripte]/jobs_creator/locales/en.lua`
```diff
+    ["boss:id_card_given"] = "You gave an ID card to ~b~%s~s~",
+    ["boss:id_card_received"] = "You received your ~b~employee ID card~s~",
+    ["boss:id_card_not_on_duty"] = "That employee has to be ~r~connected and on duty~s~",
+    ["boss:id_card_failed"] = "The ID card ~r~could not be printed~s~, try again in a moment",
```
`~ resources/[jaksam_scripte]/jobs_creator/server/actions.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/code_integrator.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/functions.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/gangs.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/main.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/armory.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/boss.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/crafting_table.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/delivery.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/duty.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/garage_owned.lua`
```diff
-RegisterNetEvent(Utils.eventsPrefix .. ":framework:ready", parkAllVehicles)
+AddEventHandler(Utils.eventsPrefix .. ":framework:ready", parkAllVehicles)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/harvest.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/job_outfit.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/job_shop.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/market.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/permanent_garage.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/process.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/safe.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/shop.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/stash.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/teleport.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/temporary_garage.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/wardrobe.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/markers/weapon_upgrader.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/migration.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/server/sv_statistics.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/shared/shared.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/stream/L1_1.ydr`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/callbacks/cl_callbacks.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/callbacks/sv_callbacks.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/database/database.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/animations/cl_animations.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/announcements/cl_announcements.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/announcements/sv_announcements.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/blips/blips.js`
```diff
+        div.find(".blip-enabled").change(function() {
+            let isEnabled = $(this).prop("checked");
+        
+            div.find("input, select").not( $(this) )
+                .prop("disabled", !isEnabled)
+                .prop("required", isEnabled);
+        })
+
-        div.find(".blip-enabled").change(function() {
-            let isEnabled = $(this).prop("checked");
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/blips/cl_blips.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/blips/sv_blips.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/boss_menu/boss_menu.css`
```diff
-.bossmenu-bonus .bossmenu-money-hint {
+.bossmenu-detail-side .bossmenu-money-hint {
+.bossmenu-detail-side {
+    display: flex;
+    flex-direction: column;
+    gap: 0.875rem;
+}
+
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/boss_menu/boss_menu.js`
```diff
+/* The card prints the job held right now, so an employee who is off duty or away cannot get one */
+function buildBossMenuIdCardBox(employee) {
+    const box = bossMenuEl("div", "bossmenu-id-card");
+
+    box.appendChild(bossMenuEl("div", "bossmenu-detail-label", getLocalizedText("boss_menu:id_card")));
+
+    if (!employee.isOnDuty) {
+        box.appendChild(bossMenuEl("div", "bossmenu-money-hint", getLocalizedText("boss_menu:id_card_off_duty")));
+        return box;
+    }
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/boss_menu/cl_boss_menu.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/choose_object/cl_choose_object.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/choose_object/sv_choose_object.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/cl_dialogs.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/controls/cl_controls.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/external_scripts_names/cl_external_scripts_names.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/external_scripts_names/sv_external_scripts_names.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/items/cl_items.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/items/sv_items.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/jobs/cl_jobs.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/jobs/sv_jobs.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/markers/cl_markers.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/markers/sv_markers.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/menu/cl_menu.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/misc/cl_misc.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/misc/sv_misc.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/missing_menu/cl_missing_menu.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/missing_menu/sv_missing_menu.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/modules/cl_modules.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/modules/sv_modules.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/multijob/cl_multijob.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/multijob/multijob.js`
```diff
-    subtitle.textContent = getLocalizedText("multijob:jobs_count", jobs.length, data.maxJobs || jobs.length);
+    // Unemployed never takes a slot, and it is the only entry with canLeave false
+    const heldJobsCount = jobs.filter(job => job.canLeave !== false).length;
+    subtitle.textContent = getLocalizedText("multijob:jobs_count", heldJobsCount, data.maxJobs || jobs.length);
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/not_allowed/cl_not_allowed.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/not_allowed/sv_not_allowed.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/objects/cl_objects.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/objects/objects.js`
```diff
-async function objectDialog(currentObjectData) {
+// placeInWorld(model) lets the player place the object with the mouse and resolves to its heading
+async function objectDialog(currentObjectData, placeInWorld) {
-                        <button type="button" class="btn btn-secondary col-auto px-4 choose-heading"><i class="bi bi-arrow-down-square"></i></button>							
+                        <button type="button" class="btn btn-secondary col-auto px-3 choose-heading"><i class="bi bi-cursor"></i> ${getLocalizedText("menu:location:place")}</button>							
-        const data = await chooseCoords();
-		if(!data) return;
+        const model = div.find(".object-model").val().trim();
+        if(!model) return div.find(".object-model").focus();
-        div.find(".object-heading").val(data.heading);
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/peds/cl_peds.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/peds/peds.js`
```diff
-async function pedDialog(currentPedData) {
+// placeInWorld(model) lets the player place the ped with the mouse and resolves to its heading
+async function pedDialog(currentPedData, placeInWorld) {
-                        <button type="button" class="btn btn-secondary col-auto px-4 choose-heading"><i class="bi bi-arrow-down-square"></i></button>							
+                        <button type="button" class="btn btn-secondary col-auto px-3 choose-heading"><i class="bi bi-cursor"></i> ${getLocalizedText("menu:location:place")}</button>							
-        const data = await chooseCoords();
-		if(!data) return;
+        const model = div.find(".ped-model").val().trim();
+        if(!model) return div.find(".ped-model").focus();
-        div.find(".ped-heading").val(data.heading);
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/peds/sv_peds.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/place_entity/cl_place_entity.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/progressbar/cl_progressbar.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/progressbar/sv_progressbar.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/single_job/cl_single_job.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/single_job/sv_single_job.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/skillcheck/cl_skillcheck.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/sv_dialogs.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/weapons/cl_weapons.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/dialogs/weapons/sv_weapons.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/framework/cl_framework.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/framework/sh_framework.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/framework/sv_framework.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/miscellaneous/cl_miscellaneous.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/miscellaneous/sh_miscellaneous.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/miscellaneous/sv_miscellaneous.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/settings/cl_settings.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/settings/default_config.json`
```diff
-            "ox_lib": "ox_lib"       
+            "ox_lib": "ox_lib",
+            "jksm_identity": "jksm_identity"
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/settings/sv_settings.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/targeting/cl_targeting.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/warnings/sv_escrow.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/warnings/sv_framework_checker.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/wrapper/sv_wrapper.js`
```diff
-const {Worker} = require('worker_threads')
-const pathModule = require('path')
-
-const resourceName = GetCurrentResourceName()
-
-// FXServer refuses worker threads unless server.cfg has add_unsafe_worker_permission for this resource
-function createWorker() {
-	try {
-		return new Worker(pathModule.join(GetResourcePath(resourceName), 'utils', 'wrapper', 'sv_fs_worker.js'))
-	} catch(e) {
```
`~ resources/[jaksam_scripte]/jobs_creator/utils/wrapper/sv_wrapper.lua`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/client/carradio.lua`
```diff
+local updateHud = function() end -- Anzeige links, siehe unten
-local openMain
-
-    if not netId or netId ~= currentVehicleNetId then return end
-    if lib.getOpenContextMenu() ~= 'rmc_carradio_main' then return end
-    openMain()
+    if netId and netId == currentVehicleNetId then RmcMenu.refresh('radio') end
+    updateHud()
+    -- Pausiert und hier noch nicht geladen: erst starten, wenn es weitergeht
+    if nowPlayingByNet[netId] and nowPlayingByNet[netId].paused and not exports.xsound:soundExists(sid) then
```
`~ resources/[selfcode]/rmc_core/client/personalmenu.lua`
```diff
+--   slider  = Regler: { min, max, step, value }, slide = Funktion(wert)
+-- Eine Seite liefert: Titel, Einträge, Text bei leerer Liste, Kopfzeile { icon, title, text, playing, cover }
-        { id = 'radio', label = 'Auto-Radio', icon = 'radio', run = function() OpenCarRadio() end },
+        { id = 'radio', label = 'Auto-Radio', icon = 'radio', locked = RmcRadioLocked(), page = 'radio' },
+-- Seiten vom Auto-Radio (client/carradio.lua)
+for name, page in pairs(RmcRadioPages or {}) do Pages[name] = page end
+
-    local title, items, empty = Pages[name]()
+    local title, items, empty, banner = Pages[name]()
-            active = item.active, locked = item.locked, page = item.page and true or nil, actions = actions,
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
+    -- Anzeige links mittig, wenn im eigenen Fahrzeug Musik läuft
+    -- Tasten gelten als Vorgabe; jeder Spieler kann sie unter Einstellungen > Tastenbelegung > FiveM ändern
+    Hud = {
+        Enabled = true,
+        Keys = { Previous = 'LEFT', Next = 'RIGHT', Pause = 'UP' },
+    },
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-28T20:11:19Z","webhooks":{"freecam_photo":{"url":"https://discord.com/api/webhooks/1551520460649406564/***","webhookId":"1551520460649406564","channelId":"1551519788675768410"},"charsystem":{"url":"https://discord.com/api/webhooks/1579573034908393602/***","webhookId":"15795730
+{"updatedAt":"2026-12-28T21:08:46Z","categoryId":"1551161549018759170","webhooks":{"frak":{"channelId":"1552971094267527169","webhookId":"1552971096847028264","url":"https://discord.com/api/webhooks/1552971096847028264/***"},"esx_useractions":{"channelId":"1557386339866120252","webhookId":"15573863
```
`~ resources/[selfcode]/rmc_core/fxmanifest.lua`
```diff
+    'html/photo/radiohud.js',
+    'html/photo/radiohud.css',
```
`~ resources/[selfcode]/rmc_core/html/photo/index.html`
```diff
+    <link rel="stylesheet" href="radiohud.css" />
+    <script src="radiohud.js"></script>
```
`~ resources/[selfcode]/rmc_core/html/photo/personalmenu.css`
```diff
+/* ---------- Kopfzeile einer Seite (läuft gerade, Nachfrage) ---------- */
+
+.pm-banner { display: none; align-items: center; gap: calc(var(--u) * 1.4); margin: calc(var(--u) * 0.2) calc(var(--u) * 2) calc(var(--u) * 1.4); }
+.pm-banner.show { display: flex; }
+.pm-disc { position: relative; overflow: hidden; flex: none; display: flex; align-items: center; justify-content: center; width: calc(var(--u) * 6.4); height: calc(var(--u) * 6.4); border-radius: calc(var(--u) * 0.9); background: var(--raised); color: var(--gold); }
+/* Cover füllt die Kachel, die Balken rücken klein in die Ecke */
+.pm-disc img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; animation: pm-cover 0.2s ease-out; }
+@keyframes pm-cover { from { opacity: 0; } }
+.pm-bars { display: flex; align-items: flex-end; gap: calc(var(--u) * 0.4); }
+.has-cover .pm-bars { position: absolute; right: 0; bottom: 0; gap: calc(var(--u) * 0.25); padding: calc(var(--u) * 0.45) calc(var(--u) * 0.5); border-top-left-radius: calc(var(--u) * 0.6); background: var(--panel); }
```
`~ resources/[selfcode]/rmc_core/html/photo/personalmenu.js`
```diff
-// NUI -> Lua: POST https://<res>/personal { event: 'select', id, action } | { event: 'back' } | { event: 'close' }
+// NUI -> Lua: POST https://<res>/personal { event: 'select', id, action } | { event: 'slide', id, value } | { event: 'back' } | { event: 'close' }
+        'volume-2': '<path d="M11 4.702a.705.705 0 0 0-1.203-.498L6.413 7.587A1.4 1.4 0 0 1 5.416 8H3a1 1 0 0 0-1 1v6a1 1 0 0 0 1 1h2.416a1.4 1.4 0 0 1 .997.413l3.383 3.384A.705.705 0 0 0 11 19.298z"/><path d="M16 9a5 5 0 0 1 0 6"/><path d="M19.364 18.364a9 9 0 0 0 0-12.728"/>',
+        'link': '<path d="m11 6 1.5-1.5a5 5 0 0 1 8.415 3.51A5 5 0 0 1 19.5 11.5L18 13"/><path d="m13 18-1.5 1.5a5 5 0 0 1-8.415-3.51A5 5 0 0 1 4.5 12.5L6 11"/><path d="m9 15 6-6"/>',
+        'list-music': '<path d="M16 5H3"/><path d="M11 12H3"/><path d="M11 19H3"/><path d="M21 16V5"/><circle cx="18" cy="16" r="3"/>',
+        'skip-forward': '<path d="M21 4v16"/><path d="M6.029 4.285A2 2 0 0 0 3 6v12a2 2 0 0 0 3.029 1.715l9.997-5.998a2 2 0 0 0 .003-3.432z"/>',
+        'plus': '<path d="M5 12h14"/><path d="M12 5v14"/>',
+        'play': '<path d="M5 5a2 2 0 0 1 3.008-1.728l11.997 6.998a2 2 0 0 1 .003 3.458l-12 7A2 2 0 0 1 5 19z"/>',
+        'music': '<path d="M21 16V3a1 1 0 0 0-1.28-.96l-10 2.917a1 1 0 0 0-.72.96V19"/><circle cx="18" cy="16" r="3"/><circle cx="6" cy="19" r="3"/>',
+        'trash-2': '<path d="M10 11v6"/><path d="M14 11v6"/><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6"/><path d="M3 6h18"/><path d="M8 6V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/>',
```
`~ resources/[selfcode]/rmc_core/server/carradio.lua`
```diff
+-- ---------- Cover ----------
+
+local COVER_HOSTS = { 'scdn%.co', 'spotifycdn%.com', 'sndcdn%.com', 'ytimg%.com' }
+
+-- Nur Bilder der bekannten Anbieter gehen an die Spieler
+local function safeCover(url)
+    if type(url) ~= 'string' or #url > 400 or url:find('[%s"\'<>]') then return nil end
+    local host = url:match('^https://([%w%.%-]+)/')
+    if not host then return nil end
+    for _, allowed in ipairs(COVER_HOSTS) do
```
`− resources/[selfcode]/rmc_jailsystem/client/activities.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_jailsystem/client/interactions.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_jailsystem/client/main.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_jailsystem/client/work.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_jailsystem/config.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_jailsystem/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_jailsystem/server/activities.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_jailsystem/server/main.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_jailsystem/server/security.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_jailsystem/server/work.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_jailsystem/server_config.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_jailsystem/shared/callbacks.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_jailsystem/shared/utils.lua`
```diff
- Gelöscht
```

## 2026-12-28 21:21 Uhr
**+0** neu · **~7** geändert · **-0** gelöscht
`~ resources/[jaksam_scripte]/jobs_creator/current_config.json`
```diff
-{"client":{"textFont":0,"freezeWhenSoftHandcuffed":false,"menuPosition":"left","useJSFourIdCard":true,"marketSellOnePerTime":true,"searchRequiresHandcuffState":true,"markerDistance":10,"enableAlarmWhenLockpicking":true,"freezeWhenHardHandcuffed":true,"targetingScript":"none","carLockpickTime":10,"l
+{"shared":{"resetEmployeeWorkTimeEveryNDays":0,"dutyToggleDistance":20,"locale":"de","dutyFromActionsMenu":false,"externalScriptsNames":{"ox_inventory":"ox_inventory","billing_ui":"billing_ui","es_extended":"es_extended","qb-clothing":"qb-clothing","qb-target":"qb-target","qb-vehiclekeys":"qb-vehic
```
`~ resources/[okok]/okokBanking/transactions.json`
```diff
-    "char1:66c02ef36d33a8fd6b8a8025e2fbb923addd21cb": [
+    "char4:dcdd8750773c33c2ce3ff658853fe0c909367dba": [
-            "receiver_identifier": "bank",
-            "date": "2026/02/17 - 21:57:11",
-            "value": 100,
-            "sender_identifier": "char1:66c02ef36d33a8fd6b8a8025e2fbb923addd21cb",
-            "sender_name": "Nova Brandt",
-            "receiver_name": "Bank (Kartenerneuerung)"
-        },
+            "reason": "Fahrzeugrückgabegebühr",
```
`~ resources/[selfcode]/rmc_core/client/personalmenu.lua`
```diff
+        if RmcVip.petCanDance() then
+            local dancing = RmcVip.petDancing()
+            items[#items + 1] = { id = 'dance', label = dancing and 'Tanz beenden' or 'Zusammen tanzen', icon = 'star', run = RmcVip.petDance }
+            if not dancing then
+                items[#items + 1] = { id = 'dance_with', label = 'Mit Person tanzen', icon = 'user', run = RmcVip.petDanceWith }
+            end
+        end
```
`~ resources/[selfcode]/rmc_core/client/vip.lua`
```diff
-
-local OVERLAY_COLOR = { [1] = 1, [2] = 1, [4] = 2, [5] = 2, [8] = 2, [10] = 1 }
-local FEATURES = {
-    [0] = 'nose_1', 'nose_2', 'nose_3', 'nose_4', 'nose_5', 'nose_6', 'eyebrows_5', 'eyebrows_6',
-    'cheeks_1', 'cheeks_2', 'cheeks_3', 'eye_squint', 'lip_thickness', 'jaw_1', 'jaw_2',
-    'chin_1', 'chin_2', 'chin_3', 'chin_4', 'neck_thickness',
-}
-local OVERLAYS = {
-    [0] = { 'blemishes_1', 'blemishes_2' },
-    [1] = { 'beard_1', 'beard_2', 'beard_3', 'beard_4' },
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
-    -- Neue Tiere einfach ergänzen (sitDict = Sitz-Animation, attack = true: darf angreifen)
+    -- Neue Tiere einfach ergänzen (sitDict = Sitz-Animation, attack = true: darf angreifen, dance = true: tanzt mit)
-        { label = 'Affe',         model = 'a_c_chimp', attack = true,
+        { label = 'Affe',         model = 'a_c_chimp', attack = true, dance = true,
-        -- Mensch mit eigenem Aussehen: skin = JSON aus users.skin (männlich mp_m_freemode_01, weiblich mp_f_freemode_01)
-        { label = 'Fabsi',        model = 'mp_m_freemode_01', attack = true,    -- false: läuft nur mit
-            attackAnim = { 'melee@unarmed@streamed_variations', 'plyr_takedown_front_slap', 1200 },
-            skin = [[{"neck_thickness":0,"blush_1":0,"eyebrows_3":0,"torso_2":0,"torso_1":620,"jaw_1":5,"chin_3":0,"lipstick_3":0,"hair_color_2":34,"nose_4":2,"lipstick_2":0,"helmet_2":0,"eyebrows_5":0,"beard_3":29,"bags_1":0,"mask_2":0,"chest_2":0,"chin_1":0,"chest_1":0,"complexion_1":0,"beard_2":
+    -- F5 → VIP → Haustier → Zusammen tanzen (Tiere mit dance = true, X bricht ab)
+    PetDance = {
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"doors":{"url":"https://discord.com/api/webhooks/1559665847771988080/***","webhookId":"1559665847771988080","channelId":"1559665845330907296"},"poster":{"url":"https://discord.com/api/webhooks/1560007815156998144/***","webhookId":"1560007815156998144","channelId":"1560007812342489120"}
+{"updatedAt":"2026-12-28T20:11:19Z","webhooks":{"freecam_photo":{"url":"https://discord.com/api/webhooks/1551520460649406564/***","webhookId":"1551520460649406564","channelId":"1551519788675768410"},"charsystem":{"url":"https://discord.com/api/webhooks/1579573034908393602/***","webhookId":"15795730
```
`~ resources/[selfcode]/rmc_core/server/vip.lua`
```diff
+-- ============================================================ Haustier: mit einer anderen Person tanzen
+-- Ohne Zustimmung der gefragten Person passiert nichts.
+
+local DANCERS = {}
+for _, p in ipairs(C.Pets or {}) do
+    if p.dance then DANCERS[joaat(p.model)] = p.label end
+end
+
+local asks = {}         -- [gefragte Person] = { from, netId, expires }
+local dances = {}       -- [Besitzer] = { target, netId, expires }
```

## 2026-12-28 20:21 Uhr
**+0** neu · **~12** geändert · **-25** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[esx_addons]/EasyAdmin/html/style.css`
```diff
+    --u: clamp(7px, 0.944vh, 20.4px);   /* Menügröße: 1.111vh = 100 %, 0.944vh = 85 % */
+    font-size: calc(var(--u) * 1.6);
```
`~ resources/[selfcode]/rmc_core/client/extras.lua`
```diff
-    rmc_core – Extras (Client): Laufstil, Tempolimit, Motor, Türen
+    rmc_core – Extras (Client): Tempolimit, Motor, Türen
-
-RmcExtras.WALKS = {
-    { id = 'none', label = 'Normal' },
-    { id = 'move_m@confident', label = 'Selbstbewusst' },
-    { id = 'move_m@business@a', label = 'Geschäftlich' },
-    { id = 'move_m@gangster@generic', label = 'Gangster' },
-    { id = 'move_m@swagger', label = 'Lässig' },
-    { id = 'move_m@tough_guy@', label = 'Harter Kerl' },
```
`~ resources/[selfcode]/rmc_core/client/personalmenu.lua`
```diff
-Pages.walk = function()
-    local current = RmcExtras.walk()
-    local items = {}
-    for _, style in ipairs(RmcExtras.WALKS) do
-        items[#items + 1] = { id = style.id, label = style.label, active = current == style.id or nil, keep = true,
-            run = function() RmcExtras.setWalk(style.id) end }
-    end
-    return 'Laufstil', items
-end
-
```
`~ resources/[selfcode]/rmc_core/client/vip.lua`
```diff
-local pet = nil -- { index, ped, waiting }
+local pet = nil -- { index, ped, waiting, waitPos, attack, trail, move, stopped }
+local PET_GROUP = joaat('RMC_PET')
+        NetworkRequestControlOfEntity(pet.ped)
-    if pet then pet.ped = nil end
+    if pet then pet.ped, pet.move, pet.attack = nil, nil, nil end
-local function follow()
-    if not pet or not pet.ped then return end
-    ClearPedTasks(pet.ped)
-    TaskFollowToOffsetOfEntity(pet.ped, PlayerPedId(), 0.7, -0.9, 0.0, 5.0, -1, 1.5, true)
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
-    -- Neue Tiere einfach ergänzen (sitDict = Sitz-Animation, optional)
+    -- Neue Tiere einfach ergänzen (sitDict = Sitz-Animation, attack = true: darf angreifen)
-        { label = 'Rottweiler',   model = 'a_c_rottweiler', sitDict = 'creatures@rottweiler@amb@world_dog_sitting@base' },
+        { label = 'Rottweiler',   model = 'a_c_rottweiler', sitDict = 'creatures@rottweiler@amb@world_dog_sitting@base', attack = true },
+        { label = 'Affe',         model = 'a_c_chimp', attack = true,
+            attackAnim = { 'melee@unarmed@streamed_variations', 'plyr_takedown_front_slap', 1200 } },
+        -- Mensch mit eigenem Aussehen: skin = JSON aus users.skin (männlich mp_m_freemode_01, weiblich mp_f_freemode_01)
+        { label = 'Fabsi',        model = 'mp_m_freemode_01', attack = true,    -- false: läuft nur mit
+            attackAnim = { 'melee@unarmed@streamed_variations', 'plyr_takedown_front_slap', 1200 },
+            skin = [[{"neck_thickness":0,"blush_1":0,"eyebrows_3":0,"torso_2":0,"torso_1":620,"jaw_1":5,"chin_3":0,"lipstick_3":0,"hair_color_2":34,"nose_4":2,"lipstick_2":0,"helmet_2":0,"eyebrows_5":0,"beard_3":29,"bags_1":0,"mask_2":0,"chest_2":0,"chin_1":0,"chest_1":0,"complexion_1":0,"beard_2":
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"joinleave":{"channelId":"1570427413605781594","webhookId":"1570427416076091415","url":"https://discord.com/api/webhooks/1570427416076091415/***"},"me":{"channelId":"1513950191936344245","webhookId":"1513950212480307490","url":"https://discord.com/api/webhooks/1513950212480307490/***"}
+{"webhooks":{"doors":{"url":"https://discord.com/api/webhooks/1559665847771988080/***","webhookId":"1559665847771988080","channelId":"1559665845330907296"},"poster":{"url":"https://discord.com/api/webhooks/1560007815156998144/***","webhookId":"1560007815156998144","channelId":"1560007812342489120"}
```
`~ resources/[selfcode]/rmc_core/html/photo/personalmenu.css`
```diff
-    --u: clamp(8px, 1.111vh, 24px);
+    --u: clamp(7px, 0.944vh, 20.4px);   /* Menügröße: 1.111vh = 100 %, 0.944vh = 85 % */
```
`~ resources/[selfcode]/rmc_core/html/photo/personalmenu.js`
```diff
-        'footprints': '<path d="M4 16v-2.38C4 11.5 2.97 10.5 3 8c.03-2.72 1.49-6 4.5-6C9.37 2 10 3.8 10 5.5c0 3.11-2 5.66-2 8.68V16a2 2 0 1 1-4 0"/><path d="M20 20v-2.38c0-2.12 1.03-3.12 1-5.62-.03-2.72-1.49-6-4.5-6C14.63 6 14 7.8 14 9.5c0 3.11 2 5.66 2 8.68V20a2 2 0 1 0 4 0"/><path d="M16 17h4"/><
```
`~ resources/[selfcode]/rmc_core/server/arkser_config.lua`
```diff
-    ApiKey = 'TPVx6kd4se4SGifp58XFKj3paawpiNSj',
+    ApiKey = '',
```
`~ resources/[selfcode]/rmc_core/server/vip.lua`
```diff
+-- ============================================================ Haustier: Angriff auf Spieler
+-- Schaden gibt es nur, wenn der Angreifer laut Server wirklich neben dem Opfer steht.
+
+local PA = C.PetAttack or {}
+local ATTACKERS = {}
+for _, p in ipairs(C.Pets or {}) do
+    if p.attack then ATTACKERS[joaat(p.model)] = p.label end
+end
+
+local attacks = {}        -- [source] = { target, netId, bites, last, expires }
```
`− resources/[esx_addons]/EasyAdmin/LICENSE.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/bot.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/chat_bridge.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/announce.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/ban.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/baninfo.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/cleanup.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/freeze.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/kick.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/mute.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/playerinfo.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/playerlist.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/refreshperms.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/screenshot.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/slap.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/unban.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/unfreeze.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/unmute.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/commands/warn.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/functions.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/logging.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/player_events.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/reports.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/roles.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dist/server_status.js`
```diff
- Gelöscht
```

## 2026-12-28 19:21 Uhr
**+17** neu · **~20** geändert · **-104** gelöscht
`+ resources/[esx_addons]/EasyAdmin/html/app.js`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/html/fonts/LICENSE.txt`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/html/fonts/barlow-600-ext.woff2`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/html/fonts/barlow-600.woff2`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/html/fonts/barlow-condensed-700-ext.woff2`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/html/fonts/barlow-condensed-700.woff2`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/html/index.html`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/html/logo.webp`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/html/menu.lua`
```diff
+ Neue Datei
```
`+ resources/[esx_addons]/EasyAdmin/html/style.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/client/eingabe.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/client/extras.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/client/vip.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/eingabe.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/eingabe.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/extras.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/vip.lua`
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
`~ resources/[esx_addons]/EasyAdmin/client/admin_client.lua`
```diff
-		if playerMenus[tostring(player)].menu then
+		if playerMenus[tostring(player)] and playerMenus[tostring(player)].menu then
-		if playerMenus[tostring(player)].menu then
+		if playerMenus[tostring(player)] and playerMenus[tostring(player)].menu then
-					-- draw text
-					SetTextFont(2)
-					SetTextColour(255, 255, 255, 200)
-					SetTextProportional(1)
-					SetTextScale(0.0, 0.6)
-					SetTextDropshadow(0, 0, 0, 0, 255)
```
`~ resources/[esx_addons]/EasyAdmin/client/gui_c.lua`
```diff
-showLicenses = false
-RedM = false
-	button = "none",
-	table.insert(SlapAmount,i)
+	table.insert(SlapAmount,i*10)
-function handleOrientation(orientation)
-	if orientation == "right" then
-		return 1300-menuWidth
-	elseif orientation == "middle" then
-		return 730
```
`~ resources/[esx_addons]/EasyAdmin/fxmanifest.lua`
```diff
-games {"rdr3","gta5"}
+game "gta5"
-description 'EasyAdmin - Admin Menu for FiveM & RedM'
+description 'EasyAdmin - Admin Menu for FiveM (Redmoon-Oberfläche)'
-rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
-    "dependencies/NativeUI.lua",
-    "dependencies/NativeUI-rdr3.lua",
-    "dependencies/Controls.lua",
+    "html/menu.lua", -- ersetzt NativeUI, muss vor den anderen laden
-ui_page "dependencies/nui/index.html"
```
`~ resources/[esx_addons]/EasyAdmin/language/de.json`
```diff
-    "kickplayer": "Spieler Kicken",
-    "banplayer": "Spieler Bannen",
+    "kickplayer": "Spieler kicken",
+    "banplayer": "Spieler bannen",
-    "kickreasonguide": "Kick Grund angeben.",
+    "kickreasonguide": "Grund für den Kick angeben.",
-    "banreasonguide": "Bann Grund angeben.",
-    "banlength": "Bann Länge",
+    "banreasonguide": "Grund für den Bann angeben.",
+    "banlength": "Bann-Länge",
```
`~ resources/[esx_addons]/EasyAdmin/language/en.json`
```diff
-    "banlistshowtype": "~h~Banlist:~h~ Show Type",
-    "unbanreasons": "Reasons",
-    "unbanlicenses": "Licenses",
-    "banlistshowtypeguide": "Toggle Between Ban Reasons or Identifiers in the 'Unban Player' Menu.\nRequires Reopening.",
-    "godmodedetected": "Godmode: ~r~Detected~w~",
-    "godmodenotdetected": "Godmode: ~g~None Detected~w~",
-    "antiragdoll": "~r~Anti-Ragdoll~w~",
-    "exitspectator": "Press E to exit spectator mode",
+    "exitspectator": "[E] Stop spectating",
-    "menuOrientation": "Menu Orientation",
```
`~ resources/[esx_addons]/EasyAdmin/plugins/entitylaser/laser_client.lua`
```diff
-local function drawText2D(text, x, y, scale)
-	SetTextFont(4)
-	SetTextScale(0.0, scale)
-	SetTextColour(255, 255, 255, 230)
-	SetTextOutline()
-	SetTextCentre(true)
-	BeginTextCommandDisplayText("STRING")
-	AddTextComponentSubstringPlayerName(text)
-	EndTextCommandDisplayText(x, y)
+local lastHud = nil
```
`~ resources/[esx_addons]/EasyAdmin/plugins/ox_inventory/oxinv_client.lua`
```diff
-	local itemName = displayKeyboardInput("FMMC_KEY_TIP8", "", 64)
+	local itemName = displayKeyboardInput(GetLocalisedText("uiitemname"), "", 64)
-	local amountInput = displayKeyboardInput("FMMC_KEY_TIP8", "1", 5)
+	local amountInput = displayKeyboardInput(GetLocalisedText("uiamount"), "1", 5)
-		local name = displayKeyboardInput("FMMC_KEY_TIP8", "", 100)
+		local name = displayKeyboardInput(GetLocalisedText("uistashname"), "", 100)
-		local owner = displayKeyboardInput("FMMC_KEY_TIP8", "", 100) or ""
+		local owner = displayKeyboardInput(GetLocalisedText("uistashowner"), "", 100) or ""
```
`~ resources/[esx_addons]/EasyAdmin/server/admin_server.lua`
```diff
-		if RedM then
-			-- give player the right settings to work with
-			local key = GetConvar("ea_defaultKey", "none")
-			
-			TriggerClientEvent("EasyAdmin:SetSetting", source, "button", key)
-		end
-		
-		if GetConvar("ea_alwaysShowButtons", "false") == "true" then
-			TriggerClientEvent("EasyAdmin:SetSetting", source, "forceShowGUIButtons", true)
-		else
```
`~ resources/[esx_addons]/EasyAdmin/server/commands.lua`
```diff
-Citizen.CreateThread(function()
-	RegisterCommand("ea_generateSupportFile", function(source, args, rawCommand)
-		if DoesPlayerHavePermission(source, "server") then
-			print("SupportFile is no longer supported, please use eaDiag instead.")
-		end
-	end, false)
-	
-end)
-
```
`~ resources/[esx_addons]/EasyAdmin/shared/util_shared.lua`
```diff
+---Öffnet das Eingabefenster und wartet auf die Eingabe.
+---title darf ein GTA-Label oder normaler Text sein. Bei den alten Standard-Labels
+---heißt das Fenster wie der Menüeintrag, von dem aus es geöffnet wurde.
-	keyboardResult, keyboardState = nil
-	local label = GetLabelText(title)
+	keyboardResult, keyboardState = nil, nil
+
+	local label, hint = title or "", nil
+	if label == "" or string.find(label, "^FMMC_") then
+		label, hint = GetSelectedMenuItemInfo()
```
`~ resources/[selfcode]/rmc_core/client/personalmenu.lua`
```diff
-                    if entry.command then ExecuteCommand(entry.command) else TriggerEvent(entry.event) end
+                    local values = {}
+                    if entry.input then
+                        values = RmcEingabe(entry.label or '', entry.input)
+                        if not values then return end
+                    end
+                    if not entry.command then return TriggerEvent(entry.event, table.unpack(values, 1, #(entry.input or {}))) end
+                    local parts = { entry.command }
+                    for n = 1, #(entry.input or {}) do
+                        -- Zeichen entfernen, die einen zweiten Befehl starten könnten
```
`~ resources/[selfcode]/rmc_core/client/plz.lua`
```diff
-local postalBlip = nil
-local function markPostal(code, pos)
-    if postalBlip and DoesBlipExist(postalBlip) then
-        RemoveBlip(postalBlip)
-        postalBlip = nil
-    end
-
+-- Normaler Wegpunkt: verschwindet beim Ankommen und lässt sich auf der Karte entfernen
+local function markPostal(pos)
-
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
-    BlipSprite = 8,
-    BlipColour = 3,
-    BlipScale = 0.9,
-    -- Eigene Einträge, z. B. VIP. command = Chat-Befehl ohne „/“ oder event = Client-Event
+    -- Eigene Einträge. command = Chat-Befehl ohne „/“ oder event = Client-Event
-        -- { label = 'VIP', icon = 'crown', command = 'vip' },
+        -- Mit input fragt das Menü erst nach Zahlen oder Namen und hängt sie an den Befehl an:
+        -- { label = 'Aktion beschreiben', icon = 'message-circle', command = 'me', page = 'extras',
+        --   input = { { type = 'input', label = 'Was machst du?', required = true, max = 80 } } },
+-- ====== VIP (F5 → VIP) ======
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-28T17:17:31Z","webhooks":{"support":{"url":"https://discord.com/api/webhooks/1552971101741654046/***","channelId":"1552971099317211136","webhookId":"1552971101741654046"},"charsystem":{"url":"https://discord.com/api/webhooks/15795730349083936
+{"webhooks":{"joinleave":{"channelId":"1570427413605781594","webhookId":"1570427416076091415","url":"https://discord.com/api/webhooks/1570427416076091415/***"},"me":{"channelId":"1513950191936344245","webhookId":"1513950212480307490","url":"https://discord.com/api/webhooks/1513950212480307490/***"}
```
`~ resources/[selfcode]/rmc_core/fxmanifest.lua`
```diff
+    'html/photo/eingabe.js',
+    'html/photo/eingabe.css',
```
`~ resources/[selfcode]/rmc_core/html/photo/index.html`
```diff
+    <link rel="stylesheet" href="eingabe.css" />
+    <script src="eingabe.js"></script>
```
`~ resources/[selfcode]/rmc_core/html/photo/personalmenu.js`
```diff
+        'paw-print': '<circle cx="11" cy="4" r="2"/><circle cx="18" cy="8" r="2"/><circle cx="20" cy="16" r="2"/><path d="M9 10a5 5 0 0 1 5 5v3.5a3.5 3.5 0 0 1-6.84 1.045q-.64-2.065-2.7-2.705A3.5 3.5 0 0 1 5.5 10Z"/>',
+        'lightbulb': '<path d="M15 14c.2-1 .7-1.7 1.5-2.5 1-.9 1.5-2.2 1.5-3.5A6 6 0 0 0 6 8c0 1 .2 2.2 1.5 3.5.7.7 1.3 1.5 1.5 2.5"/><path d="M9 18h6"/><path d="M10 22h4"/>',
+        'rocket': '<path d="M12 15v5s3.03-.55 4-2c1.08-1.62 0-5 0-5"/><path d="M4.5 16.5c-1.5 1.26-2 5-2 5s3.74-.5 5-2c.71-.84.7-2.13-.09-2.91a2.18 2.18 0 0 0-2.91-.09"/><path d="M9 12a22 22 0 0 1 2-3.95A12.88 12.88 0 0 1 22 2c0 2.72-.78 7.5-6 11a22.4 22.4 0 0 1-4 2z"/><path d="M9 12H4s.55-3.03 2-4
+        'power': '<path d="M12 2v10"/><path d="M18.4 6.6a9 9 0 1 1-12.77.04"/>',
+        'door-open': '<path d="M10 21H2"/><path d="M10 3H7a2 2 0 0 0-2 2v16"/><path d="M14 12h.01"/><path d="M19 21V5a2 2 0 0 0-1.675-1.974l-6.163-1.013A1 1 0 0 0 10 3v18a1 1 0 0 0 1.124.992z"/><path d="M22 21h-3"/>',
+        'footprints': '<path d="M4 16v-2.38C4 11.5 2.97 10.5 3 8c.03-2.72 1.49-6 4.5-6C9.37 2 10 3.8 10 5.5c0 3.11-2 5.66-2 8.68V16a2 2 0 1 1-4 0"/><path d="M20 20v-2.38c0-2.12 1.03-3.12 1-5.62-.03-2.72-1.49-6-4.5-6C14.63 6 14 7.8 14 9.5c0 3.11 2 5.66 2 8.68V20a2 2 0 1 0 4 0"/><path d="M16 17h4"/><
+        'dices': '<rect width="12" height="12" x="2" y="10" rx="2" ry="2"/><path d="m17.92 14 3.5-3.5a2.24 2.24 0 0 0 0-3l-5-4.92a2.24 2.24 0 0 0-3 0L10 6"/><path d="M6 18h.01"/><path d="M10 14h.01"/><path d="M15 6h.01"/><path d="M18 9h.01"/>',
+        'coins': '<path d="M13.744 17.736a6 6 0 1 1-7.48-7.48"/><path d="M15 6h1v4"/><path d="m6.134 14.768.866-.5 2 3.464"/><circle cx="16" cy="8" r="6"/>',
+        'house': '<path d="M15 21v-8a1 1 0 0 0-1-1h-4a1 1 0 0 0-1 1v8"/><path d="M3 10a2 2 0 0 1 .709-1.528l7-6a2 2 0 0 1 2.582 0l7 6A2 2 0 0 1 21 10v9a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/>',
```
`~ resources/[selfcode]/rmc_core/server/arkser_config.lua`
```diff
-    ApiKey = '',
+    ApiKey = 'TPVx6kd4se4SGifp58XFKj3paawpiNSj',
```
`− resources/[esx_addons]/EasyAdmin/.gitattributes`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/.github/ISSUE_TEMPLATE/bug_report.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/.github/ISSUE_TEMPLATE/feature_request.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/.github/ISSUE_TEMPLATE/support-.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/.github/ISSUE_TEMPLATE/z_other.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/.github/dependabot.yml`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/.github/issue-close-app.yml`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/.github/workflows/build-bot.yml`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/.github/workflows/close-empty-issues.yml`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/.github/workflows/lint.yml`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/.github/workflows/preprelease.yml`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/.github/workflows/stale.yml`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/.gitignore`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/README.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/Controls.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/NativeUI-rdr3.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/NativeUI.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/images/banner-eoa.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/images/banner-gradient.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/images/banner-hardadmin.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/images/banner-logo.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/images/logo-eoa.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/images/logo-hardadmin.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/images/pl_badge_contr.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/images/pl_badge_dev.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/images/pride.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/images/small-logo-bg.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/images/small-logo.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/images/ukraine.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/nui/index.html`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/nui/input/shadow.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/dependencies/nui/input/style.css`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/.readthedocs.yaml`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/README.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/assets/configurecommand.gif`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/assets/discordappcreation.gif`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/assets/discorddevmode.gif`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/assets/favicon.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/assets/keybind.gif`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/assets/logo.png`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/assets/supportfile_discord.gif`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/assets/translating.gif`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/backups.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/commands.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/config.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/discord-screenshots.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/discordbot.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/index.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/install.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/keybind.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/permissions.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/plugins.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/reminders.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/shortcuts.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/steamapikey.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/stylesheets/extra.css`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/translating.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/troubleshooting.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/updating.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/docs/webhook.md`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/mkdocs.yml`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/docs/requirements.txt`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/language/es.json`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/language/fr.json`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/language/it.json`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/language/nl.json`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/language/pl.json`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/plugins/.gitkeep`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/plugins/eadiag/eadiag_server.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/plugins/example_client.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/plugins/example_server.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/plugins/example_shared.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/plugins/notifications/mythic-notify_client.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/plugins/notifications/pNotify_client.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/plugins/notifications/t-notify_client.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/server/permission_editor.lua`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/bot.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/chat_bridge.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/announce.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/ban.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/baninfo.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/cleanup.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/freeze.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/kick.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/mute.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/playerinfo.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/playerlist.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/refreshperms.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/screenshot.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/slap.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/unban.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/unfreeze.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/unmute.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/commands/warn.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/functions.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/logging.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/player_events.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/reports.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/roles.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/bot/server_status.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/build.js`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/eslint.config.mjs`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/package-lock.json`
```diff
- Gelöscht
```
`− resources/[esx_addons]/EasyAdmin/src/package.json`
```diff
- Gelöscht
```

## 2026-12-28 18:21 Uhr
**+15** neu · **~22** geändert · **-0** gelöscht
`+ resources/[manuell_start]/oxmysql/LICENSE`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/oxmysql/README.md`
```diff
+ Neue Datei
```
`+ resources/[manuell_start]/oxmysql/lib/Builder.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/fonts/LICENSE.txt`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/fonts/barlow-500.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/fonts/barlow-600-ext.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/fonts/barlow-600.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/fonts/barlow-condensed-700-ext.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/fonts/barlow-condensed-700.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_charsystem/html/img/logo.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/client/personalmenu.lua.bak-menu-20261228`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/logo.webp`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/personalmenu.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/personalmenu.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/personalmenu.lua`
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
`~ resources/[manuell_start]/ox_lib/dist/server/server.js`
```diff
+// src/framework/common.ts
+const frameworks = {
+	es_extended: ["users", "identifier"],
+	qbx_core: ["players", "citizenid"],
+	"qb-core": ["players", "citizenid"],
+	ox_core: ["characters", "charId"]
+};
+const framework = {
+	name: Object.keys(frameworks).find((name) => {
+		return GetResourceState(name) !== "missing";
```
`~ resources/[manuell_start]/ox_lib/fxmanifest.lua`
```diff
-version '3.43.1'
+version '3.43.2'
```
`~ resources/[manuell_start]/oxmysql/dist/build.js`
```diff
-// node_modules/lru.min/lib/index.js
+// node_modules/sql-escaper/lib/index.js
-  "node_modules/lru.min/lib/index.js"(exports3) {
+  "node_modules/sql-escaper/lib/index.js"(exports3) {
-    exports3.createLRU = void 0;
-    var createLRU = /* @__PURE__ */ __name((options) => {
-      let { max } = options;
-      if (!(Number.isInteger(max) && max > 0))
-        throw new TypeError("`max` must be a positive integer");
-      let size = 0;
```
`~ resources/[manuell_start]/oxmysql/fxmanifest.lua`
```diff
-version '2.14.4'
+version '2.15.0'
```
`~ resources/[manuell_start]/oxmysql/lib/MySQL.lua`
```diff
+
+return MySQL
```
`~ resources/[selfcode]/rmc_charsystem/config.lua`
```diff
-    accentColor = '#B04DFF',
+    accentColor = '#E4C48A',
```
`~ resources/[selfcode]/rmc_charsystem/fxmanifest.lua`
```diff
+    'html/fonts/*.woff2',
+    'html/img/*.webp',
```
`~ resources/[selfcode]/rmc_charsystem/html/css/execution.css`
```diff
-    letter-spacing: 0.25em;
-    color: rgba(255, 60, 60, 0.85);
-    text-shadow: 0 0 0.6vh rgba(255, 0, 0, 0.6);
+    letter-spacing: 0.08em;
+    color: #ee7a68;
-    background: #e3142b;
-    box-shadow: 0 0 1.5vh rgba(227, 20, 43, 0.8);
+    background: var(--moon);
-    font-size: 7.5vh;
-    font-weight: 800;
```
`~ resources/[selfcode]/rmc_charsystem/html/css/fonts.css`
```diff
-/* Outfit (SIL Open Font License) from Google Fonts. Without internet the UI falls back to Segoe UI / sans-serif. */
-@import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;800&display=swap');
+/* Barlow + Barlow Condensed (SIL Open Font License, siehe fonts/LICENSE.txt). Liegen lokal, kein Internet nötig. */
+@font-face { font-family: 'Barlow'; font-weight: 500; src: url('../fonts/barlow-500.woff2') format('woff2'); }
+@font-face { font-family: 'Barlow'; font-weight: 600; src: url('../fonts/barlow-600.woff2') format('woff2'); }
+@font-face { font-family: 'Barlow'; font-weight: 600; src: url('../fonts/barlow-600-ext.woff2') format('woff2'); unicode-range: U+0100-02AF, U+1E00-1EFF; }
+@font-face { font-family: 'Barlow Condensed'; font-weight: 700; src: url('../fonts/barlow-condensed-700.woff2') format('woff2'); }
+@font-face { font-family: 'Barlow Condensed'; font-weight: 700; src: url('../fonts/barlow-condensed-700-ext.woff2') format('woff2'); unicode-range: U+0100-02AF, U+1E00-1EFF; }
```
`~ resources/[selfcode]/rmc_charsystem/html/css/intro.css`
```diff
-    font-family: 'Outfit', 'Segoe UI', sans-serif;
+    font-family: var(--body);
-    font-size: 1.15vh;
+    font-size: 1.7vh;
-    letter-spacing: .35em;
-    text-transform: uppercase;
-    filter: brightness(1.25);
+    text-shadow: 0 0 .4vh #000;
-/* short lines left and right of the speaker */
-#intro .in-who:not(:empty)::before,
```
`~ resources/[selfcode]/rmc_charsystem/html/css/style.css`
```diff
+/* rmc_charsystem – Redmoon City
+   Dunkle Tafel mit Gold, die Registrierung ist eine Einreisekarte aus Papier.
+   Maße in rem: 1rem = 10px bei 900px Bildschirmhöhe, skaliert mit der Auflösung. */
+
-    --accent: #b04dff;
-    --text: #ffffff;
-    --muted: rgba(255, 255, 255, 0.72);
-    --panel: rgba(12, 16, 26, 0.72);
-    --border: rgba(255, 255, 255, 0.14);
-    --danger: #ff5c6c;
```
`~ resources/[selfcode]/rmc_charsystem/html/index.html`
```diff
-<html lang="en">
+<html lang="de">
-    <link rel="stylesheet" href="css/fonts.css?v=152">
-    <link rel="stylesheet" href="css/style.css?v=152">
-    <link rel="stylesheet" href="css/intro.css?v=152">
-    <link rel="stylesheet" href="css/execution.css?v=152">
+    <link rel="stylesheet" href="css/fonts.css?v=202">
+    <link rel="stylesheet" href="css/style.css?v=202">
+    <link rel="stylesheet" href="css/intro.css?v=202">
+    <link rel="stylesheet" href="css/execution.css?v=202">
```
`~ resources/[selfcode]/rmc_charsystem/html/js/app.js`
```diff
+    $('regIssuer').textContent = CONFIG.serverName || '';
+// long names shrink onto one line instead of breaking in the middle of a word
+function setFitted(id, text, maxChars) {
+    const node = $(id);
+    node.textContent = text ?? '';
+    const length = node.textContent.length;
+    node.style.fontSize = '';
+    if (length > maxChars) node.style.fontSize = `${parseFloat(getComputedStyle(document.documentElement).fontSize) * (id === 'lastname' ? 7 : 3.4) * maxChars / length}px`;
+}
+
```
`~ resources/[selfcode]/rmc_charsystem/locales/de.lua`
```diff
-    reg_title = 'Deine Identität',
+    reg_title = 'Einreisekarte',
```
`~ resources/[selfcode]/rmc_core/client/personalmenu.lua`
```diff
+-- PERSONALMENÜ (eigene Oberfläche: html/photo/personalmenu.js + .css)
-
-local MENU_NS    = 'rmc_core'
-local MENU_ALIGN = 'left'
-
-local OpenMainMenu, OpenPersonalienMenu, OpenSettingsMenu, OpenVehicleMenu, OpenGpsMenu, OpenHydraulikMenu
-
-local function OnOff(state)
-    return state and 'AN' or 'AUS'
-end
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
+-- ====== PERSONALMENÜ (F5) ======
+Config.PersonalMenu = {
+    -- „Rechnungen“ öffnet die Übersicht von okokBilling. Command hat Vorrang vor Event.
+    -- Öffnet sich nichts: hier den Befehl aus der okokBilling-Config eintragen, z. B. Command = 'invoices'
+    Invoices = {
+        Enabled = true,
+        Resource = 'okokBilling',
+        Command = nil,
+        Event = 'okokBilling:ToggleMyInvoices',
+    },
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-28T16:13:50Z","webhooks":{"charsystem":{"webhookId":"1579573034908393602","url":"https://discord.com/api/webhooks/1579573034908393602/***","channelId":"1579573031792148490"},"esx":{"webhookId":"1557386326951592027","url":"https://discord.com/
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-28T17:17:31Z","webhooks":{"support":{"url":"https://discord.com/api/webhooks/1552971101741654046/***","channelId":"1552971099317211136","webhookId":"1552971101741654046"},"charsystem":{"url":"https://discord.com/api/webhooks/15795730349083936
```
`~ resources/[selfcode]/rmc_core/fxmanifest.lua`
```diff
+    'html/photo/personalmenu.js',
+    'html/photo/personalmenu.css',
+    'html/photo/logo.webp',
```
`~ resources/[selfcode]/rmc_core/html/photo/index.html`
```diff
+    <link rel="stylesheet" href="personalmenu.css" />
+    <script src="personalmenu.js"></script>
```
`~ resources/[selfcode]/rmc_core/server/arkser_config.lua`
```diff
-    ApiKey = 'TPVx6kd4se4SGifp58XFKj3paawpiNSj',
+    ApiKey = '',
```

## 2026-12-28 17:20 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"poster":{"url":"https://discord.com/api/webhooks/1560007815156998144/***","webhookId":"1560007815156998144","channelId":"1560007812342489120"},"me":{"url":"https://discord.com/api/webhooks/1513950212480307490/***","webhookId":"1513950212480307490","c
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-28T16:13:50Z","webhooks":{"charsystem":{"webhookId":"1579573034908393602","url":"https://discord.com/api/webhooks/1579573034908393602/***","channelId":"1579573031792148490"},"esx":{"webhookId":"1557386326951592027","url":"https://discord.com/
```

## 2026-12-28 15:21 Uhr
**+5** neu · **~8** geändert · **-0** gelöscht
`+ resources/[selfcode]/rmc_core/client/passfoto.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/passfoto.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/passfoto.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/arkser_config.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/passfoto.lua`
```diff
+ Neue Datei
```
`~ resources/[selfcode]/rmc_core/client/freecam.lua`
```diff
-    if not active then enterFreecam() end
+    if not active and not RmcPhotoModeActive then enterFreecam() end
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
+-- Foto kommt vom Fotografen (Config.Passfoto). Enabled = false → wieder jsfour-idcard.
+-- ====== PASSFOTO (Fotograf für die Ausweise) ======
+-- NPC anklicken → Charakter geht auf seinen Platz → Foto machen → Upload zu Arkser/FiveManage.
+-- API-Key NUR serverseitig: server/arkser_config.lua (oder  set FIVEMANAGE_MEDIA_API_KEY "..."  in der server.cfg)
+Config.Passfoto = {
+    Enabled = true,
+    Npc = {
+        Coords = vector4(484.1715, -999.0852, 30.7095, 267.8978),
+        Model = 'a_m_m_paparazzi_01',
+        Scenario = 'WORLD_HUMAN_PAPARAZZI',
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-28T12:59:02Z","categoryId":"1551161549018759170","webhooks":{"esx_chat":{"channelId":"1557386335512305664","url":"https://discord.com/api/webhooks/1557386337580220497/***","webhookId":"1557386337580220497"},"sozialstunden":{"channelId":"1552971081491419187","url":"https://disc
+{"categoryId":"1551161549018759170","webhooks":{"poster":{"url":"https://discord.com/api/webhooks/1560007815156998144/***","webhookId":"1560007815156998144","channelId":"1560007812342489120"},"me":{"url":"https://discord.com/api/webhooks/1513950212480307490/***","webhookId":"1513950212480307490","c
```
`~ resources/[selfcode]/rmc_core/fxmanifest.lua`
```diff
+    'html/photo/passfoto.js',
+    'html/photo/passfoto.css',
```
`~ resources/[selfcode]/rmc_core/html/photo/dokumente.css`
```diff
-.d-photo { flex: none; width: 112px; height: 142px; overflow: hidden; border-radius: 6px; background: rgba(0, 0, 0, 0.12); }
-.d-photo img { width: 100%; height: 100%; object-fit: cover; object-position: center top; display: block; }
+.d-photo { position: relative; flex: none; width: 112px; height: 142px; overflow: hidden; border-radius: 6px; background: rgba(0, 0, 0, 0.12); }
+.d-photo img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; object-position: center top; display: block; }
```
`~ resources/[selfcode]/rmc_core/html/photo/dokumente.js`
```diff
-    // Mugshots kommen vom Client: nur echte Base64-Bilder zulassen
+    // Silhouette liegt immer darunter: sichtbar ohne Passfoto, beim Laden und bei Ladefehlern
-        let src = typeof doc.photo === 'string' ? doc.photo.trim() : '';
-        if (src && !src.startsWith('data:')) src = 'data:image/png;base64,' + src;
-        if (/^data:image\/(png|jpe?g|webp);base64,[A-Za-z0-9+/=\s]+$/.test(src)) {
-            return `<div class="d-photo"><img src="${src}" alt="" /></div>`;
-        }
-        return `<div class="d-photo"><svg viewBox="0 0 100 125"><circle cx="50" cy="48" r="21"/><path d="M10 125c0-32 17-47 40-47s40 15 40 47z"/></svg></div>`;
+        const src = typeof doc.photo === 'string' && /^https:\/\/[^\s"'<>]+$/.test(doc.photo) ? doc.photo : '';
+        const img = src ? `<img src="${esc(src)}" alt="" onerror="this.remove()" />` : '';
```
`~ resources/[selfcode]/rmc_core/html/photo/index.html`
```diff
+    <link rel="stylesheet" href="passfoto.css" />
+    <script src="passfoto.js"></script>
```
`~ resources/[selfcode]/rmc_core/server/dokumente.lua`
```diff
-    if type(GetMugshot) ~= 'function' then return nil end
-    local ok, row = pcall(GetMugshot, identifier)
-    return ok and row and row.base64_data or nil
+    -- Nur die Bild-URL (server/passfoto.lua); das Bild selbst lädt und cacht der Client vom CDN
+    if type(GetPassfoto) ~= 'function' then return nil end
+    local ok, url = pcall(GetPassfoto, identifier)
+    return ok and url or nil
-    -- Latent, weil das Foto (Base64) für ein normales Event zu groß sein kann
-    TriggerLatentClientEvent('rmc_core:dokument:show', receiver, 1000000, doc)
+    TriggerClientEvent('rmc_core:dokument:show', receiver, doc)
```
