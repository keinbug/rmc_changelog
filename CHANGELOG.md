# 📋 FiveM Changelog

Automatisch generiert aus `/home/FiveM` — stündlich aktualisiert.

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

## 2026-12-28 14:21 Uhr
**+7** neu · **~7** geändert · **-0** gelöscht
`+ resources/[selfcode]/rmc_core/client/dokumente.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/client/personalmenu.lua.bak-dokumente-20261228`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/dokumente.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/dokumente.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/fonts/barlow-600.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/fonts/barlow-condensed-700.woff2`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/dokumente.lua`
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
`~ resources/[selfcode]/rmc_core/client/personalmenu.lua`
```diff
+        if RmcOpenDocument then
+            RmcOpenDocument(docType or 'id', GetPlayerServerId(player))
+            return -- Rückmeldung kommt vom Server
+        end
+--- Eigenes Dokument ansehen (Karten: client/dokumente.lua, sonst jsfour-idcard)
+local function ViewOwnDocument(docType)
+    if RmcOpenDocument then
+        RmcOpenDocument(docType or 'id')
+        return
+    end
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
+-- ====== DOKUMENTE (F5 → Personalien) ======
+-- Eigene Karten für Personalausweis, Führerschein, Waffenschein, LSPD- und LSMD-Ausweis.
+-- Foto kommt aus Config.MugShot. Enabled = false → wieder jsfour-idcard.
+Config.Dokumente = {
+    Enabled = true,
+    City = 'Redmoon City',      -- steht oben rechts auf den Karten
+    ShowSeconds = 15,           -- danach schließt die Karte von selbst (Backspace geht immer)
+    ShowDistance = 3.0,         -- Abstand beim Zeigen (Meter)
+    -- Wohnort auf dem Personalausweis (Schlüssel wie in Config.Ausweis.Places)
+    Places = {
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-28T12:15:08Z","webhooks":{"support":{"channelId":"1552971099317211136","webhookId":"1552971101741654046","url":"https://discord.com/api/webhooks/1552971101741654046/***"},"einreise":{"channelId":"1552971085937381431","webhookId":"155297108832
+{"updatedAt":"2026-12-28T12:59:02Z","categoryId":"1551161549018759170","webhooks":{"esx_chat":{"channelId":"1557386335512305664","url":"https://discord.com/api/webhooks/1557386337580220497/***","webhookId":"1557386337580220497"},"sozialstunden":{"channelId":"1552971081491419187","url":"https://disc
```
`~ resources/[selfcode]/rmc_core/fxmanifest.lua`
```diff
+    'html/photo/dokumente.js',
+    'html/photo/dokumente.css',
+    'html/photo/fonts/*.woff2',
```
`~ resources/[selfcode]/rmc_core/html/photo/index.html`
```diff
+    <link rel="stylesheet" href="dokumente.css" />
+    <script src="dokumente.js"></script>
```

## 2026-12-28 13:21 Uhr
**+6** neu · **~8** geändert · **-54** gelöscht
`+ resources/[selfcode]/rmc_core/client/freecam.lua.bak-photo-20261228`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/client/saltychat_status.lua`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/saltychat.css`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/saltychat.js`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/html/photo/saltychat.png`
```diff
+ Neue Datei
```
`+ resources/[selfcode]/rmc_core/server/freecam_photo.lua.bak-photo-20261228`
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
`~ resources/[selfcode]/rmc_core/client/freecam.lua`
```diff
+local vehicleFrozen = false
+-- Foto: Upload-Daten werden beim Öffnen geholt, damit das Bild sofort beim Auslösen entsteht
+local uploading = false
+local uploadOpts = nil
+local pendingShot = false
+local shotId = 0
+local shotLockUntil = 0 -- solange steht die Kamera still
+local lastShotAt = nil
+
+-- Fahrzeuge, die ein anderer Spieler steuert, nie lokal bewegen/einfrieren:
```
`~ resources/[selfcode]/rmc_core/config.lua`
```diff
-            { name = 'MP_Bull_tox',   label = 'Rausch' },
+            { name = 'MP_Bull_tost',  label = 'Rausch' },
+            -- Weitere Film-Looks
+            { name = 'cinema_001',                  label = 'Kino 2' },
+            { name = 'NG_filmic06',                 label = 'Filmic 6' },
+            { name = 'NG_filmic07',                 label = 'Filmic 7' },
+            { name = 'NG_filmic08',                 label = 'Filmic 8' },
+            { name = 'NG_filmic09',                 label = 'Filmic 9' },
+            { name = 'NG_filmic10',                 label = 'Filmic 10' },
+            { name = 'NG_filmic11',                 label = 'Filmic 11' },
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"poster":{"webhookId":"1560007815156998144","channelId":"1560007812342489120","url":"https://discord.com/api/webhooks/1560007815156998144/***"},"support":{"webhookId":"1552971101741654046","channelId":"1552971099317211136","url":"https://discord.com/a
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-28T12:15:08Z","webhooks":{"support":{"channelId":"1552971099317211136","webhookId":"1552971101741654046","url":"https://discord.com/api/webhooks/1552971101741654046/***"},"einreise":{"channelId":"1552971085937381431","webhookId":"155297108832
```
`~ resources/[selfcode]/rmc_core/fxmanifest.lua`
```diff
+    'html/photo/saltychat.js',
+    'html/photo/saltychat.css',
+    'html/photo/saltychat.png',
```
`~ resources/[selfcode]/rmc_core/html/photo/index.html`
```diff
+    <link rel="stylesheet" href="saltychat.css" />
+    <script src="saltychat.js"></script>
```
`~ resources/[selfcode]/rmc_core/server/freecam_photo.lua`
```diff
+local shotAllowed = {}
-RegisterNetEvent('rmc_core:freecam:photo:begin', function()
+-- Beim Öffnen von /photo: Upload-Daten vorab holen, damit beim Auslösen
+-- keine Server-Laufzeit zwischen Tastendruck und Bild liegt.
+RegisterNetEvent('rmc_core:freecam:photo:prepare', function()
-        notify(src, 'error', 'Foto', 'Upload ist deaktiviert.')
+        TriggerClientEvent('rmc_core:freecam:photo:prepared', src, false, 'Upload ist deaktiviert.')
-        notify(src, 'error', 'Foto', 'Upload-Key fehlt (rmc_fotos_api_key).')
-        return
-    end
```
`− resources/[selfcode]/rmc_advent/client.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_advent/client_tree.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_advent/config.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_advent/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_advent/html/index.html`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_advent/html/script.js`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_advent/html/style.css`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_advent/server.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_advent/server_tree.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/client/main.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/config.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/html/app.js`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/html/index.html`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/aleutianxl.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/batic.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/benefacgt.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/brkout.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/caracara6x6.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/comets2c.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/emsbuffalo4.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/emscara.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/emspmp.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/killereuros.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/killerr8.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/killersentinel5.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/komodai.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/kurumac.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/mxls.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/nkscout.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/onx_poldom.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/patriots.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/patriots2.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/senhart.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/severo.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/sp1.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/sp4.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/sp8.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/spb.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/spb1.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/sultanrsv8.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/t20gtr.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/tempestafr.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/tgrcara.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/toros2.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/trubuffalo2widebody.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/trubuffalowidebody.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/umkbuffalowidebody.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/vigerozxwb.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/vigremake.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/xls_grovados.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/output/zx10r.webp`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/server/files.js`
```diff
- Gelöscht
```
`− resources/[selfcode]/rmc_carphotos/server/main.lua`
```diff
- Gelöscht
```

## 2026-12-28 10:20 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[okok]/okokBanking/transactions.json`
```diff
-    "char2:726b2e82f8613191a738a5158a2b2cd5c7dbeea1": [
+    "char1:66c02ef36d33a8fd6b8a8025e2fbb923addd21cb": [
-            "sender_identifier": "bank",
-            "value": 1,
-            "receiver_identifier": "char2:726b2e82f8613191a738a5158a2b2cd5c7dbeea1",
-            "sender_name": "Geldbörse",
-            "reason": "Einzahlung auf Bankkonto",
-            "type": "deposit",
-            "date": "2026/11/26 - 18:43:47",
-            "receiver_name": "Michael Auer"
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-27T23:00:39Z","categoryId":"1551161549018759170","webhooks":{"join":{"webhookId":"1552971091771924552","channelId":"1448120760391565352","url":"https://discord.com/api/webhooks/1552971091771924552/***"},"poster":{"webhookId":"1560007815156998144","channelId":"15600078123424891
+{"categoryId":"1551161549018759170","webhooks":{"poster":{"webhookId":"1560007815156998144","channelId":"1560007812342489120","url":"https://discord.com/api/webhooks/1560007815156998144/***"},"support":{"webhookId":"1552971101741654046","channelId":"1552971099317211136","url":"https://discord.com/a
```

## 2026-12-28 00:20 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
+            "backupTimestamp": 1798065779,
-            "backupTimestamp": 1797979140,
-            "backupFile": "banlist_23_39_22_12_2026.json",
-            "backupDate": "23_39_22_12_2026"
+            "backupDate": "23_42_23_12_2026",
+            "backupFile": "banlist_23_42_23_12_2026.json"
+            "backupTimestamp": 1798065904,
-            "backupTimestamp": 1797979265,
-            "backupFile": "banlist_23_41_22_12_2026.json",
-            "backupDate": "23_41_22_12_2026"
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"esx_paycheck":{"webhookId":"1557386357381533816","url":"https://discord.com/api/webhooks/1557386357381533816/***","channelId":"1557386352226598913"},"sozialstunden":{"webhookId":"1552971083731181709","url":"https://discord.com/api/webhooks/1552971083
+{"updatedAt":"2026-12-27T23:00:39Z","categoryId":"1551161549018759170","webhooks":{"join":{"webhookId":"1552971091771924552","channelId":"1448120760391565352","url":"https://discord.com/api/webhooks/1552971091771924552/***"},"poster":{"webhookId":"1560007815156998144","channelId":"15600078123424891
```

## 2026-12-27 18:20 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-27T09:01:19Z","webhooks":{"freecam_photo":{"webhookId":"1551520460649406564","url":"https://discord.com/api/webhooks/1551520460649406564/***","channelId":"1551519788675768410"},"esx":{"webhookId":"1557386326951592027","url":"https://discord.c
+{"categoryId":"1551161549018759170","webhooks":{"esx_paycheck":{"webhookId":"1557386357381533816","url":"https://discord.com/api/webhooks/1557386357381533816/***","channelId":"1557386352226598913"},"sozialstunden":{"webhookId":"1552971083731181709","url":"https://discord.com/api/webhooks/1552971083
```

## 2026-12-27 10:20 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"esx_paycheck":{"url":"https://discord.com/api/webhooks/1557386357381533816/***","channelId":"1557386352226598913","webhookId":"1557386357381533816"},"lager":{"url":"https://discord.com/api/webhooks/1551161582942158879/***","channelId":"15511615803249
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-27T09:01:19Z","webhooks":{"freecam_photo":{"webhookId":"1551520460649406564","url":"https://discord.com/api/webhooks/1551520460649406564/***","channelId":"1551519788675768410"},"esx":{"webhookId":"1557386326951592027","url":"https://discord.c
```

## 2026-12-27 00:20 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-    "lastBackup": 1798239068,
-            "backupTimestamp": 1797892592,
-            "backupDate": "23_36_21_12_2026",
-            "backupFile": "banlist_23_36_21_12_2026.json"
-        },
-        {
-            "backupTimestamp": 1797892717,
-            "id": 11,
-            "backupDate": "23_38_21_12_2026",
-            "backupFile": "banlist_23_38_21_12_2026.json"
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-26T17:00:55Z","webhooks":{"esx_useractions":{"webhookId":"1557386342755991582","channelId":"1557386339866120252","url":"https://discord.com/api/webhooks/1557386342755991582/***"},"troll":{"webhookId":"1552971107500433498","channelId":"1552971103910236172","url":"https://discor
+{"categoryId":"1551161549018759170","webhooks":{"esx_paycheck":{"url":"https://discord.com/api/webhooks/1557386357381533816/***","channelId":"1557386352226598913","webhookId":"1557386357381533816"},"lager":{"url":"https://discord.com/api/webhooks/1551161582942158879/***","channelId":"15511615803249
```

## 2026-12-26 18:20 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-26T09:00:42Z","webhooks":{"versicherung":{"channelId":"1535733166138990602","url":"https://discord.com/api/webhooks/1535733186921898004/***","webhookId":"1535733186921898004"},"default":{"channelId":"1551161550096699392","url":"https://discord.com/api/webhooks/1551161552537653
+{"updatedAt":"2026-12-26T17:00:55Z","webhooks":{"esx_useractions":{"webhookId":"1557386342755991582","channelId":"1557386339866120252","url":"https://discord.com/api/webhooks/1557386342755991582/***"},"troll":{"webhookId":"1552971107500433498","channelId":"1552971103910236172","url":"https://discor
```

## 2026-12-26 15:20 Uhr
**+0** neu · **~0** geändert · **-116** gelöscht
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/.fxap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/fxmanifest.lua`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/ipl_loader.lua`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/_manifest.ymf`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/ammunation/tstudio_qx_ammunation_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/ammunation/tstudio_qx_ammunation_mlo2.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/jurassic/johanni_jurassic_int.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/lacima/tstudio_jhn_vw_estate_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/lsia/turbosaif_lsia_int.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/mrpd/tstudio_mrpd_int.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/mrpd/tstudio_mrpd_int_garage.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pearls/tstudio_jhn_resort_int_pearls_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pearls/tstudio_jhn_resort_int_villa_l_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pearls/tstudio_jhn_resort_int_villa_s_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pillbox/johanni_pillbox_md_e01_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pillbox/johanni_pillbox_md_e02_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pillbox/johanni_pillbox_md_e03_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/pillbox/johanni_pillbox_md_eg_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_candystick01_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_candystick02_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_gift01_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_gift02_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_gift03_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_gift04_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_gift05_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_gift06_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_xmas_elf_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_xmas_nutcracker_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_xmas_pingiun_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_xmas_santa_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_asset_xmas_teddy_int.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/props/tstudio_legionsquare_xmas_asset_int.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/tropical_heights/johanni_skybar_lobby_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/tropical_heights/johanni_skybar_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/ushero/tstudio_jhn_ushero_lobby_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/ushero/tstudio_jhn_ushero_mlo.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/vmc/turbosaif_vmc_2floor_int.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/interiors/vmc/turbosaif_vmc_int.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ybn/tstudio_legionsquare_ext.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ybn/tstudio_legionsquare_xmas_frozenwater_col.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ybn/tstudio_mission_row_xmas_frozenwater_col.ybn`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ycd/clip@tstudio_legionsquare.ycd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_bazar01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_candystick01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_candystick02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_column01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_deer01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_deer02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_gift01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_gift02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_gift03.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_gift04.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_gift05.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_gift06.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_lamp01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_lamp02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_lantern01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_lantern02.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_lantern03.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_santa_sleigh.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_sign01.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_statue03.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_elf.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_gingerhouse.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_nutcracker.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_pingiun.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_santa.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_sleigh.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmas_teddy.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_asset_xmassign.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_ext_xmasheartl.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_ext_xmasheartr.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_ext_xmasletter2.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_ext_xmasletter5.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_lp.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_legionsquare_xmas_frozenwater.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_mission_row_xmas_frozenwater.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_parks_xmas_asset_gramophone.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_parks_xmas_asset_pillar_lights.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr/tstudio_parks_xmas_asset_text_lights.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr_gta_replacements/prop_palm_fan_03_a.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr_gta_replacements/prop_palm_fan_03_b.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr_gta_replacements/prop_palm_fan_03_c.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ydr_gta_replacements/prop_palm_fan_04_d.ydr`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_01.yft`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_01b.yft`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_02.yft`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_03.yft`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_03b.yft`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_03c.yft`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_03d.yft`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_03e.yft`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_streetlight_04.yft`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_traffic_01a.yft`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_traffic_01b.yft`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/yft_gta_replacements/prop_traffic_01d.yft`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/map1.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_legionsquare_ext.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_legionsquare_ext_bulbs.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_legionsquare_ext_lights.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_legionsquare_ext_props.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_lsextension_park1_bulbs.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_lsextension_park1_lights.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_lsextension_park2_bulbs.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_lsextension_park2_lights.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_mission_row_xmas_decorations_park01.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ymap/tstudio_mission_row_xmas_decorations_park02.ymap`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytd/tstudio_legionsquare_asset_santa_txt.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytd/tstudio_legionsquare_asset_txt.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytd/tstudio_legionsquare_xmas_asset_txt.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytd/tstudio_parks_xmas_txt.ytd`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytyp/tstudio_legionsquare_asset.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytyp/tstudio_legionsquare_asset_santa_sleigh.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytyp/tstudio_legionsquare_ext.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytyp/tstudio_legionsquare_xmas_asset.ytyp`
```diff
- Gelöscht
```
`− resources/[stream]/[mlo]/[tstudio]/tstudio_zaddon_xmas/stream/ytyp/tstudio_parks_xmas_assets.ytyp`
```diff
- Gelöscht
```

## 2026-12-26 10:20 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"esx_chat":{"channelId":"1557386335512305664","url":"https://discord.com/api/webhooks/1557386337580220497/***","webhookId":"1557386337580220497"},"adminjail":{"channelId":"1551161575690211428","url":"https://discord.com/api/webhooks/1551161578009796630/***","webhookId":"155116157800979
+{"updatedAt":"2026-12-26T09:00:42Z","webhooks":{"versicherung":{"channelId":"1535733166138990602","url":"https://discord.com/api/webhooks/1535733186921898004/***","webhookId":"1535733186921898004"},"default":{"channelId":"1551161550096699392","url":"https://discord.com/api/webhooks/1551161552537653
```

## 2026-12-26 00:20 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
+    "lastBackup": 1798239068,
-        {
-            "backupTimestamp": 1797805977,
-            "backupDate": "23_32_20_12_2026",
-            "backupFile": "banlist_23_32_20_12_2026.json",
-            "id": 11
-        },
-        {
-            "backupTimestamp": 1797806102,
-            "backupDate": "23_35_20_12_2026",
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-25T17:01:18Z","webhooks":{"hotdog":{"webhookId":"1474547103081566412","url":"https://discord.com/api/webhooks/1474547103081566412/***","channelId":"1474547082076622979"},"minijobs":{"webhookId":"1570426351809335326","url":"https://discord.com
+{"webhooks":{"esx_chat":{"channelId":"1557386335512305664","url":"https://discord.com/api/webhooks/1557386337580220497/***","webhookId":"1557386337580220497"},"adminjail":{"channelId":"1551161575690211428","url":"https://discord.com/api/webhooks/1551161578009796630/***","webhookId":"155116157800979
```

## 2026-12-25 18:20 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"faction":{"url":"https://discord.com/api/webhooks/1551161573194731652/***","webhookId":"1551161573194731652","channelId":"1551161570439208960"},"pepperspray":{"url":"https://discord.com/api/webhooks/1578547771214921769/***","webhookId":"1578547771214921769","channelId":"15785477690255
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-25T17:01:18Z","webhooks":{"hotdog":{"webhookId":"1474547103081566412","url":"https://discord.com/api/webhooks/1474547103081566412/***","channelId":"1474547082076622979"},"minijobs":{"webhookId":"1570426351809335326","url":"https://discord.com
```

## 2026-12-25 10:20 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"sozialstunden":{"url":"https://discord.com/api/webhooks/1552971083731181709/***","webhookId":"1552971083731181709","channelId":"1552971081491419187"},"basicneeds":{"url":"https://discord.com/api/webhooks/1552971931869777932/***","webhookId":"1552971931869777932","channelId":"141791768
+{"webhooks":{"faction":{"url":"https://discord.com/api/webhooks/1551161573194731652/***","webhookId":"1551161573194731652","channelId":"1551161570439208960"},"pepperspray":{"url":"https://discord.com/api/webhooks/1578547771214921769/***","webhookId":"1578547771214921769","channelId":"15785477690255
```

## 2026-12-25 06:20 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"esx_test":{"webhookId":"1557386332483887194","channelId":"1557386329686413342","url":"https://discord.com/api/webhooks/1557386332483887194/***"},"willkommen":{"webhookId":"1551161597853049005","channelId":"1551161595436990575","url":"https://discord.
+{"webhooks":{"sozialstunden":{"url":"https://discord.com/api/webhooks/1552971083731181709/***","webhookId":"1552971083731181709","channelId":"1552971081491419187"},"basicneeds":{"url":"https://discord.com/api/webhooks/1552971931869777932/***","webhookId":"1552971931869777932","channelId":"141791768
```

## 2026-12-25 00:20 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-            "backupDate": "23_29_19_12_2026",
-            "id": 11,
-            "backupTimestamp": 1797719349,
-            "backupFile": "banlist_23_29_19_12_2026.json"
-        },
-        {
-            "backupDate": "23_31_19_12_2026",
-            "id": 11,
-            "backupTimestamp": 1797719474,
-            "backupFile": "banlist_23_31_19_12_2026.json"
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"willkommen":{"webhookId":"1551161597853049005","channelId":"1551161595436990575","url":"https://discord.com/api/webhooks/1551161597853049005/***"},"chopshop":{"webhookId":"1552971074814218312","channelId":"1552971071882399744","url":"https://discord.com/api/webhooks/155297107481421831
+{"categoryId":"1551161549018759170","webhooks":{"esx_test":{"webhookId":"1557386332483887194","channelId":"1557386329686413342","url":"https://discord.com/api/webhooks/1557386332483887194/***"},"willkommen":{"webhookId":"1551161597853049005","channelId":"1551161595436990575","url":"https://discord.
```

## 2026-12-24 18:20 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-24T09:00:55Z","webhooks":{"minijobs":{"webhookId":"1570426351809335326","channelId":"1570426349213188196","url":"https://discord.com/api/webhooks/1570426351809335326/***"},"joinleave":{"webhookId":"1570427416076091415","channelId":"1570427413
+{"webhooks":{"willkommen":{"webhookId":"1551161597853049005","channelId":"1551161595436990575","url":"https://discord.com/api/webhooks/1551161597853049005/***"},"chopshop":{"webhookId":"1552971074814218312","channelId":"1552971071882399744","url":"https://discord.com/api/webhooks/155297107481421831
```

## 2026-12-24 10:20 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"webhooks":{"clothing_strip":{"channelId":"1551161585614061618","url":"https://discord.com/api/webhooks/1551161592467423353/***","webhookId":"1551161592467423353"},"sozialstunden":{"channelId":"1552971081491419187","url":"https://discord.com/api/webhooks/1552971083731181709/***","webhookId":"15529
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-24T09:00:55Z","webhooks":{"minijobs":{"webhookId":"1570426351809335326","channelId":"1570426349213188196","url":"https://discord.com/api/webhooks/1570426351809335326/***"},"joinleave":{"webhookId":"1570427416076091415","channelId":"1570427413
```

## 2026-12-24 00:20 Uhr
**+0** neu · **~3** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-            "backupTimestamp": 1797546375,
-            "id": 11,
-            "backupDate": "23_26_17_12_2026",
-            "backupFile": "banlist_23_26_17_12_2026.json"
-        },
-        {
-            "backupTimestamp": 1797632876,
+            "backupDate": "23_29_19_12_2026",
-            "backupDate": "23_27_18_12_2026",
-            "backupFile": "banlist_23_27_18_12_2026.json"
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-23T17:01:30Z","categoryId":"1551161549018759170","webhooks":{"lager":{"url":"https://discord.com/api/webhooks/1551161582942158879/***","webhookId":"1551161582942158879","channelId":"1551161580324921455"},"faction":{"url":"https://discord.com/api/webhooks/1551161573194731652/**
+{"webhooks":{"clothing_strip":{"channelId":"1551161585614061618","url":"https://discord.com/api/webhooks/1551161592467423353/***","webhookId":"1551161592467423353"},"sozialstunden":{"channelId":"1552971081491419187","url":"https://discord.com/api/webhooks/1552971083731181709/***","webhookId":"15529
```

## 2026-12-23 21:21 Uhr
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
-    "char4:5d9a7aa1b89a5c67108c44299d6b73c6e39c062c": [
+    "char2:726b2e82f8613191a738a5158a2b2cd5c7dbeea1": [
-            "value": 300,
-            "receiver_name": "Bank (Kartenkauf)",
-            "type": "card_purchase",
-            "date": "2026/12/09 - 03:20:36",
-            "reason": "Kartenkauf: Gold Card",
-            "receiver_identifier": "bank",
-            "sender_name": "Damon Bourne",
-            "sender_identifier": "char4:5d9a7aa1b89a5c67108c44299d6b73c6e39c062c"
```

## 2026-12-23 18:20 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"basicneeds":{"webhookId":"1552971931869777932","channelId":"1417917687723724872","url":"https://discord.com/api/webhooks/1552971931869777932/***"},"lager":{"webhookId":"1551161582942158879","channelId":"1551161580324921455","url":"https://discord.com
+{"updatedAt":"2026-12-23T17:01:30Z","categoryId":"1551161549018759170","webhooks":{"lager":{"url":"https://discord.com/api/webhooks/1551161582942158879/***","webhookId":"1551161582942158879","channelId":"1551161580324921455"},"faction":{"url":"https://discord.com/api/webhooks/1551161573194731652/**
```

## 2026-12-23 10:20 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"updatedAt":"2026-12-22T22:16:23Z","webhooks":{"sperrzone":{"url":"https://discord.com/api/webhooks/1552971115209564220/***","webhookId":"1552971115209564220","channelId":"1552971110457286766"},"charsystem":{"url":"https://discord.com/api/webhooks/1579573034908393602/***","webhookId":"157957303490
+{"categoryId":"1551161549018759170","webhooks":{"basicneeds":{"webhookId":"1552971931869777932","channelId":"1417917687723724872","url":"https://discord.com/api/webhooks/1552971931869777932/***"},"lager":{"webhookId":"1551161582942158879","channelId":"1551161580324921455","url":"https://discord.com
```

## 2026-12-23 00:21 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[esx_addons]/EasyAdmin/backups/_backups.json`
```diff
-            "backupDate": "23_22_16_12_2026",
-            "id": 11,
-            "backupTimestamp": 1797459771,
-            "backupFile": "banlist_23_22_16_12_2026.json"
-        },
-        {
-            "backupDate": "23_24_17_12_2026",
+            "backupTimestamp": 1797546375,
-            "backupTimestamp": 1797546250,
-            "backupFile": "banlist_23_24_17_12_2026.json"
```

## 2026-12-22 23:21 Uhr
**+0** neu · **~5** geändert · **-0** gelöscht
`~ ox.db`
```diff
(Binärdatei / kein Text-Diff)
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
-    "char1:dcdd8750773c33c2ce3ff658853fe0c909367dba": [
-        {
-            "date": "2026/09/25 - 21:55:44",
-            "receiver_identifier": "cd_garage",
-            "sender_identifier": "char1:dcdd8750773c33c2ce3ff658853fe0c909367dba",
-            "type": "withdraw",
-            "sender_name": "Jayden Anderson",
-            "receiver_name": "cd_garage",
-            "reason": "Fahrzeugrückgabegebühr",
-            "value": 500
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-22T19:32:12Z","webhooks":{"joinleave":{"webhookId":"1570427416076091415","url":"https://discord.com/api/webhooks/1570427416076091415/***","channelId":"1570427413605781594"},"poster":{"webhookId":"1560007815156998144","url":"https://discord.co
+{"updatedAt":"2026-12-22T22:16:23Z","webhooks":{"sperrzone":{"url":"https://discord.com/api/webhooks/1552971115209564220/***","webhookId":"1552971115209564220","channelId":"1552971110457286766"},"charsystem":{"url":"https://discord.com/api/webhooks/1579573034908393602/***","webhookId":"157957303490
```

## 2026-12-22 22:21 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[lb]/lb-phone/server/apiKeys.lua`
```diff
-INSTAPIC_WEBHOOK = "https://discord.com/api/webhooks/"
+INSTAPIC_WEBHOOK = "https://discord.com/api/webhooks/1475576188255867021/***"
-BIRDY_WEBHOOK = "https://discord.com/api/webhooks/"
+BIRDY_WEBHOOK = "https://discord.com/api/webhooks/1475576440115433586/***"
+-- We recommend https://fivemanage.com/ for logs. Use code "LBLOGS" for 20% off the Logs Pro plan
-    Default = "https://discord.com/api/webhooks/", -- set to false to disable
-    Calls = "https://discord.com/api/webhooks/",
-    Messages = "https://discord.com/api/webhooks/",
-    InstaPic = "https://discord.com/api/webhooks/",
-    Birdy = "https://discord.com/api/webhooks/",
```

## 2026-12-22 21:21 Uhr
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
-    "char2:95e98569cca18ee079f5fe27ab54152ede42f277": [
-        {
-            "receiver_name": "Savings Account",
-            "receiver_identifier": "char2:95e98569cca18ee079f5fe27ab54152ede42f277",
-            "value": 160,
-            "reason": "Savings account interest payment (Period 48)",
-            "sender_identifier": "bank",
-            "type": "interest_savings",
-            "sender_name": "Savings Interest",
-            "date": "2026/12/20 - 10:01:12"
```
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","updatedAt":"2026-12-22T17:00:54Z","webhooks":{"frak":{"url":"https://discord.com/api/webhooks/1552971096847028264/***","channelId":"1552971094267527169","webhookId":"1552971096847028264"},"ausbluten":{"url":"https://discord.com/api/webhooks/1552971079239077968/*
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-22T19:32:12Z","webhooks":{"joinleave":{"webhookId":"1570427416076091415","url":"https://discord.com/api/webhooks/1570427416076091415/***","channelId":"1570427413605781594"},"poster":{"webhookId":"1560007815156998144","url":"https://discord.co
```

## 2026-12-22 20:21 Uhr
**+0** neu · **~2** geändert · **-0** gelöscht
`~ ox.db-shm`
```diff
(Binärdatei / kein Text-Diff)
```
`~ ox.db-wal`
```diff
(Binärdatei / kein Text-Diff)
```

## 2026-12-22 18:20 Uhr
**+0** neu · **~1** geändert · **-0** gelöscht
`~ resources/[selfcode]/rmc_core/data/discord_webhooks.json`
```diff
-{"categoryId":"1551161549018759170","webhooks":{"clothing_strip":{"webhookId":"1551161592467423353","channelId":"1551161585614061618","url":"https://discord.com/api/webhooks/1551161592467423353/***"},"hotdog":{"webhookId":"1474547103081566412","channelId":"1474547082076622979","url":"https://discor
+{"categoryId":"1551161549018759170","updatedAt":"2026-12-22T17:00:54Z","webhooks":{"frak":{"url":"https://discord.com/api/webhooks/1552971096847028264/***","channelId":"1552971094267527169","webhookId":"1552971096847028264"},"ausbluten":{"url":"https://discord.com/api/webhooks/1552971079239077968/*
```
