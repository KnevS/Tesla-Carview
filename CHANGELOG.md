# Changelog

Alle relevanten Änderungen werden in dieser Datei dokumentiert.
Format folgt [Keep a Changelog](https://keepachangelog.com/de/1.0.0/).

> 🇬🇧 [Read in English](CHANGELOG.en.md)

---

## [Unreleased]

### Sicherheit
- **Strenger Deploy-Pförtner:** Der Deploy-Schlüssel aus GitHub Actions darf auf dem Server nur noch `deploy <commit>` auslösen. Bisher führte der Pförtner jeden gesendeten Befehl aus – wer an das Deploy-Secret kam, hätte über `sudo docker` faktisch Root-Rechte gehabt. Die Deploy-Logik liegt jetzt root-eigen auf dem Server (`deploy/server/tesla-carview-deploy`), prüft, dass der Commit der aktuelle Stand von `main` ist, und bekommt den GHCR-Zugang über die Standardeingabe statt über Umgebungsvariablen der SSH-Verbindung. Der Server-Schlüssel ist festgenagelt (`DEPLOY_KNOWN_HOSTS`), `appleboy/ssh-action` entfällt. Zwei seit über 60 Tagen unbenutzte Deploy-Schlüssel wurden entfernt.

### Behoben
- **Nacht-Deploy holt Stände wieder zuverlässig nach:** Die festen Nachholtermine (00:40/01:40 UTC) startete GitHub stark verspätet (05:30–09:00 UTC), sie verfehlten das Wartungsfenster 02–05 Uhr jede Nacht und Produktion blieb tagelang auf einem alten Stand. Jetzt läuft der Nachholtermin stündlich (Läufe ohne Arbeit enden nach Sekunden), sodass verlässlich einer ins Fenster fällt.
- Sicherheit: `npm audit fix` (Backend und Frontend, nur Lockfiles) für die neue `minimatch`-Meldung (hoch), die die Pflichtprüfungen rot färbte.
- Merges mit `GITHUB_TOKEN` (z. B. Dependabot-Automerge) lösen auf `main` keine CI aus; der Nachholtermin übersprang solche Stände dauerhaft („kein Lauf“). Er stößt die CI jetzt selbst an und rollt beim nächsten Termin im Fenster aus.
- **Kein Deploy mehr tagsüber durch verspätete Anstöße:** Ein nächtlicher Deploy-Anstoß (02:41 Uhr) lag bei GitHub bis 09:05 Uhr in der Warteschlange und lief dann außerhalb des Wartungsfensters an. Manuelle Starts waren bisher immer vom Fenster ausgenommen. Jetzt gilt das Fenster auch für Starts mit `nur_im_fenster=true` und für jeden Start, der über 30 Minuten auf einen Runner gewartet hat; der Deploy-Job prüft es direkt vor dem Neustart noch einmal. Ein sofort laufender Handstart rollt weiter jederzeit aus.
- Alarm statt stillem Stau: Hängt Produktion seit über 3 Tagen hinter `main` (Tag `deployed-prod`), schlägt der Lauf einmal täglich um 12 Uhr fehl und meldet sich damit per GitHub-Benachrichtigung.

---

## [v3.63.0] - 2026-11-19

### Neu
- **Ladezustand aus dem Telemetrie-Stream:** Die Fleet-Telemetrie fordert `DetailedChargeState`, `ACChargingPower` und `ChargeAmps` alle 30 Sekunden an und spiegelt sie nach `vehicle_state_cache`. `/api/integration/v1/charging` liefert den Ladezustand damit frisch, statt auf den stündlichen Poller zu warten. Die Konfiguration wird beim nächsten Setzen an das Fahrzeug übertragen.

### Behoben
- Ladeerkennung für Hausautomationen: Ohne Telemetrie-Ladefelder meldete die Integrations-API ein angestecktes, ladendes Fahrzeug bis zu einer Stunde lang als nicht angesteckt. Das ließ Stopp-Regeln ins Leere laufen.

## [v3.62.0] - 2026-10-30

### Neu
- **Hausautomation anbinden:** Integrations-Tokens je Fahrzeug (Admin, unter „PV-Überschuss“). `GET /api/integration/v1/charging` liefert den Ladezustand (zuhause ja/nein gegen die Heim-Ladeorte, ohne Koordinaten; eingesteckt, lädt, Ladestrom angefordert/maximal/ist, Leistung, Spannung, Phasen, geladene kWh, Ladelimit, SoC) plus die frischesten Telemetriewerte (SoC, Akkuleistung). `POST /api/integration/v1/charging` setzt den Ladestrom (5–48 A) und startet/stoppt das Laden – nur mit Recht „laden“. Damit regelt eine Hausautomation wie ioBroker das PV-Überschussladen selbst, auch wenn kein Home Assistant im Spiel ist.
- Sicherheit: Token gilt nur, solange sein Ersteller aktiver Admin ist (gebunden an ID und Anlagezeitpunkt, damit eine neu vergebene ID nichts erbt); gespeichert wird nur der SHA-256 des Tokens (`integration_tokens` in `master.db`), Klartext einmalig bei Erzeugung; keine VIN, kein Standort, keine Fahrten in den Antworten; eigenes Rate-Limit (20/min) und höchstens ein Ladebefehl pro Minute je Token; jeder Befehl im Audit-Log; Widerruf sofort wirksam.
- `vehicle_state_cache` speichert jetzt auch den Ladezustand aus `charge_state` (`charging_state`, Ladelimit, Ladestrom, Leistung, Phasen, `charge_updated_at`), damit Lesen das Auto nicht weckt.

### Betrieb
- DB-Snapshot wird atomar geschrieben (`.part` → Umbenennen) und Reste abgebrochener Läufe werden entfernt: Ein Neustart mitten im Komprimieren hatte am 27.10. einen abgeschnittenen Snapshot erzeugt und die rohe Datenbank unverschlüsselt im Volume liegen lassen
- Automatische Deploys starten Container nur noch im Wartungsfenster 02:00–05:00 (Berlin); außerhalb wird übersprungen und nachts per Nachholtermin ausgerollt, sobald `main` weiter ist als der Tag `deployed-prod`

## [v3.61.2] - 2026-10-24

### Sicherheit

- **Vier neue Backend-CVEs geschlossen, CI auf `main` wieder grün.** Kurz nach dem nächtlichen `npm audit fix` (#377) wurden neue Advisories veröffentlicht, CI und Security standen auf `main` seitdem rot:
  - `multer` 2.5.0 (HIGH, GHSA-q7qp-rjg7-q26m: DoS über hängenden asynchronen `fileFilter`)
  - `zod` 4.6.7 (HIGH, GHSA-mrhx-c7xc-m3w5: Speicher-Erschöpfung bei großen Collections)
  - `body-parser` 1.20.9 (HIGH, GHSA-27r3-jxmh-p828: DoS über Restbytes nach komprimiertem Body)
  - `nodemailer` 10.2.1 (MODERATE, drei Fehler im `addressparser`)
- Die Untergrenzen in `backend/package.json` sind auf die gepatchten Versionen angehoben, damit ein späteres Lockfile nicht hinter sie zurückfällt. Dazu die Patch-Gruppe (`@aws-sdk/client-s3`, `dotenv`, `protobufjs`) und `follow-redirects` 1.16.1.
- Die Einzel-PRs von Dependabot (#374, #378–#383) sind in diesem Sammel-PR aufgegangen. Jeder für sich scheiterte am Audit, weil die jeweils anderen Lücken noch offen waren.

---

## [v3.61.1] - 2026-10-19

### Sicherheit

- **Images holen Alpine-Sicherheitsupdates selbst und werden bei Bedarf automatisch neu gebaut.** Der tägliche CVE-Scan auf dem Server meldete 2 HIGH (libexpat CVE-2026-77214, libx11 CVE-2026-88806) in jedem nginx-basierten Image, auch im Frontend. Die Fixes lagen im Alpine-Repo schon bereit, das offizielle `nginx:alpine` war aber noch nicht neu gebaut. Ohne Commit auf `main` hätte außerdem niemand neu gebaut.
  - `frontend/Dockerfile` (Laufzeit-Stufe) und `backend/Dockerfile` rufen `apk upgrade --no-cache` auf.
  - Neuer Workflow `image-refresh.yml`: Er scannt täglich um 02:20 Uhr deutscher Zeit (Wartungsfenster 02–05 Uhr, Sommer- wie Winterzeit) die veröffentlichten `:main`-Images und baut zum Vergleich frisch (`--pull --no-cache`). Behebt der Neubau Funde, startet er CI auf `main`. Deploy folgt wie gewohnt, die Demo zieht um 03:00 nach. Bringt der Neubau nichts, passiert nichts, also kein nächtlicher Deploy ohne Gewinn.
  - `ci.yml` baut und pusht die Images jetzt auch bei `workflow_dispatch` auf `main`.

---

## [v3.61.0] - 2026-10-09

### Neu

- **Neuigkeiten in der App.** Was ein Update bringt, zeigt TeslaView jetzt selbst an:
  - **Info-Hinweis** oben in der App (`NewsBanner.vue`) zur neuesten ungelesenen Neuerung, mit „Ansehen" (direkt zur Funktion), „Alle Neuigkeiten" und ✕.
  - **Megafon-Symbol** in der Navigationsleiste mit Punkt bei ungelesenen Neuigkeiten, dazu ein Link im Seitenfuß (auf dem Handy ist die Navigationsleiste ausgeblendet).
  - **Seite `/news`** mit allen Einträgen, Version und Datum.

  Die Einträge liegen in `frontend/src/news/news.js` (sieben Sprachen) und werden mit dem Frontend ausgeliefert. Jede Installation zeigt also genau die Neuerungen ihrer eigenen Version, ohne Abfrage bei einem zentralen Server. Der Lesestand steht pro Nutzer in der Präferenz `news_seen`. Ohne gespeicherten Stand gilt nur der neueste Eintrag als ungelesen, damit Bestandsnutzer nach dem Update nicht eine Liste alter Neuerungen vorfinden. Die Website zeigt dieselben Einträge im Abschnitt „Neuigkeiten". End-to-end mit Playwright geprüft: Hinweis und Punkt erscheinen, „Alle Neuigkeiten" öffnet `/news`, nach dem Neuladen sind beide weg; 390 px ohne Überlauf. i18n ×7, Handbuch ×6, README ×7.

---

## [v3.60.1] - 2026-10-09

### Behoben

- **Kennzahl-Kacheln zeigten Zahlen falsch an.** `StatCard` zerlegt einen fertig formatierten Text wie „1.698 kWh", um ihn hochzuzählen. Dabei wurde jedes Komma zum Punkt und dann `parseFloat` gerufen. Vier Fehler daraus:
  - Ein deutscher Tausenderpunkt wurde zum Dezimalpunkt: „1.698 kWh" erschien als „2kWh".
  - Ohne ausdrückliches `decimals` wurde auf ganze Zahlen gerundet: Im Fahrtdetail stand „487km" statt „487,3 km" und „17kWh/100km" statt „16,8".
  - Das Leerzeichen vor der Einheit verschwand („36km", „30min").
  - `NumberFlow` formatierte immer deutsch, auch bei englischer Oberfläche.

  Neu ist `lib/displayNumber.js` mit `parseDisplayNumber()`. Leerzeichen und Apostroph gelten als Tausendertrenner. Bei Punkt und Komma ist das letzte Zeichen der Dezimaltrenner, und ein mehrdeutiges „1.698" / „1,698" entscheidet die Oberflächensprache. Nur gültige Tausendergruppen zählen als Zahl. Datum, Uhrzeit, „3/5" oder Versionsnummern bleiben Text, statt falsch animiert zu werden. Die Nachkommastellen übernimmt `StatCard` jetzt aus dem Text (`decimals` ist standardmäßig `null`), `NumberFlow` bekommt die Sprache der Oberfläche. Die Umgehungen mit `:animate="false"` in Jahresrückblick und Winter-Ansicht sind entfernt. Geprüft mit 24 Fällen in mehreren Sprachen und im Browser auf Deutsch und Englisch: „1.698" / „1,698", „487,3 km" / „487.3 km", „16,8 kWh/100km".

---

## [v3.60.0] - 2026-10-09

### Neu

- **Jahresrückblick: das Fahrzeugjahr in Zahlen.** Neue Ansicht `/rueckblick` (Nav „Auswertung"), Rechenlogik in `services/yearReview.js`, Endpunkt `GET /api/year-review/:vehicleId?year=&tz=`. Jahresgrenzen gelten in der Zeitzone des Browsers, im laufenden Jahr bis heute, frühere Jahre über einen Jahreswähler.
  - **Jahreskarte** mit Kilometern, Fahrten, eingespartem CO₂ und Erdumrundungen. „Als Bild speichern" zeichnet sie ohne zusätzliche Bibliothek auf ein Canvas (PNG 1080 × 1350, lange Übersetzungen werden auf die Breite verkleinert), „Teilen" nutzt die Web Share API. Das Bild enthält nur Zahlen, keine Orte.
  - **Fahren:** Stunden am Steuer, Tage unterwegs, Ø-Verbrauch, CO₂ und Kilometer pro Monat. **Laden:** Energie, Heimanteil (gleiche Heim-Definition wie Ladepreis-Ranking und Abrechnung), Kosten, Schnellladungen. **Höhepunkte:** längste und kälteste Fahrt, fleißigster und effizientester Monat (ab 100 km mit Energiewert), Lieblings-Ladeort, günstigste bezahlte Ladung ab 5 kWh.
  - Datenehrlichkeit: Fahrten ohne Energiewert gehen nicht als 0 kWh ein. Verbrauch und CO₂ werden mit dem energiegewichteten Durchschnitt auf die Gesamtstrecke hochgerechnet, der gemessene Anteil wird ausgewiesen. CO₂ nutzt die Faktoren der CO₂-Bilanz. Ladekosten zählen nur bepreiste Ladungen, die Abdeckung steht daneben.
- `services/timeZone.js` bündelt `localMidnight()` und `validTimeZone()` (vorher in Schlaf-Detektiv und Schlaf-Route).

Geprüft: Service mit synthetischen Daten (CO₂ nachgerechnet), end-to-end mit Playwright auf 1440 px und 390 px, PNG-Download 1080 × 1350 angesehen. Dabei aufgefallen: `StatCard` liest einen deutschen Tausenderpunkt („1.698") als Dezimalpunkt; die betroffenen Kacheln zeigen ihren Text deshalb ohne Zähl-Animation. i18n ×7, Handbuch ×6, README ×7.

---

## [v3.59.1] - 2026-10-09

### Behoben

- **Temperatur-Nachtrag markierte ältere Fahrten fälschlich als „kein Wert".** Der erste Lauf auf der Referenzinstanz versorgte 550 von 656 Fahrten mit 30 Abrufen, markierte aber 83 als `none` (endgültig, kein erneuter Versuch). Ursache: Die Forecast-API von Open-Meteo liefert laut Doku rund 92 Tage zurück, gemessen kommen ab etwa 84 Tagen aber nur `null`-Werte. Die Grenze lag bei 85 Tagen, die ältesten Fahrten einer Forecast-Gruppe gingen damit leer aus. Jetzt gehen Fahrten älter als 60 Tage ins ERA5-Archiv, und `none` wird nur noch gesetzt, wenn auch das Archiv keinen Wert hat. Eine Lücke der Forecast-API wird beim nächsten Lauf erneut versucht. Eine einmalige Migration (`migration.weather_none_reset_v3591`) gibt die betroffenen Fahrten wieder frei. Mit echten Abrufen geprüft: Fahrten vor 10, 70 und 84 Tagen und eine zurückgesetzte Altlast bekommen alle einen Wert.

---

## [v3.59.0] - 2026-10-09

### Neu

- **Winter: was Kälte beim eigenen Auto kostet.** Neue Ansicht `/winter` (Nav „Auswertung"), Rechenlogik in `services/winterAnalysis.js`, Endpunkt `GET /api/winter/:vehicleId`. Alles ist reine Statistik über die eigenen Fahrten der letzten 12 Monate, ohne angenommene Kurvenform:
  - **Referenz** ist der Median der Fahrten bei 15–25 °C (ab 5 Fahrten), weil ein E-Auto dort praktisch weder heizt noch kühlt.
  - **Verbrauch nach Temperatur** in 5-°C-Stufen (Median, ab 3 Fahrten je Stufe) mit Aufschlag gegen die Referenz.
  - **Kälte-Aufschlag je Fahrt** unter 15 °C, als Tabelle der letzten kalten Fahrten und als Chip im Fahrtdetail (`cold_surcharge` in `GET /api/trips/:id`).
  - **Frost-Reichweite** für heute und die nächsten 6 Tage: Tagesmittel aus der Open-Meteo-Vorhersage, Verbrauch aus `consumptionModel` bei ähnlicher Temperatur, Reichweite mit vollem Akku und mit aktuellem Ladestand (jüngster Telemetrie-SoC, sonst State-Cache).
  - **Winter-Tipps** und Kurzstrecken unter 2 km sowie Ausreißer außerhalb von 5–60 kWh/100 km bleiben draußen.
- **Außentemperatur für Fahrten nachtragen** (`services/weatherBackfill.js`). Fleet Telemetry liefert keine Außentemperatur, nur der Polling-Pfad schrieb `outside_temp_avg_c`. Telemetrie- und OwnTracks-Fahrten hatten deshalb nie einen Wert. Jetzt ergänzt die Nacht-Wartung (Schritt 3e, bis 60 Abrufe je Mandant) und ein Lauf 2 Minuten nach dem Start (bis 30 Abrufe) fehlende Werte aus Open-Meteo: Forecast-API bis ~85 Tage zurück, ältere Fahrten aus dem ERA5-Archiv. Datenschutz: Es gehen nur auf 0,1° gerundete Koordinaten (Raster ~11 km) und das Datum hinaus, Fahrten im selben Rasterfeld teilen sich einen Abruf. Neue Spalte `trips.outside_temp_source` (NULL = Fahrzeug, `weather` = nachgetragen, `none` = kein Wert verfügbar, nicht erneut versuchen). Der Demo-Seeder erzeugt dazu eine synthetische Jahreskurve mit passendem Mehrverbrauch.

### Behoben

- **Die Vorklimatisieren-Empfehlung bei Frost wurde seit v3.7.0 nie erzeugt.** `generatePreconditionForVehicle()` las `vehicles.latitude`/`longitude`, die Spalten gibt es nicht. Jeder nächtliche Companion-Lauf warf „no such column" und brach für den Mandanten ab (die Anomalie-Benachrichtigungen kamen trotzdem an, weil der 6-Stunden-Lauf die Empfehlung überspringt). Die Position kommt jetzt aus `services/vehiclePosition.js` (jüngster Telemetrie- oder Trackpunkt, sonst Ziel der letzten Fahrt), ein Fehler bei einem Fahrzeug bricht den Lauf nicht mehr ab. Zwei Zeitzonenfehler gleich mit: „morgen" wurde in UTC bestimmt und die typische Abfahrtszeit in der Server-Zeitzone (im Container UTC), die Vorhersage-Stunden sind aber Ortszeit. Beides rechnet jetzt mit dem `utc_offset_seconds` der Vorhersage. Auch hier gehen nur gerundete Koordinaten an Open-Meteo. Der Push-Text empfiehlt jetzt, am Ladekabel vorzuklimatisieren. Geprüft mit einem Testfahrzeug bei −75° Breite: Empfehlung für morgen 09:00 Ortszeit erzeugt.

Geprüft: Temperatur-Nachtrag mit gestubbtem und echtem Open-Meteo (Forecast und Archiv), Winter-Auswertung mit 120 synthetischen Fahrten (Aufschlag +33 % bei −10 bis −5 °C bei eingespielten +1,3 %/K), end-to-end mit Playwright auf 1440 px und 390 px. i18n ×7, Handbuch ×6, README ×7.

---

## [v3.58.0] - 2026-10-09

### Neu

- **Schlaf-Detektiv: „Warum schläft mein Auto nicht?"** Neuer Abschnitt im Schlaf-Monitor (`/sleep`), Rechenlogik in `services/sleepDetective.js`, Endpunkt `GET /api/sleep/:vehicleId/detective`. Anlass war ein Befund auf der Referenzinstanz: Das Auto streamte rund um die Uhr Telemetrie, auch nachts, und der Schlaf-Monitor sah fast nur 15-Minuten-Schlafphasen. Der Monitor erkennt Übergänge nur im 15-Minuten-Takt des Listen-Polls. Wie lange das Auto im Stand tatsächlich wach war, steckt dagegen in den Fleet-Telemetry-Punkten, denn Tesla streamt nur, solange das Auto wach ist. Der Detektiv wertet die letzten 14 Tage aus:
  - **Wach im Stand** als Anteil der Standzeit ohne Fahrt und Laden (Punktabstand ≤ 5 min gilt als wach).
  - **Verlust im Stand** in % pro Tag, hochgerechnet auf kWh und Kosten pro Monat. Der Heimstrompreis wird energiegewichtet aus den Heimladungen der letzten 12 Monate bestimmt, mit derselben Heim-Definition wie das Ladepreis-Ranking, Rückfall auf den Tarif des Heim-Ladeorts.
  - **Tagesverlauf** je Tag in Fahrt, Laden, wach im Stand, schläft und keine Daten, mit Tagesgrenzen in der Zeitzone des Browsers.
  - **Befunde** aus den Daten: Leistungsaufnahme im wachen Stand (≥ 150 W passt zum Wächter-Modus, ≥ 800 W zu Klimatisierung; nur ab 20 % Wachanteil, weil jedes Auto direkt nach dem Parken kurz mehrere hundert Watt zieht), Schlafphasen ≤ 20 min, regelmäßiges Aufwachen in festem Takt und hoher Verlust ab 1,5 % pro Tag.
  - **Standphasen** zwischen Fahrten und Ladungen mit Wachanteil, Verlust und Kosten.

  Datenehrlichkeit: Zeit vor dem ersten Telemetrie-Punkt und Tage ohne Telemetrie zählen nur dann als „schläft", wenn der Schlaf-Monitor das bestätigt, sonst als „keine Daten". Der Ladestand an den Phasengrenzen muss höchstens 30 Minuten entfernt liegen, und eine laufende Phase bekommt nur mit frischem Messwert einen Verlust. Mit vier synthetischen Szenarien geprüft (wach mit 250 W, schläft gut, stündlich geweckt, ohne Telemetrie) und end-to-end mit Playwright auf 1440 px und 390 px. i18n ×7, Handbuch ×6, README ×7.

---

## [v3.57.5] - 2026-10-08

### CI / Infrastruktur

- **Das Demo-Frontend blieb bei jedem Release auf einem alten Stand.** Die Demo-Instanz serviert nicht das GHCR-Frontend-Image, sondern einen Bind-Mount auf `frontend-dist-private/`. Das Bundle ist mit der vollständigen `Demo.vue` aus dem privaten Overlay kompiliert. Seit das server-seitige Frontend-Build aus `deploy.yml` entfernt wurde (#84), baute nur noch das manuelle `deploy/update.sh` dieses Bundle. Am 08.10. lieferte die Demo deshalb das Frontend von `06bb416`, während Prod und das Demo-Backend schon v3.57.4 liefen. `deploy.yml` baut das private Bundle jetzt nach dem erfolgreichen Prod-Healthcheck neu, aber nur wenn sich `frontend/` seit dem Commit des aktuellen Bundles geändert hat (Hash aus `index-<sha>.js`). Scheitert der Build, bleibt das alte Bundle aktiv und der Deploy meldet eine Warnung statt eines Fehlers. Die Entscheidungslogik ist lokal mit gestubbtem `sudo`/`docker` geprüft: unverändertes `frontend/` → kein Build, geändertes `frontend/` oder unbekannter Bundle-Hash → Build. Änderungen nur im privaten Overlay lösen keinen Neubau aus.

---

## [v3.57.4] - 2026-10-08

### Behoben

- **Kurze Telemetrie-Fahrten bekamen nie einen Verbrauch.** Der Ladestand aus Fleet Telemetry kommt als Dezimalwert („82.3"), wurde aber beim Speichern auf ganze Prozent gerundet. Eine Fahrt über 2,2 km braucht etwa 0,4 kWh, also rund 0,5 % SoC. Nach dem Runden waren Start- und End-SoC oft gleich, und `enrichClosedTrip()` setzte keinen Verbrauch. Auf der Referenzinstanz betraf das rund 130 Fahrten (Ø 2,2 km). Der SoC wird jetzt mit einer Nachkommastelle gespeichert (`socVal()` in `fleetTelemetry.js`); die INTEGER-Affinität der Spalten speichert solche Werte verlustfrei als REAL. Gegen eine frisch migrierte Mandanten-DB geprüft: 82,3 % → 81,8 % ergibt 0,375 kWh, vorher `NULL`. Die Fahrtansichten zeigen den SoC weiter in ganzen Prozent (`lib/soc.js`). Bereits gespeicherte Fahrten lassen sich nicht nachträglich korrigieren, weil der Nachkommaanteil nie gespeichert wurde.
- **Nach einem Update ließ sich eine Ansicht erst nach manuellem Neuladen öffnen.** Ein Tab, der vor einem Deploy geöffnet wurde, fragt beim ersten Klick auf eine noch nicht geladene Ansicht einen alten Chunk-Hash an. nginx antwortet darauf mit 404. Den vorhandenen Schutz in `swUpdate.js` umgingen zwei Fälle: Firefox meldet „error loading dynamically imported module", und bei fehlendem View-CSS wirft Vite „Unable to preload CSS" samt `vite:preloadError`-Event. Beide Muster fehlten. In allen Fällen lud der Schutz außerdem die **alte** Route neu, der Klick ging verloren. Jetzt werden beide Muster und das Vite-Event erkannt, die App lädt direkt die angeklickte Route, und ein Loop-Schutz über `sessionStorage` (10 s) verhindert Endlos-Reloads. Mit Playwright gegen einen Server geprüft, der nach dem Laden alle neuen Chunks mit 404 beantwortet: Die alte Version bleibt auf `/login`, die neue öffnet `/handbook`, sowohl bei fehlendem JS als auch bei fehlendem CSS. Ein dauerhaft fehlender Chunk löst genau einen Reload aus.

### Sicherheit

- **CRITICAL in `proxy-addr` und HIGH in `source-map-js` geschlossen, CI wieder grün** (PR #355). `proxy-addr` 2.0.8 behebt IP-Spoofing über IPv4-gemappte IPv6-Adressen in Trust-Subnetzen, `source-map-js` 1.2.2 eine HIGH-Lücke im Frontend-Build. Seit dem 03.10. war die CI aller PRs rot: `braces` (GHSA-vfj7-8cjw-p6xm) hing nur an devDependencies ohne verfügbaren Fix (`nodemon` → `chokidar`, `@intlify/unplugin-vue-i18n` → `fast-glob`). `nodemon` ist durch `node --watch` ersetzt. Das Frontend-Audit prüft mit `--omit=dev` nur noch Pakete, die tatsächlich ausgeliefert werden; das Build-Bundle enthält keine `node_modules`.

### Doku

- Handbuch ×6: Fahrtenliste (Kurzfahrten ohne Energiewert bis v3.57.3) und Fehlerbehebung „erst ein Neuladen hilft" (Update bei offenem Tab).

---

## [v3.57.3] - 2026-09-15

### CI / Infrastruktur

- **Der Security-Autofix-PR blieb still hängen, jetzt meldet er es und lässt sich dauerhaft freischalten.** Die HIGH-CVEs aus v3.57.1 lagen vom 03. bis 15.09. als fertiger Fix in PR #316, und keine der Absicherungen schlug an. Ursache ist eine GitHub-Änderung vom Juni 2026: Die `pull_request`-Läufe eines PRs, den `github-actions[bot]` erstellt oder aktualisiert, stehen auf `action_required`, bis jemand mit Schreibrecht sie freigibt. Der Bot hat keine gemergten Beiträge und gilt deshalb als First-Time-Contributor (Repo-Einstellung `first_time_contributors`). Die per `workflow_dispatch` nachgeschobenen Required Checks waren alle 13 grün. Der PR blieb trotzdem **BLOCKED**, und `GITHUB_TOKEN` kann sich nicht selbst freigeben.

  `security-autofix.yml` nimmt jetzt ein optionales Secret `SECURITY_AUTOFIX_TOKEN` (GitHub-App-Token oder fine-grained PAT, nur dieses Repo, Contents + Pull requests: write). Ist es gesetzt, laufen Push und PR-Erstellung über dieses Token. Die PR-Checks starten dann regulär ohne Freigabe, und der doppelte Dispatch entfällt. Ohne Secret bleibt das bisherige Verhalten. Zusätzlich steht dann aber ein unübersehbarer Freigabe-Hinweis im PR-Body, als Annotation und im Step-Summary. Die Sicherheitseinstellung `first_time_contributors` bleibt für das öffentliche Repo bewusst unverändert.

  Beide Pfade sind lokal mit gestubbtem `git`/`gh` durchgespielt. Mit Token: Push + PR, kein Dispatch. Ohne Token: Push + PR mit Hinweis, Dispatch mit `GITHUB_TOKEN`, Warnung mit PR-Link.

### Doku

- `CLAUDE.md` „Aktueller Entwicklungsstand" von v3.56.0 auf v3.57.3 nachgezogen.

---

## [v3.57.2] - 2026-09-15

### Aktualisiert (Major-Dependencies)

- **Passkeys auf SimpleWebAuthn 14: `@simplewebauthn/server` 14.0.2 und `@simplewebauthn/browser` 14.0.0.** Laut Release-Notes ist der einzige Breaking Change die Mindestversion Node 22. Die Laufzeit-Images laufen auf node 26 und die CI seit v3.57.1 auf Node 24, beides passt also. Die Signaturen von `generateRegistrationOptions`, `verifyRegistrationResponse`, `generateAuthenticationOptions`, `verifyAuthenticationResponse`, `startRegistration` und `startAuthentication` sind für die Aufrufe in `routes/passkey.js`, `routes/pair.js`, `store/auth.js`, `PairLogin.vue`, `Profile.vue` und `Settings.vue` unverändert. Beide Pakete gehen gemeinsam: Server und Browser sollen keine unterschiedlichen Hauptversionen sprechen.

  Vor dem Update mit einem Software-Authenticator geprüft (ES256, genau die Aufrufe und das Speicherformat der App): Ein **mit v13 registrierter Passkey meldet sich mit v14 an**, sodass bestehende Passkeys weiter funktionieren. Registrierung und Login laufen auch vollständig mit v14, eine falsche Challenge wird abgelehnt. Neu bietet der Server bei der Registrierung **ML-DSA-44** (Post-Quanten, COSE −48) als bevorzugten Algorithmus an, sofern die Laufzeit ihn unterstützt; node 26 tut das. Heutige Authenticatoren wählen weiterhin ES256 oder EdDSA. Node 26 schreibt beim Start des Backends einmalig zwei `ExperimentalWarning`s zur Web-Crypto-ML-DSA-Unterstützung ins Log (auf Produktion nach dem Deploy bestätigt). Das ist erwartet und kein Fehler.

---

## [v3.57.1] - 2026-09-15

### Sicherheit

- **Vier HIGH-CVEs im Backend geschlossen: multer und nodemailer.** `multer` 2.2.0 hatte drei Denial-of-Service-Lücken: Dateideskriptor-Leck bei abgebrochenen Uploads, präparierte Multipart-Feldnamen und überlange Array-Indizes. Behoben ab 2.3.0, eingespielt ist 2.4.0. Bei `nodemailer` 9.0.6 lagen ein quadratischer Adress-Parser (DoS über eine präparierte Empfängerliste) sowie drei mittlere Lücken vor, darunter eine Umgehung der Empfänger-Domain-Prüfung. Behoben mit 9.1.1.
- **Zwei mittlere `qs`-CVEs geschlossen, ohne Express 5.** Dependabot hatte dafür Express 4 → 5 vorgeschlagen (#317). Das ist ein Major-Sprung mit Breaking Changes, den `.github/dependabot.yml` bewusst ausschließt. Nötig ist er nicht: `express` 4.22.3 und `body-parser` 1.20.8 ziehen `qs` 6.16.0 bereits innerhalb der 4.x-Linie. Im Baum liegt jetzt nur noch eine `qs`-Kopie. `npm audit` meldet für Backend und Frontend 0 Findings.

### Wartung

- **Offene Patch-/Minor-Updates aus den Dependabot-Gruppen in einem Schritt.** Backend: `@aws-sdk/client-s3`, `express-rate-limit` 8.7, `otpauth` 9.5.2, `pdfkit` 0.20.2, `zod` 4.6, `eslint` 10.10 und `globals` 17.12. Frontend: `dompurify` 3.4.15, `marked` 18.0.13, `vite` 8.3 und `eslint` 10.10. Seit dem 03.09. lagen bis zu zehn PRs offen, und keiner war mergebar. Solange die CVEs auf `main` lagen, schlugen die Security-Checks in **jedem** PR fehl, auch in reinen Frontend-PRs. Einzeln gemergt hätte jeder Merge die übrigen Bot-PRs per `update-branch` ohne Checks zurückgelassen.
- **CI von Node 20 auf Node 24.** Node 20 ist seit dem 30.04.2026 ohne Support. `better-sqlite3`, `geoip-lite` und `vue-i18n` verlangen inzwischen Node ≥ 22, deshalb warnte jeder CI-Lauf mit `EBADENGINE`. Node 24 ist die aktive LTS-Linie bis April 2028 und bringt dieselbe npm-Hauptversion mit wie die Docker-Images (node 26). Umgestellt sind `ci.yml`, `security.yml` und `security-autofix.yml`, zusammen sechs Stellen.

---

## [v3.57.0] - 2026-09-01

### Neu

- **Fahrzeugmodell wird aus der VIN abgeleitet, Akkukapazität aus dem Fahrzeug.** Die Fahrzeugliste der Fleet-API liefert kein `model_name` — die alte Owner-API tat es. Auf Fleet-Instanzen blieb `vehicles.model` deshalb dauerhaft leer, mit zwei Folgen: Die WLTP-Vergleichsspalte in der Fahrtenliste zeigte immer „—", und die Energie-Schätzung rechnete mit einer **fest verdrahteten Model-Y-Kapazität von 75 kWh** — bei einem Model S rund 20 kWh daneben, und dieser Fehler geht eins zu eins in den ausgewiesenen Verbrauch ein.

  Die Information war die ganze Zeit vorhanden: Die VIN kodiert die Baureihe an Stelle 4, und `trim_badging` trägt die Kapazität als Zahl („p74d" = Performance, 74 kWh, Dual Motor). Neu `services/vehicleModel.js` mit `modelFromVin()`, `resolveModel()` und `usableBatteryKwh()`; letztere nimmt das Badging (fahrzeuggenau), sonst einen Wert je Baureihe, sonst den bisherigen Default. Ein Badging ohne plausible Zahl (40–130 kWh) wird verworfen, statt eine Jahreszahl als Kapazität durchgehen zu lassen.

  Der Fahrzeug-Sync trägt das Modell künftig ein und **überschreibt einen vorhandenen Wert nie mit NULL** (sonst hätte der nächste Sync das gerade Ergänzte wieder geleert). Bestehende Fahrzeuge ohne Modell füllt die nächtliche Wartung einmalig aus der VIN nach.

---

## [v3.56.3] - 2026-09-01

### Behoben

- **Die nächtliche Wartung ließ täglich eine WAL-Datei in Datenbankgröße liegen.** Pro Mandant lief erst `wal_checkpoint(TRUNCATE)`, dann `VACUUM` — und VACUUM schreibt die **komplette** Datenbank in die WAL. Die blieb bis zum nächsten Lauf liegen: neben einer 58-MB-Datenbank eine 58-MB-WAL, also der doppelte Platzbedarf, jede Nacht neu erzeugt. Bei der Master-DB stand der Checkpoint schon immer nach dem VACUUM, bei den Mandanten-DBs davor. Jetzt wird nach dem VACUUM erneut gekürzt.

  An einer Kopie einer echten Datenbank gemessen: Checkpoint → WAL 0,0 MB, VACUUM → WAL 58,0 MB, zweiter Checkpoint → WAL 0,0 MB.

- **Der Checkpoint konnte still scheitern.** Er lief über `exec()`, dessen Rückgabe niemand ansah. SQLite meldet `{busy, log, checkpointed}` und tut nichts, wenn ein Leser eine Momentaufnahme hält — ein Checkpoint, der nichts tut und nichts sagt, lässt die WAL wachsen, bis der Plattenplatz auffällt. Jetzt über `pragma()` mit Auswertung; ein `busy` landet als `wal_checkpoint_busy` im Wartungs-Audit. Zusätzlich schreibt jeder Lauf die WAL-Größe (`wal_bytes`) mit, damit ein Rückstau sichtbar wird, statt entdeckt werden zu müssen.

> Nachtrag zur Auslieferung: Der Code dieser Version ging bereits mit PR #313 live, dort fehlten aber Versions-Bump und Changelog-Eintrag — beides wird hier nachgezogen. Zwischen dem Merge von #313 und dieser Version meldete `/api/health` deshalb `3.56.2`, obwohl der Fix bereits lief.

---

## [v3.56.2] - 2026-09-01

### Behoben

- **Der Hygiene-Check brach nach Abschnitt 5 ab — die Prüfungen 6 und 7 liefen auf dem Server nie.** `command -v docker` sagt nur, dass der *Client* installiert ist. Fehlen die Rechte am Daemon, liefern die Abfragen leere Ergebnisse: Der Check meldete daraufhin „Alle Container gesund", obwohl er nichts gesehen hatte, und starb anschließend an `docker images | wc -l` (unter `set -o pipefail` ein Fehlschlag, unter `set -e` das Ende des Skripts). Damit kamen **Datenbank-Integrität und TLS-Ablaufprüfung nie zur Ausführung** — ausgerechnet die beiden Prüfungen, deren Ausbleiben man erst bemerkt, wenn es zu spät ist. Jetzt wird die Erreichbarkeit des Daemons vorab geprüft und der Abschnitt bei fehlenden Rechten ehrlich übersprungen; die Abfragen können die Ausführung nicht mehr beenden.
- **Die Energie-Angabe der Markierung trug den Vorbehalt noch nicht.** Die Zeitraum-Summe markiert seit v3.56.0 mit `*`, wenn nicht alle Fahrten einen Energiewert tragen — die Summenleiste der markierten Fahrten tat das nicht, obwohl dort dieselbe Lücke entsteht. Beide Stellen verhalten sich jetzt gleich.

### Geändert

- Handbuch (6 Sprachen): Der Abschnitt zur Zeitraum-Summe beschrieb noch den Stand vor dem `*`-Marker („Energie erscheint nur, wenn …"). Er erklärt jetzt den Marker und den Tooltip.

---

## [v3.56.1] - 2026-09-01

### Behoben

- **Der Hygiene-Check meldete eine intakte Instanz als kaputt.** `scripts/hygiene-check.sh` prüfte nur, ob `backend/.env` *existiert* — nicht, ob der laufende Nutzer sie lesen darf. Auf dem Server gehört die Datei root und trägt 0600; ein Aufruf ohne `sudo` las sie als leer und meldete alle elf Pflicht-Schlüssel als fehlend. Genau so verliert ein Check seinen Wert: Wer den Fehlalarm einmal kennt, überliest beim nächsten Mal den echten Befund. Jetzt wird „vorhanden, aber nicht lesbar" als Hinweis mit Eigentümer, Rechten und dem `sudo`-Aufruf ausgegeben, und nur eine wirklich fehlende Datei bleibt ein Fehler.

---

## [v3.56.0] - 2026-09-01

### Neu

- **Verbrauchte Energie in der Zeitraum-Summe.** Die Fahrtenliste zeigt neben Kilometern und Fahrtenzahl jetzt auch die **Gesamtenergie in kWh** für den gewählten Zeitraum — dieselbe serverseitige Rechnung über alle Fahrten des Zeitraums, nicht nur über die geladenen. Damit beantwortet die Leiste beide Fragen auf einmal: „wie weit?" und „wie viel Strom?".

  Fehlt die Energie (reine GPS-Fahrten über OwnTracks tragen kein `energy_used_kwh`), bleibt der Wert weg statt „0,0 kWh" zu behaupten — eine Null wäre hier keine Messung, sondern eine Falschaussage.

- **Die kWh-Summe sagt jetzt, worauf sie sich stützt.** Tragen nicht alle Fahrten des Zeitraums einen Energiewert (reine GPS-Fahrten haben keinen), steht ein `*` am Wert und der Tooltip nennt das Verhältnis: „Summe aus 8 von 12 Fahrten — der tatsächliche Verbrauch liegt also höher." Ohne diesen Hinweis liest man die Zahl als Gesamtverbrauch, obwohl Fahrten fehlen. Dafür liefert `/api/trips/stats` neu das Feld `energy_trips`.

### Behoben

- **Der Ø-Verbrauch war unbrauchbar hoch.** `/api/trips/stats` rechnete `AVG(kWh ÷ km)` über die Einzelfahrten — ein ungewichteter Mittelwert. Eine 400-Meter-Fahrt mit Vorklimatisierung (0,8 kWh ⇒ 200 kWh/100 km) zählte damit genauso viel wie eine Autobahnetappe. Auf einem realen Bestand meldete die Kachel dadurch **96 kWh/100 km**. Im Test hebt eine einzige solche Kurzfahrt den Wert von 17,8 auf 78,3.

  Jetzt gewichtet: Gesamtenergie ÷ Gesamtstrecke × 100. Fahrten ohne erfassten Energiewert bleiben in beiden Summen außen vor, sonst würden ihre Kilometer den Schnitt künstlich drücken. Betrifft die Kachel „Ø Verbrauch" in der Fahrtenliste und im Dashboard; die Tooltips benennen die Rechnung jetzt.

---

## [v3.55.0] - 2026-09-01

### Behoben

- **Fahrwege in der Heatmap waren kaum zu erkennen.** Die Ebene lag auf blassem Violett (`#a78bfa`), 2 px breit und mit 55 % Deckkraft — auf den hellen OSM-Kacheln ging das unter, besonders wo sich viele Fahrten überlagern. Neu: kräftiges Magenta (`#c026d3`), 3 px, 80 % Deckkraft. Magenta kommt im Kartenbild sonst nicht vor und beißt sich nicht mit Rot (Fahrten), Grün (Ladevorgänge) oder Blau (Ladeorte). Wer die Farbe nie selbst geändert hat, bekommt die neue automatisch; eine eigene Farbwahl bleibt unangetastet.
- **Ein- und ausgeblendete Ansichten hielten nicht.** „Einstellungen → Navigationsleiste anpassen" schrieb Reihenfolge und Sichtbarkeit nur in den Browser-Speicher, während der Einrichtungs-Assistent dieselben Werte im Profil ablegt. Sobald dort einmal etwas gespeichert war, spielte `prefs.load()` bei jedem App-Start den Profil-Stand über die lokale Auswahl — eine gerade eingeblendete Ansicht war nach dem nächsten Laden wieder verschwunden. Beide Wege schreiben jetzt in dasselbe Profil, damit die Auswahl auch auf anderen Geräten gilt.

---

## [v3.54.0] - 2026-09-01

### Neu

- **Zeitraum und Markierung in der Fahrten-Auswertung.** Die Frage „wie viele Kilometer waren es in diesem Zeitraum?" ließ sich bisher nur über das Fahrtenbuch oder den Jahresbericht beantworten. Die Fahrtenliste hat jetzt eine eigene Zeitraum-Leiste: Schnellwahl (7 Tage, 30 Tage, dieser Monat, letzter Monat, dieses Jahr) oder freie Von/Bis-Grenzen. Rechts daneben steht die Summe des Zeitraums.

  Die Summe kommt **serverseitig** aus `/api/trips/stats` mit denselben Filtern wie die Liste — nicht aus den geladenen Zeilen. Das ist der Unterschied zwischen richtig und plausibel: die Liste ist auf 50 Fahrten paginiert, eine clientseitige Summe hätte bei jedem größeren Zeitraum still zu wenig angezeigt.

  Zusätzlich der Modus **Markieren**: Häkchen je Fahrt, „Alle geladenen" in der Abschnittsleiste, und eine fixe Leiste am unteren Rand mit Anzahl, Strecke, Energie, Ø-Verbrauch und Fahrzeit der Markierung. Diese Summe bezieht sich bewusst nur auf geladene Fahrten — für „alles im Zeitraum" ist die Zeitraum-Summe zuständig.

  Das Datumsfeld rechnet in **lokaler** Zeit (`von` = 00:00, `bis` = 23:59:59 des gewählten Tages). Ein am 1. gewählter Monatsanfang landet damit nicht wegen UTC-Versatz im Vortag.

### Behoben

- **Der Typ-Filter der Fahrtenliste war wirkungslos.** Das Frontend schickte `trip_type` an `GET /api/trips`, der Handler hat den Parameter nie gelesen — „Dienstfahrten" zeigte weiterhin alles. Jetzt wird er ausgewertet (gegen eine feste Werteliste geprüft, nicht durchgereicht).
- **Die Statistik-Karten ignorierten die Filter der Liste.** `/api/trips/stats` bekam nur `vehicle_id`; Fahrer- und Typ-Filter blieben außen vor. Liste und Kacheln beschrieben also verschiedene Mengen — mit Zeitraum wäre das sofort sichtbar falsch geworden. Beide Endpunkte teilen sich jetzt denselben Filter-Aufbau (`tripFilter()`).
- **Der Datums-Link der Aktivitäts-Heatmap ging ins Leere.** Ein Klick auf einen Tag navigiert seit jeher auf `/trips?date=YYYY-MM-DD`, die Fahrtenliste hat die Query aber nie ausgewertet — man landete auf der ungefilterten Liste. Der Tag wird jetzt als Zeitraum übernommen.
- **`/api/trips/logbook` schränkte nicht auf eigene Fahrzeuge ein.** Liste, Statistik und Fahrtwerte hatten den `restrictToOwnVehicles`-Guard, der Fahrtenbuch-Endpunkt nicht: ein normaler Nutzer konnte darüber Fahrten fremder Fahrzeuge desselben Mandanten lesen. Admins sehen weiterhin alles.

---

## [v3.53.0] - 2026-08-16

### Neu

- **Windows als Host (Docker Desktop + WSL2).** Anlass war eine Interessenten-Anfrage. Die Anwendung steckt ohnehin vollständig in Linux-Containern — Windows ist nur der Host, der Stack ist derselbe. Was fehlte, war der Weg dorthin und die Kenntnis der Fallstricke. Beides gibt es jetzt: `deploy/setup-windows.ps1` erzeugt `backend\.env` (inkl. zufälligem `JWT_SECRET` aus dem Krypto-RNG), schreibt eine passende `docker-compose.override.yml` und startet den Stack. `setup.sh` bleibt Linux-only (bash, apt, systemd, certbot).

  **Zwei Einschränkungen, beide an einem echten Docker-Daemon gemessen statt vermutet:**

  1. **Keine Fahrzeugbefehle.** `tesla-http-proxy` braucht den Bind-Mount `/etc/tesla-proxy` und die feste UID 988. Unter Windows bleibt der Service aus; das Backend startet trotzdem, weil sein `depends_on` jetzt auf `required: false` steht (Compose ≥ 2.20). Verifiziert: Mit Windows-Override enthält der Stack nur noch backend/frontend/nginx — **ohne** den sonst fälligen „depends on undefined service"-Abbruch. Alles Lesende bleibt vollständig.
  2. **`host.docker.internal` zeigt unter Docker Desktop woanders hin.** Der Daemon trägt den Namen selbst in die `/etc/hosts` jedes Containers ein, und dieser Eintrag **gewinnt gegen den Netzwerk-Alias** aus der Compose-Datei. Gemessen: mit Eintrag löst der Name auf das Host-Gateway (172.17.0.1) auf, ohne Eintrag auf den Proxy-Container. Signed Commands wären damit still am falschen Ziel gelandet. `PROXY_BASE` in `teslaApi.js` war hart verdrahtet und ist jetzt über `TESLA_PROXY_BASE` überschreibbar — der Linux-Default bleibt unverändert.

  **Weitere Härtung, die auch Linux zugutekommt:** `TESLA_PROXY_CONFIG_DIR` und `TESLA_PROXY_UID`/`GID` ersetzen die hart kodierten Werte `/etc/tesla-proxy` und `988:988`. Neu ist dafür ein `.env.example` in der **Projektwurzel** — mit dem ausdrücklichen Hinweis, dass Compose seine `${...}`-Platzhalter aus *dieser* Datei ersetzt und ein Eintrag in `backend/.env` dafür **wirkungslos** ist (nachgemessen, weil die umgekehrte Annahme näherliegt).

  **Bewusst nicht gebaut:** eine Windows-eigene HTTPS-Lösung. Tesla verlangt eine öffentlich erreichbare HTTPS-Adresse für Anmeldung, Partner-Registrierung und Fleet Telemetry — das gilt für jede Heiminstallation gleichermaßen und steht seit jeher in `14-network-access.*`.

  **Ehrlich ausgewiesen:** Der Docker-Build-Gate baut Linux-Images für amd64/arm64; **ein Windows-Host wird nirgends automatisiert geprüft.** Die Plattform-Tabelle in `docs/02-deployment.*` (×7) führt Windows deshalb mit einer Fußnote „läuft, aber nicht CI-getestet", und die README-Plattformzeile (×7) nennt die Einschränkung „ohne Fahrzeugbefehle" direkt mit.

## [v3.52.5] - 2026-08-16

### Dokumentation

- **Proxy-Modus verschwieg die Rate-Limits — genau die Lücke, durch die v3.52.4 entstand.** `setup.sh` fragt beim Setup, ob bereits ein Reverse-Proxy läuft; in diesem Modus legt es **keine** nginx-Konfiguration an und gab bisher nur `proxy_pass http://127.0.0.1:8080;` aus. Was der eigene Proxy an Limits nachbauen muss, stand nirgends — weder im Skript noch in `docs/02-deployment.*`, das den Proxy-Modus überhaupt nicht erwähnte. Wer dieser Anleitung folgte, landete zwangsläufig bei dem Fehlerbild aus v3.52.4: Ein Karten-Zoom (50–150 Kacheln über `/api/tiles/`) und ein Seitenwechsel (15–26 API-Calls) teilen sich ein knappes Limit, die App rendert halb, und nur ein Neuladen scheint zu helfen.

  Geschlossen an allen drei Stellen, an denen jemand danach sucht: `setup.sh` gibt die drei empfohlenen Limits jetzt direkt beim Setup aus; `docs/02-deployment.*` (×7) bekommt den Abschnitt „Betrieb hinter einem eigenen Reverse-Proxy" mit Tabelle, Vorlagen-Verweis und der Erkennungsregel, welche Instanz ein 429 geschickt hat; das Handbuch (×6) einen Fehlerbehebungs-Eintrag, damit auch Nutzer ohne Serverzugang das Symptom einordnen können.

  **Nicht angefasst:** README ×7 — dort geht es um Funktionen, nicht um Betrieb; die einzigen „Proxy"-Treffer betreffen `tesla-http-proxy` und damit ein anderes Thema (geprüft, nicht angenommen).

## [v3.52.4] - 2026-08-16

### Behoben

- **„Ich muss oft neu laden, um eine andere Seite zu öffnen" — 429 durch zu knappen Burst am Reverse-Proxy.** Gemessen an der Referenzinstallation: 40 parallele Anfragen auf `/api/health` ergaben 20× 200 und 20× 429; der Header `x-retry-in` weist die Drosselung dem vorgelagerten Traefik zu, nicht der App (deren eigenes Limit meldete zeitgleich noch 93 von 120 frei). Der Traefik-Router für `PathPrefix(/api/)` hing an einer Rate-Limit-Middleware mit `burst: 20` — und dieser Pfad umfasst auch `/api/tiles/{z}/{x}/{y}`, den OSM-Kachel-Proxy. **Damit wiederholte sich auf der Traefik-Ebene exakt der Fehler, der für nginx längst behoben war** (eigene `zone=tiles`, PR #213): Ein Karten-Zoom lädt 50–150 Kacheln in einem Rutsch und leert den Burst-Eimer vollständig. Auch ohne Karte reicht es aber schon: Ein Seitenwechsel im SPA feuert 15–26 API-Calls (Dashboard ~15 inkl. der immer eingehängten Widgets, Laden/Batterie je +11, Routenplaner +18) — mehr, als `burst: 20` durchlässt.

  **Die eigentliche Härtung steckt im Frontend:** `api.js` behandelte 429 überhaupt nicht. Die Promise rejectete, die View blieb ohne Daten stehen, und das Neuladen wirkte wie eine Lösung — es wartete in Wahrheit nur, bis sich der Eimer wieder gefüllt hatte. Jetzt werden gedrosselte Anfragen bis zu dreimal wiederholt: Wartezeit aus `x-retry-in` (Traefik) bzw. `retry-after` (nginx/express), sonst exponentiell, gedeckelt auf 4 s. **Alle Retries laufen über einen gemeinsamen Takt** und werden um 150 ms gestaffelt — ohne das liefen 20 gleichzeitig abgewiesene Requests auch gleichzeitig wieder in dasselbe Limit. Ein 429 heißt, dass die Anfrage nicht verarbeitet wurde; sie darf deshalb auch für POST/PUT wiederholt werden.

  Neuer, nicht blockierender Hinweis `ThrottleNotice` (i18n ×7), damit eine kurz unvollständige Seite nicht wie ein Fehler aussieht. **Bewusst ohne Ursachen-Behauptung:** Der Browser sieht nur, *dass* gedrosselt wird — ob Proxy oder App, kann er nicht unterscheiden.

  **Was der Retry NICHT abdeckt:** Die Karten-Kacheln selbst. Leaflet lädt sie über `<img>`-Elemente (`lib/tiles.js`), nicht über axios — der Interceptor sieht sie nie. Für sie zählt weiterhin allein die Ausnahme am Reverse-Proxy plus der dort schon vorhandene Tile-Retry. Der Frontend-Fix schützt die *übrigen* API-Calls, die bisher als Kollateralschaden mit 429 abgewiesen wurden.

  Für Selfhoster mit eigenem Proxy neu dokumentiert: `deploy/traefik-dynamic.example.yml` (Gegenstück zu `nginx-host.conf.template`) und eine Tabelle in `deploy/README.md` mit den drei Limits und der Erkennungsregel, welche Instanz ein 429 geschickt hat (`x-retry-in` → Traefik, HTML-Fehlerseite → nginx, `ratelimit-*` → App).

  **Merke:** Nicht die Dauerrate war falsch, sondern der Burst — 120/min deckt den Bedarf, 20 auf einen Schlag nicht. Und: Ein Limit, das an einer Stelle korrigiert wurde, muss bei jedem Wechsel der Edge-Schicht mitwandern; die nginx-Config auf dem Host trägt den Fix seit PR #213, war aber gar nicht mehr im Anfrageweg.

## [v3.52.3] - 2026-08-14

### Behoben

- **Grüne Wochenreports blieben als offene Issues liegen.** Der wöchentliche Commit-Quality-Report legt auch dann ein Issue an, wenn alles in Ordnung ist („✅ … Alle Commits konform"). Geschlossen hat sie niemand — am 14.08.2026 lagen drei solcher Erfolgsmeldungen seit Wochen offen (#256, #264, #278). Eine Issue-Liste, in der Erfolge stehen bleiben, verliert genau die Aussagekraft, für die sie da ist: Man sieht nicht mehr auf einen Blick, ob etwas Aufmerksamkeit braucht. Die drei Altfälle sind geschlossen, der Nachweis bleibt in ihnen vollständig lesbar.
- **Neuer Workflow `report-autoclose.yml`**, damit das nicht wiederkehrt: Ein Report mit den Labels `quality` oder `weekly-report`, dessen Titel mit ✅ beginnt, wird beim Anlegen sofort mit Begründung geschlossen. Meldet ein Report ein Problem (❌/⚠️ oder ein anderer Titel), bleibt er unangetastet offen. Bewusst titel- und labelbasiert statt autorbasiert — der Report kommt von einem Agenten unter einem echten Nutzerkonto, ein Autorfilter würde alle handgeschriebenen Issues miterfassen.

### Geändert

- **Entwicklungsstand in `CLAUDE.md` nachgezogen** — er stand noch auf v3.51.11, während `main` bereits bei v3.52.2 war. Die Versionen v3.51.12 bis v3.52.2 sind ergänzt.

## [v3.52.2] - 2026-08-13

### Behoben

- **`docker-compose.prod.yml` überschrieb das Backend-Image mit einer lokalen Datei.** Die Datei `backend/src/routes/system.js` war als Single-File-Bind-Mount eingehängt. Ein solcher Mount gewinnt immer gegen die Datei im Image — läuft der Checkout also auf einem älteren Stand oder einem Branch, bekommt der Container still ein anderes Backend als das gebaute Image. Auf der Referenzinstallation lief dadurch ein Backend mit 43 statt 46 Routen; es fehlten `GET /api/system/self-check`, `POST /api/system/self-check/run` und `POST /api/system/telemetry-backfill`, ohne dass ein Deploy je einen Fehler meldete. Der ursprüngliche Zweck des Mounts (`/container-restart` und der `generateVAPIDKeys`-Fix gegen Image-Updates absichern) ist längst erfüllt — beides ist seit Langem im Image. Der Mount ist entfernt; die Datei kommt jetzt wieder aus dem Image und folgt damit jedem Update.

### Hinweis für Installationen vom 2026-08-12

Zwischen **17:43 und 22:27 UTC am 12.08.2026** stand in `main` eine fehlerhafte `deploy/nginx-internal.conf` mit einem doppelten `location /`-Block. nginx startet damit nicht (`[emerg] duplicate location "/"`), der Stack bleibt auf 502 hängen. Wer in diesem Zeitfenster geklont oder gezogen hat, holt den Fix mit einem einfachen `git pull` und startet nginx neu:

```bash
git pull
docker compose -f docker-compose.prod.yml up -d --force-recreate nginx
```

Alle Clones vor oder nach diesem Fenster sind nicht betroffen.

### Geändert (Deploy-Pipeline, nur für Betreiber mit GitHub-Actions-Deploy)

- **Der Deploy respektiert jetzt eine vorhandene `docker-compose.override.yml`.** Bisher war `-f docker-compose.prod.yml` an allen Aufrufstellen fest verdrahtet — mit explizitem `-f` lädt Compose die Override aber nicht mehr automatisch dazu. Host-Anpassungen darin wurden vom Deploy stillschweigend übergangen, während `update.sh` sie beachtete. Ohne Override ändert sich nichts.
- **Der Post-Deploy-Healthcheck prüft im nginx-Container statt über den Host-Port.** Er testet dieselbe Kette (nginx → Backend) und funktioniert unabhängig davon, ob ein Host-Port gemappt ist. Der Standard `0.0.0.0:8080` bleibt unverändert — der Zugriff aus dem Heimnetz auf eine Raspberry-Pi-Installation hängt daran.
- **Der Deploy bricht ab, wenn der Server-Checkout nicht `main` folgt**, statt Erfolg zu melden. Zuvor konnte ein Deploy zwei Monate lang grün melden, ohne die Host-Dateien je zu aktualisieren.
- **Ursache dafür behoben:** Das Deploy-Skript setzte am Ende `git update-index --skip-worktree` auf die Overlay-Dateien — genau diese Bits ließen den `git reset --hard` im *nächsten* Lauf scheitern (`Entry '…' not uptodate. Cannot merge.`). Ein Deploy vergiftete den folgenden. Die Bits werden jetzt vor dem Reset gelöst.

---

## [v3.52.1] - 2026-08-07

### Behoben

- **Rotation und Selbsttest kamen mit verschlüsselten Sicherungen nicht zurecht.** Auf dem Server verschlüsselt `sanitize-backups.sh` die Sicherungen nachträglich (AES-256) und hängt `.enc` an den Dateinamen. Die Rotation in `saveLocal()` und `writeDbSnapshot()` filterte aber strikt auf `.json` bzw. `.db.gz` — nach dem ersten Verschlüsselungslauf hätte sie **nie wieder** eine Datei gefunden, und die Sicherungen wären unbegrenzt gewachsen. Bei rund 115 MB pro Nacht und 3 GB freiem Platz wäre das binnen weniger Wochen eine volle Platte gewesen. Ebenso hätten `backup_snapshot` und `backup_integrity` im Selbsttest ab dem Verschlüsselungslauf täglich „Datei fehlt" gemeldet, obwohl beide Sicherungen einwandfrei erzeugt wurden. Rotation und Prüfungen akzeptieren jetzt beide Varianten; bei einer verschlüsselten Sicherung meldet die Integritätsprüfung ehrlich, dass sich die Struktur ohne Schlüssel nicht prüfen lässt, und beurteilt nur Vorhandensein und Größe.

---

## [v3.52.0] - 2026-08-07

### Hinzugefügt

- **Nächtlicher Datenbank-Snapshot — der Weg zurück, der im Ernstfall funktioniert.** Der Auto-Backup schreibt jetzt zusätzlich zum JSON eine komprimierte Kopie der Tenant-DB (`tesla-carview-snapshot-<slug>-YYYY-MM-DD.db.gz`). Hintergrund: Das JSON-Backup ließ sich zwar wieder erzeugen (v3.51.12), aber nicht mehr zuverlässig **einspielen** — `POST /api/data/restore` lädt die gesamte Sicherung als Objektgraph in den Speicher, gemessen 405 MB Spitzenbedarf bei 92 MB Datei. Bei rund 174 MB laufendem Backend und 590 MB Container-Limit ist das nicht tragfähig, und die Sicherung wächst täglich. Kleine Umbauten helfen dabei nicht: `readFileSync` mit Encoding statt Puffer war mit 570 MB sogar schlechter, Puffer-vor-dem-Parsen-freigeben und Puffer-direkt-parsen lagen bei 407 bzw. 409 MB — der Objektgraph selbst ist die Kosten. Der Snapshot umgeht das Problem vollständig: `VACUUM INTO` erzeugt einen transaktional konsistenten Stand (anders als ein Dateikopie, die im WAL-Modus zerreißen kann), SQLite erledigt das intern ohne den Node-Heap zu belasten, und das anschließende Gzip läuft streamend. Gemessen an einer 44-MB-Datenbank: 20,7 MB Ergebnis in rund 1 s bei **137 MB Spitzenspeicher** statt 405 MB. Der Snapshot wird entpackt und an die Stelle der Datenbank gelegt — fertig, unabhängig von der Datenmenge. Verifiziert: `integrity_check` ok, alle 350.000 Testzeilen vorhanden, Inhalte identisch zum Original.
- **Selbsttest überwacht den Snapshot.** Neuer Check `backup_snapshot` prüft Alter, Größe und Anzahl der vorgehaltenen Snapshots — bewusst anhand der Datei auf der Platte statt eines Statusfelds. Genau ein solches Feld meldete im Juli 17 Tage lang fälschlich Erfolg, weil der Prozess vor dem Schreiben des Fehlers starb.

### Geändert

- **Aufbewahrung für Snapshots getrennt einstellbar** (`backup.snapshot_retention_days`, Standard 14 Tage; abschaltbar über `backup.db_snapshot`). Bewusst kürzer als beim JSON: Snapshots dienen der schnellen Wiederherstellung, nicht der Archivierung — und bei 30 Tagen Aufbewahrung summieren sich allein die JSON-Sicherungen auf mehrere Gigabyte.

### Behoben

- **Doku beschrieb eine Sicherung, die so nicht funktioniert.** `docs/11-operations` empfahl für CLI-Backups `sqlite3 … '.backup …'` — das SQLite-CLI ist im Image aber gar nicht installiert. Ersetzt durch `VACUUM INTO` über das mitgelieferte `better-sqlite3`, ergänzt um eine Anleitung zum Zurückspielen des Snapshots (DE + EN).

---

## [v3.51.12] - 2026-08-06

### Behoben

- **Auto-Backup riss jede Nacht das Backend um — seit 17 Tagen kein Backup mehr.** Befund im Produktivbetrieb: Zwischen 02:00 und 03:00 UTC starb der Backend-Prozess rund 31-mal pro Nacht mit `FATAL ERROR: Reached heap limit — JavaScript heap out of memory`; das letzte erfolgreiche Backup stammte vom 20.07. Ursachenkette: `buildBackupPayload()` lud alle 27 Tabellen per `.all()` als vollständigen JS-Objektgraph in den Heap, `JSON.stringify()` legte eine zweite Kopie als String daneben. Bei einer 43-MB-Tenant-DB ergibt das rund 92 MB JSON und im Heap ein Vielfaches davon — deutlich über dem V8-Limit des Containers. Fix: `writeBackupJson()` schreibt das JSON zeilenweise per `.iterate()` und 1-MB-Puffer direkt auf Platte. Nachgemessen gegen eine 44-MB-Datenbank bei identischem Heap-Limit: vorher Absturz bei 328 MB Heap, nachher 92 MB Datei in 0,7 s bei 31 MB Heap. Das Backup-Format (Version 2) bleibt unverändert, bestehende Sicherungen bleiben lesbar.
- **Aus einem fehlgeschlagenen Backup wurde eine Absturzschleife.** Die Tagesmarke `lastRunDay` lag ausschließlich im Prozessspeicher. Nach jedem Absturz war sie verloren, die konfigurierte Stunde galt weiterhin — der Backup-Versuch startete sofort erneut und riss den Prozess wieder mit, eine volle Stunde lang. Die Marke wird jetzt als `backup.last_attempt_day` in `tenant_settings` und **vor** dem Lauf gesetzt, überlebt damit einen Absturz und begrenzt den Schaden auf einen einzelnen fehlgeschlagenen Versuch pro Tag.
- **Der Selbsttest meldete den Ausfall nicht.** `Number(bc.last_run)` wurde auf einen ISO-String angewendet und ergab immer `NaN`, wodurch jeder Zeitvergleich fehlschlug und `backup_recent` dauerhaft auf „warn" stand — unabhängig vom tatsächlichen Zustand und damit ohne Aussagewert. Jetzt via `Date.parse()` mit `Number.isFinite()`-Prüfung; die Warnung nennt zusätzlich das Alter des letzten Laufs in Tagen.
- **Backup-Download konnte das Backend on-demand abschießen.** `GET /api/data/backup` baute denselben vollständigen Objektgraphen im Speicher auf. Ein Klick auf „Backup herunterladen" hätte im Produktivbetrieb denselben Heap-Überlauf ausgelöst und den Prozess für alle Nutzer beendet, nicht nur die eigene Anfrage. Der Export läuft jetzt über eine temporäre Datei, die per Stream ausgeliefert und danach wieder entfernt wird.
- **Integritätsprüfung des Backups las die gesamte Datei in den Speicher.** `backupIntegrity()` machte `JSON.parse(readFileSync(...))` über die komplette Sicherung und wäre am selben Limit gescheitert. Geprüft werden jetzt der `meta`-Block am Dateianfang (er trägt die Tabellenliste), das Dateiende als Beleg für einen vollständigen Schreibvorgang und die Dateigröße — ohne Voll-Parse.

---

## [v3.51.11] - 2026-07-27

### Behoben

- **Telemetry-Fahrten bekommen jetzt SoC, Odometer und Verbrauch.** Sven-Report: 20-km-Fahrt zeigt „Verbrauch –" und „SoC –% → –%". Ursache in `fleetTelemetry.js`: Beim Fahrt-Start/-Ende wurden `start_/end_soc` und `start_/end_odometer_km` nur aus genau der Telemetry-Nachricht gelesen, die den Gear-Wechsel meldet — Tesla streamt SoC/Odometer aber in separaten Nachrichten, die Werte blieben daher fast immer NULL, obwohl sie während der Fahrt laufend als `telemetry_points` gespeichert wurden (Beleg-Fahrt: 578 Punkte, davon 125 mit SoC und 49 mit Odometer). Zusätzlich berechnete der Telemetry-Pfad `energy_used_kwh` überhaupt nie — das tat bisher nur der Polling-Pfad (`dataSync.finishOdometerTrip`), und der stand wegen des erreichten Monats-Caps (1000 Calls) still. Fix: Neuer Nachzug `enrichClosedTrip()` beim Fahrt-Ende füllt SoC/Odometer per COALESCE aus dem ersten/letzten non-NULL-Trackpunkt (analog zum bestehenden Lat/Lon-Nachzug) und berechnet den Verbrauch aus dem SoC-Delta (gleiche Formel wie der Polling-Pfad). Bewusst kein Ledger-Eintrag — System-Schreibpfade ledgern nicht, der Ledger sichert User-Edits ab.

### Hinzugefügt

- **Backfill für bestehende Telemetry-Fahrten.** `backfillTelemetryTrips()` zieht SoC/Odometer/Verbrauch für bereits abgeschlossene Telemetry-Fahrten aus ihren vorhandenen `telemetry_points` nach — bereits gesetzte Werte werden nie überschrieben. Läuft nächtlich als Wartungs-Task (`telemetry_backfill` im Maintenance-Log) und on-demand via `POST /api/system/telemetry-backfill` (Admin-only, auditiert, Limit ≤ 1000 pro Aufruf).

---

## [v3.51.10] - 2026-07-27

### Entfernt

- **`wiki-sync.yml`-Workflow + `.github/wiki/*.md` entfernt (Datenverlust-Bug).** Der Workflow überschrieb das GitHub-Wiki bei jedem Push, der `docs/**` oder `.github/wiki/**` berührt, blind (`cp`) mit der eingecheckten `.github/wiki/*.md`-Quelle. Diese Quelle war seit Monaten veraltet, weil das Wiki durchgehend direkt im separaten Wiki-Repo gepflegt wurde (u. a. Doku-Sync-Einträge in diesem Changelog, „Wiki × 7 Sprachen, gepusht"). Ein Re-Run eines alten Workflow-Laufs (Bezug: PR #245 vom 23.07.) hat dadurch am 27.07. ganze Feature-Sektionen aus allen 7 `Features.md`-Sprachvarianten gelöscht (Dienstwagen-Steuer, Manipulationssicheres Fahrtenbuch, Fahrtwerte/Heatmap/Zonen-Analyse, App-Hub, Ladeplaner, Dienstlich/Privat-Erstattung, PV-Überschussladen, SoH-Zertifikat) — der Schaden wurde noch am selben Tag im Wiki-Repo repariert. **Sven-Entscheidung:** Workflow ersatzlos entfernen statt reparieren, da die tatsächliche Praxis (direkte Wiki-Pflege) ohnehin die einzig gültige Quelle ist und ein zweiter, veralteter Snapshot nur ein wiederkehrendes Risiko darstellt.

---

## [v3.51.9] - 2026-07-27

### Geändert

- **Doku-Sync: Routenplaner-Wunschzettel + Dienstwagen-BEV-Umstellung nachgezogen.** Die 5 Routenplaner-Features (v3.51.4–v3.51.8) und die BEV-only-Vereinfachung der Dienstwagen-Versteuerung (v3.51.3) waren zwar im CHANGELOG/CLAUDE.md erfasst, aber nicht vollständig in die Nutzer-Doku übernommen. Nachgezogen: In-App-Handbuch (alle 6 Sprachen: Routenplaner-Sektion um Gesamtreisezeit/Teilstrecken, Pausen, Anbieter-Filter, Community-Kommentare erweitert; Dienstwagen-Sektion in DE/EN auf BEV-only reduziert), README ×7 (Feature-Tabellenzeilen ergänzt), Wiki (`Features.md` + 6 Sprachvarianten). Dienstwagen-Versteuerung bleibt bewusst nur DE/EN dokumentiert (deutsches Steuerthema, wie schon bei v3.45.0 entschieden — keine Rückwirkung auf ES/FR/TR/EL, die diese Sektion nie hatten).

---

## [v3.51.8] - 2026-07-26

### Hinzugefügt

- **Routenplaner: Community-Kommentare zu Ladestationen (fünftes und letztes Ergebnis des Routenplaner-Wunschzettels).** Beim Öffnen eines Ladestations-Popups werden jetzt bis zu 3 aktuelle OpenChargeMap-Nutzerkommentare nachgeladen und angezeigt (Autor, Datum, Text) — dort erwähnen Nutzer teils Ausstattungsdetails wie WC-Sauberkeit im Freitext. **Bewusst keine eigene Bewertungs-Datenbank:** TeslaView ist ein Multi-Tenant-Selfhoster ohne zentralen Server; eine echte plattformübergreifende Community-Bewertung bräuchte einen zentralen Dienst, den es nicht gibt. OpenChargeMap hat zudem kein strukturiertes Amenity-Feld (kein dediziertes WC/Ausstattungs-Datenfeld) — nur Freitext-`UserComments`. Neuer Endpoint `GET /api/routing/chargers/:id/comments` fragt gezielt nur die angeklickte Station ab (`chargepointid` + `includecomments=true`), bewusst NICHT bulk bei der Kartenanzeige aller Stationen (Performance). **Sicherheit:** Community-Freitext ist unkuratierter Fremdinhalt — alle Werte (Name, Anbieter, Kommentarautor, Kommentartext) werden vor der HTML-Interpolation ins Kartenpopup escaped, live mit einem `<script>`-Injection-Testkommentar verifiziert (landet als harmloser Text, kein ausführbares Element). i18n ×7 (4 neue Keys).

## [v3.51.7] - 2026-07-26

### Hinzugefügt

- **Routenplaner: Anbieter-Filter für Ladestationen (viertes Ergebnis des Routenplaner-Wunschzettels).** Neue Chip-Leiste „Nach Anbieter filtern" — erscheint, sobald Ladestationen eingeblendet sind und mehr als ein Anbieter gefunden wurde. Auswahl wirkt sowohl auf die Kartenanzeige (sofort, clientseitig) als auch auf die automatische Ladeplan-Berechnung (`allowed_operators` an `POST /api/routing/plan`, serverseitig gefiltert vor `planChargingStops()`). Leere Auswahl = alle Anbieter erlaubt (Standard); ein Klick auf einen Chip schränkt auf genau diesen Anbieter ein (Inklusions-Filter, kein Ausschluss). Backend liefert `operator` pro Ladestation schon länger, nur ungenutzt für Filterung. **Live verifiziert** (OpenChargeMap-Antwort gemockt, da lokal kein API-Key konfiguriert): 4 synthetische Stationen (2× EnBW, 1× Tesla Supercharger, 1× Ionity), Auswahl „EnBW" reduziert die Kartenmarker von 5 auf 3 (die 2 EnBW-Stationen + 1 weiterer Marker).

## [v3.51.6] - 2026-07-26

### Hinzugefügt

- **Routenplaner: manuelle Pausen-Eingabe (drittes Ergebnis des Routenplaner-Wunschzettels).** Neue Sektion „Pausen" — eine oder mehrere Pausen mit optionaler Bezeichnung und Dauer (Minuten) lassen sich hinzufügen und wieder entfernen. Fließen in die bestehende Ankunfts-/Abfahrtszeit-Berechnung ein (`Gesamtzeit = Fahrzeit + Ladezeit + Pausenzeit`) sowie in den ICS-Kalenderexport. Rein clientseitig für die aktuelle Sitzung — keine Persistenz mit gespeicherten Routen (im Unterschied zu Zwischenstopps), da der Kernwunsch die Zeitrechnung war. i18n ×7 (`routes.breaksTitle`/`breakDefaultLabel`/`noBreaks`/`breakLabelPlaceholder`).

## [v3.51.5] - 2026-07-26

### Hinzugefügt

- **Routenplaner: Lademengen-Forecast (kWh) je Ladestopp (zweites Ergebnis des Routenplaner-Wunschzettels).** Der Ladeplan zeigte bisher nur die SoC-Differenz (Ankunft% → Abfahrt%) und die Ladedauer je Stopp, nicht die tatsächlich nachgeladene Energiemenge — obwohl das Backend sie längst berechnet (`kwh2add`, Grundlage der Ladedauer-Schätzung), aber nie zurückgab. Neu: `stops[].kwh_added` je Stopp + `total_kwh_added` als Routensumme, im Frontend neben der bestehenden Ladedauer/Leistungs-Zeile sowie als neue Gesamtsummen-Zeile angezeigt. i18n ×7 (`routes.kwhAdded`/`totalKwhAdded` — eigener Namespace, keine Kollision mit dem bereits bestehenden `charging.kwhAdded` aus v3.50.0).

## [v3.51.4] - 2026-07-26

### Hinzugefügt

- **Routenplaner: Gesamtreisezeit und Teilstrecken-Aufschlüsselung (erstes Ergebnis des Routenplaner-Wunschzettels).** `RoutePlanner.vue` berechnete Fahrzeit und Ladezeit pro Stopp bereits intern, zeigte aber weder die kombinierte Gesamtreisezeit (Fahren + Laden) noch eine Aufschlüsselung nach Teilstrecken bei Zwischenstopps. Neu: Zeile „Gesamtreisezeit" (nur sichtbar, wenn ein Ladeplan vorliegt) sowie eine Liste „Teilstrecken" (Start→Wegpunkt 1, Wegpunkt 1→Wegpunkt 2, …, letzter Wegpunkt→Ziel) mit Distanz und Dauer je Segment — erscheint nur bei mindestens einem Zwischenstopp, sonst wäre sie identisch zur Gesamtstrecke. **Backend-Fund dabei:** `fetchValhalla()` (Umgehungsoptionen „Autobahn/Maut/Fähre meiden") fasste alle Segmente zu einer Geometrie zusammen und warf die Dauer/Distanz pro Segment weg, obwohl Valhalla sie selbst liefert (`data.trip.legs[].summary`) — OSRM lieferte sie schon immer nativ. Jetzt liefern beide Routing-Pfade `legs` im selben Format. i18n ×7 (`routes.start/totalTripTime/plusChargeTime/legs`). Live gegen echtes OSRM verifiziert (Stuttgart → Geislingen → Ulm: 2 Teilstrecken, 59 km/53 min + 32 km/34 min = 90 km/1h 27 min, stimmt exakt mit der Gesamtstrecke überein).

## [v3.51.3] - 2026-07-26

### Geändert

- **Dienstwagen-Versteuerung: nur noch reine E-Fahrzeuge (BEV).** Der Rechner unter `/dienstwagen-steuer` bot bislang auch Plug-in-Hybrid und Verbrenner als Fahrzeugtyp an. Auf Svens Wunsch entfernt: Fahrzeugtyp-Auswahl, E-Reichweite- und CO₂-Eingabe fallen weg, `determineFactor()` rechnet nur noch die BEV-Viertelung/-Halbierung (0,25 % bis 100.000 € BLP seit 01.07.2025 / 70.000 € 2024–06/2025 / 60.000 € 2019–2023, sonst 0,5 %). Die tote PHEV-Reichweiten-Hilfsfunktion wurde mit entfernt.

## [v3.51.2] - 2026-07-26

### Behoben

- **Verbrauchsanzeige zeigte „0.0 kWh/100km" statt „–" bei Fahrten ohne Fahrzeugdaten.** In `Trips.vue`, `Dashboard.vue` und `TripDetail.vue` prüfte die Verbrauchsberechnung nur `distance_km`, nicht `energy_used_kwh` — bei `null`-Energie ergibt `null / distance_km * 100` in JavaScript `0`, also einen irreführenden Verbrauchswert statt eines ehrlichen „–". Betroffen sind vor allem Fahrten ohne Tesla-Fahrzeugverbindung: `owntracks.js` schreibt beim Abschluss einer reinen GPS-Fahrt (Smartphone-Tracking) bewusst weder `energy_used_kwh` noch `start_soc`/`end_soc`, da hierfür keine Fahrzeugdaten vorliegen. Seit Tesla im Mai/Juni 2026 den Community-Workaround für Owner-API-Tokens deaktiviert hat, läuft ein Teil der Fahrten nur noch über diesen GPS-Pfad — daher trat der Anzeigefehler „immer" auf (Sven-Report). Die Tabelle unter `/fahrtwerte` hatte diesen Guard bereits korrekt (Backend `trips.js`); jetzt konsistent an allen drei Frontend-Stellen nachgezogen. Kein Datenerfassungs-Bug — „–" ist die ehrliche Antwort für Fahrten ohne Fahrzeugtelemetrie.

## [v3.51.1] - 2026-07-25

### Behoben

- **Fahrtwerte-Tabelle: fehlende Spalten waren nur ungescrollt.** Die Tabelle unter `/fahrtwerte` hat 12 Spalten und ist auf den meisten Bildschirmen breiter als der Viewport. macOS und iOS blenden die Scrollbar standardmäßig aus, wodurch es keinen sichtbaren Hinweis gab, dass rechts noch mehr Spalten liegen — es wirkte, als fehlten sie (Sven-Report: „man kann nicht alle Spalten sehen"). Gemessen: 179 px Überhang bei 1440 px Viewport-Breite.

  Die Tabelle bekommt jetzt einen rechten Fade-Hinweis, der nur sichtbar ist, solange ungesehene Spalten folgen, und verschwindet automatisch beim Durchscrollen. Ab Tablet-Breite (`sm:`, ≥ 640 px) bleibt zusätzlich die Datum-Spalte beim horizontalen Scrollen fixiert, damit der Bezug zur Zeile erhalten bleibt. Auf Handy-Breite bleibt sie unfixiert, weil gepinnte Spalte plus Fade dort zusammen 42,5 % des Viewports belegt hätten (gemessen bei 390 px) — dort löst der Fade-Hinweis die Discoverability allein. Keine Spalte wurde versteckt.

## [v3.51.0] - 2026-07-23

### Geändert

- **Raspberry Pi 4 ist jetzt die Mindestanforderung — Pi 3 und älter (32-Bit-ARM) werden nicht mehr unterstützt.**

  Der Grund liegt nicht bei Tesla Carview: **Node.js veröffentlicht ab Version 24 keine ARMv7-Images mehr**, weder alpine noch Debian. Seit dem Wechsel auf node:26 lässt sich das Backend-Image auf einem Pi 3 schlicht nicht mehr bauen — `docker buildx --platform linux/arm/v7` bricht mit „no match for platform in manifest" ab. Die Dokumentation hat den Support bis hierher weiterhin zugesichert; der neue Docker Build Gate hat die Lücke sichtbar gemacht.

  **Was sich konkret ändert:**
  - `deploy/setup.sh` erkennt 32-Bit-ARM (`armv6l`/`armv7l`/`armhf`) jetzt **vor** allen Installationsschritten und bricht mit einer Erklärung ab. Vorher lief das komplette Setup durch und scheiterte erst beim Image-Pull mit einer Meldung, die niemandem sagt, was zu tun ist.
  - README (7 Sprachen), Handbuch (6 Sprachen), Deployment- und Raspberry-Pi-Speicher-Dokumentation sowie das Wiki nennen durchgehend `linux/amd64 · linux/arm64` und weisen Pi 3 als nicht mehr unterstützt aus.

  **Wer auf einem Pi 3 läuft**, kann die vorhandene Installation weiter betreiben, bekommt aber keine neuen Images mehr. Sinnvoll ist der Umstieg auf einen Pi 4/5 (ARM64) oder einen beliebigen x86_64-Server. Wer bei 32-Bit-ARM bleiben muss, kann die Dockerfiles auf `node:22` zurücksetzen — die letzte Major mit ARMv7-Images. Das ist ein Fork-Pfad ohne künftige Node-Security-Updates und deshalb ausdrücklich keine Empfehlung.

  **Hinweis für Pi-4-Besitzer:** Ein Pi 4 kann 32-Bit-Raspberry-Pi-OS ausführen. Entscheidend ist die Ausgabe von `uname -m` — `aarch64` ist gut, `armv7l` nicht.


## [v3.50.2] - 2026-07-23

### Sicherheit

- **Alarm bei Drift im Build Gate.** Der wöchentliche `schedule`-Lauf erkannte zwar Basisimages, die unter *gleichem* Tag mit neuem Inhalt veröffentlicht wurden — dafür gibt es keinen Dependabot-PR —, aber ein rotes Ergebnis erreichte niemanden: Es hängt kein PR daran, und der fehlgeschlagene Cron-Lauf lag still in der Actions-Historie. Erkennen ohne Melden ist keine Überwachung.

  Ein roter Lauf öffnet jetzt **ein Sammel-Issue** (Label `security`), das bei weiteren Läufen aktualisiert und bei grünem Ergebnis automatisch geschlossen wird. Bewusst ein Issue statt eines externen Dienstes: Das braucht nur das `GITHUB_TOKEN` — kein Secret muss zwischen Systemen bewegt werden. Da dieses Repo öffentlich ist, nennt das Issue nur, *dass* der Lauf rot ist; die Funde stehen im Step-Summary.

  **Telegram ist optional** vorbereitet und bleibt inaktiv, solange `TELEGRAM_BOT_TOKEN` und `TELEGRAM_CHAT_ID` nicht als Repo-Secrets gesetzt sind.


## [v3.50.1] - 2026-07-23

### Sicherheit

- **npm aus dem Backend-Laufzeit-Image entfernt.** Das mit Node gebündelte npm unter `/usr/local/lib/node_modules/npm` bringt eigene Abhängigkeiten mit (`tar`, `undici`, `brace-expansion`), deren CVEs im Laufzeit-Image landen, obwohl kein Anwendungscode sie erreicht — darunter `CVE-2026-59873` (**CRITICAL**, `tar` → 7.5.19). Ein Base-Image-Update behebt das nicht: node:24-alpine und node:26-alpine liefern `tar` 7.5.16, ebenfalls unterhalb des Fixes.

  Der Container startet mit `node src/index.js`, ein Paketmanager wird zur Laufzeit nicht gebraucht. Nebeneffekt ist eine echte Härtung: Wer Code im Container ausführen kann, kann nichts nachinstallieren.

### Behoben

- **Dockerfile-Angaben zur Plattform-Unterstützung korrigiert.** Beide Dockerfiles sicherten `linux/arm/v7` (Pi 3) zu, obwohl **Node ab Major 24 keine arm/v7-Images mehr veröffentlicht** — weder alpine noch Debian. Mit dem Wechsel auf node:26 ist der Pi-3-Build faktisch entfallen; `docker buildx --platform linux/arm/v7` bricht mit „no match for platform in manifest" ab. Der neue Build-Gate hat das sichtbar gemacht.

  Die Kommentare nennen jetzt den tatsächlichen Stand (amd64 · arm64). Damit ist auch die frühere Begründung für den glibc-Builder im Frontend gegenstandslos — sie stützte sich auf ein fehlendes rolldown-Binding für arm/v7, das mangels arm/v7-Basisimage keine Rolle mehr spielt. `bookworm-slim` bleibt dennoch: Ein Wechsel auf alpine bringt messbar nichts, node:26-alpine, node:24-alpine, node:26-trixie-slim und node:26-bookworm-slim melden alle dieselben 4 behebbaren Findings.

  **Pi-3-Unterstützung ist damit eine offene Produktentscheidung** — wer sie zurück will, muss auf node:22 zurückgehen (letzte Major mit arm/v7). Dieser Release ändert die Unterstützungszusage in README und Handbuch bewusst nicht.

- **Docker Build Gate** (`.github/workflows/docker-build-gate.yml`) — Images werden jetzt **während des PRs** gebaut und das fertige Laufzeit-Image gescannt. Bisher lief der Docker-Build erst nach dem Merge (`deploy.yml` hängt an erfolgreichem CI auf `main`), ein PR mit getauschtem Base-Image war also ungetestet mergebar.

  **Der Multi-Arch-Job ist dabei der eigentliche Schutz.** Das Frontend baut für amd64, arm64 (Pi 4/5) und arm/v7 (Pi 3), und der Builder ist bewusst glibc-basiert (`bookworm-slim`), weil rolldown kein `@rolldown/binding-linux-arm-musleabihf` veröffentlicht. Ein gut gemeinter Wechsel auf `node:*-alpine` baut auf amd64 anstandslos durch und bricht ausschließlich auf arm/v7 — ohne Multi-Arch-Build im PR fällt das erst denen auf, die auf einem Pi 3 selbst bauen. Derselbe Fallstrick gilt im Backend für `better-sqlite3` und `argon2`.

  **Scan auf dem Image statt auf dem Dateisystem.** `trivy fs` in `security.yml` sieht Lockfiles, aber nicht den Laufzeit-Stand. Bei Multi-Stage-Builds meldet es CVEs aus Builder-Stages, die nie laufen: Ins `nginx:alpine`-Image wandert nur `/app/dist`. Ein Gate, das Builder-CVEs zählt, erzeugt Druck auf Änderungen ohne jeden Sicherheitsgewinn.

  **Secret-Scan im Image** — deckt ab, was `gitleaks.yml` prinzipbedingt nicht sieht: nicht das Repo, sondern was der Build ins Image *kopiert*. Ein `COPY . .` mit lückenhafter `.dockerignore` zieht `.env` in einen Layer, ohne Spur im Repo. Ein Fund ist immer hart rot; ausgegeben werden nur Datei und Regel, nie der Treffer selbst — dieses Repo ist öffentlich.

  Bewertung sonst bewusst eng: fehlgeschlagener Build oder behebbares CRITICAL im Laufzeit-Image blockieren, HIGH und Findings ohne verfügbaren Fix (`will_not_fix`) sind nur Report. Ein Gate auf unbehebbare Distro-CVEs wäre dauerhaft rot.


## [v3.50.0] - 2026-07-19

### Neu

- **„Wo lädst du am günstigsten?" — Ladepreis-Ranking.** Neue Sektion in der Ladeansicht, sortiert nach **€/kWh** statt nach Gesamtausgaben. Das ist bewusst etwas anderes als die bestehende Auswertung „Kosten nach Ort": Die zeigt, wo das meiste Geld hinfließt — typischerweise nach Hause, weil dort am meisten geladen wird. Der teuerste Ort ist selten derselbe.

  **Aufpreis gegen den eigenen Heimstrom** macht den Unterschied greifbar: Je Ort in Prozent, dazu die Gesamtsumme („so viel mehr als zu Hause in den letzten 365 Tagen"). Die Heim-Erkennung folgt derselben Definition wie das Abrechnungsmodul, statt eine zweite einzuführen.

  **Ladungen ohne hinterlegten Tarif zählen nicht als kostenlos.** Sie sind unbekannt, nicht gratis — würde man sie als 0 € mitrechnen, sähe jeder Ort künstlich günstig aus. Solche Ladungen bleiben aus der Preisrechnung heraus, die Abdeckung wird ausgewiesen, und unter 50 % bepreister Energie gibt es keine Gesamtaussage. Ausdrücklich als kostenlos markierte Ladungen zählen dagegen als echte 0 — und verwässern die Heim-Referenz nicht, weil sie dort ausgenommen sind. Orte unter 5 kWh erscheinen nicht im Ranking, damit eine einzelne Notladung keinen Preisrekord aufstellt. Backend `services/chargingPriceRanking.js` + `GET /api/charging/price-ranking`. i18n ×7. 46 Assertions.


## [v3.49.0] - 2026-07-19

### Neu

- **„Was verbrauchst du wirklich?" — Energiebilanz.** Neue Sektion im Energiebericht, die die meistgestellte Frage der Tesla-Community beantwortet. Teslas Anzeige zeigt nur den **Fahrtverbrauch**; Standby, Wächter-Modus und Ladeverluste tauchen dort nicht auf — bezahlt werden sie trotzdem. Die Bilanz stellt drei Zahlen nebeneinander, z. B. **Tesla 16,0 → Akku-zu-Rad 17,5 → Netz-zu-Rad 19,4 kWh/100 km (+21,5 %)**.

  Gebaut als **Leiter statt als eine fragile Gesamtbilanz**: (1) Fahrtverbrauch — Teslas Zahl, exakt. (2) Akku-zu-Rad — geladene Energie abzüglich Ladestandsänderung, enthält Standby und Wächter implizit, exakt. (3) Netz-zu-Rad — Sprosse 2 geteilt durch den gemessenen Ladewirkungsgrad (v3.48.0), als Schätzung gekennzeichnet. Fällt eine Datenquelle aus, endet die Leiter eine Sprosse früher, statt einen Faktor zu raten.

  **Ladestandskorrektur:** Ohne sie wäre die Bilanz wertlos — ein am Fensterende vollerer Akku sähe sonst wie Mehrverbrauch aus. Die Randwerte kommen aus den Batterie-Snapshots; fehlen sie, endet die Leiter bei Sprosse 1. Die nutzbare Kapazität wird aus Ladungen mit großem Ladehub **gemessen** (Median, fahrzeugspezifisch) statt geraten, mit Rückfall auf einen Standardwert.

  **Die Bilanzgleichung ist zugleich die Absicherung:** Bleibt zwischen geladener und erklärter Energie mehr als 15 % Residuum, ist die Aufzeichnung lückenhaft (fehlende Fahrten oder Ladungen) — dann erscheint **bewusst keine Zahl**, sondern der Grund im Klartext.

  **Standby wird nur aufgeschlüsselt, wenn die Schlafdaten den Zeitraum wirklich abdecken.** Der Schlaf-Monitor schreibt erst seit v3.47.1; für ältere Zeiträume gäbe es am Anfang keine Ereignisse, und eine Zeile „Standby: 0,0 kWh" wäre eine Behauptung statt einer Messung. In dem Fall bleibt der Anteil im Residuum. Backend `services/energyBalance.js` + `GET /api/energy/balance`. i18n ×7. 48 Assertions.


## [v3.48.0] - 2026-07-19

### Neu

- **Ladewirkungsgrad — wo verpufft mein Strom?** Neue Sektion in der Ladeansicht: Wie viel der bezogenen Energie kommt tatsächlich im Akku an? Tesla zeigt nur, was im Akku ankam; was die Wallbox gezogen hat, stand bisher nirgends. Die Differenz ist Ladeverlust — an einer 11-kW-Wallbox wenige Prozent, an der Schuko-Dose schnell über ein Fünftel. **Aufschlüsselung nach Leistungsband** macht sichtbar, welche Ladeart wirklich teuer ist, plus Gesamtbilanz mit den verlorenen kWh.

  Zwei Quellen, bewusst getrennt ausgewiesen statt vermischt: **geeicht** über den MID-Zähler der angebundenen Wallbox (exakt, via Monta) und **geschätzt** aus Fahrzeugdaten (`charger_power` ist die Netzseite, `charge_energy_added` der Akku-Zähler) — letzteres funktioniert ohne jede Zusatzhardware für alle Nutzer.

  Gerechnet wird **intervallweise**, nicht Session-Summe gegen Session-Summe: Der erste Messpunkt fällt erst auf den Poll nach dem Ladestart, der letzte auf den davor. Über die Session summiert fehlte die Netz-Energie der unbedeckten Ränder, während der Akku-Zähler die volle Ladung enthält — das Ergebnis läge systematisch über 100 %. Je Intervall gerechnet tragen unbedeckte Ränder zu keiner der beiden Summen bei.

  Ladungen ohne belastbare Datenlage bleiben **bewusst unbewertet** statt geschätzt: zu wenige Messpunkte (kurze Schnellladungen), unter 3 kWh erfasste Energie, Messlücken über 70 Minuten oder ein unplausibles Ergebnis (über 100 % oder unter 60 %). Backend `services/chargingEfficiency.js` + `GET /api/charging/efficiency`, ein Query für alle Messpunkte (kein N+1). i18n ×7. 41 Assertions.


## [v3.47.1] - 2026-07-19

### Behoben

- **Schlaf-Monitor blieb dauerhaft leer.** Die Seite „Schlaf-Monitor" zeigte seit jeher keine Daten — es wurde nie ein einziger Schlaf-Event geschrieben. Zwei Ursachen: (1) Der Online-Status wurde aus `vehicle_state.state` gelesen, dieses Feld gibt es in der Tesla-Antwort nicht (der Status steht top-level in `state`), sodass die Erkennung immer `unknown` sah. (2) Grundsätzlicher: Ein **schlafendes Fahrzeug beantwortet `vehicle_data` gar nicht** (HTTP 408) — der Übergang „wach → schlafend" ist über diesen Endpunkt prinzipiell nicht beobachtbar. Der Schlafstatus kommt jetzt aus dem **Fahrzeug-LIST-Endpunkt** (`GET /api/1/vehicles` → `state`), der das Auto nicht weckt und auch dann läuft, wenn ein Fahrzeug wegen aktiver Fleet-Telemetry im normalen Poll-Loop übersprungen wird. Eigener Takt (Standard 15 min, `TESLA_SLEEP_POLL_MINUTES`), ein Listen-Call pro Mandant — **ohne Anrechnung auf `TESLA_DAILY_CAP`/`TESLA_MONTHLY_CAP`**, die nur `vehicle_data`-Calls zählen.
- **Schlaf-Erkennung übersteht jetzt Container-Neustarts.** Der Zustand („galt zuletzt als schlafend") hing an einer Prozess-Map und war nach jedem Restart weg — bei 90-Minuten-Idle-Intervall gingen so ganze Schlafphasen verloren. Anker ist jetzt der offene Event in der DB (`wake_at IS NULL`).
- **Standby-Verlust (%/h) wird korrekt gemessen.** Beim Aufwachen liefert der Listen-Endpunkt keinen Ladestand. Der Wert wird deshalb aus dem ersten `battery_snapshot` nach dem Aufwachen nachgetragen — zeitlich korrekt verankert, auch wenn der Nachtrag erst Stunden später läuft. Ohne passenden Snapshot bleibt der Drain leer, statt den Verbrauch einer zwischenzeitlichen Fahrt als Standby-Verlust auszuweisen.
- **Ø-Verlust ist gegen Ausreißer geschützt.** Ein Auto, das im Tunnel oder in der Tiefgarage kurz die Verbindung verliert, erzeugt Mini-Schlafphasen — auf %/h hochgerechnet ergäben 2 % in 5 Minuten sonst 24 %/h. In die Kennzahl gehen jetzt nur Phasen ab 60 Minuten ein; Phasen mit negativem Verlust (es wurde geladen) bleiben ebenfalls draußen. In der Ereignisliste sind alle Phasen weiterhin sichtbar.


## [v3.47.0] - 2026-07-18

### Neu

- **Manipulationssicheres Fahrtenbuch (GoBD, S09).** Jede Änderung an einer Fahrt (Klassifizierung, Geschäftspartner, Fahrer, Ort, Anlegen, Zusammenführen/Teilen, Löschen) schreibt jetzt einen **append-only, HMAC-signierten Eintrag in eine verkettete Hash-Chain** (`trip_ledger`). Jeder Eintrag verkettet über `prev_hash` auf den HMAC des Vorgängers und ist mit einem serverseitigen Schlüssel (`data/.ledger-key`, 0600) signiert — dadurch kann auch der Betreiber die Änderungshistorie nicht unbemerkt neu schreiben. Neue Endpunkte `GET /api/trips/ledger/verify` (rechnet HMAC + Verkettung nach, meldet die erste Bruchstelle) und `GET /api/trips/:id/ledger` (Änderungshistorie je Fahrt). Das Fahrtenbuch zeigt einen **Integritäts-Status** (grün „verifiziert" / rot „Bruch bei Eintrag X"); das Finanzamt-PDF trägt die Manipulationssicherheits-Aussage. Bestandsfahrten erhalten einmalig einen Genesis-Eintrag (idempotente Migration). Backend: `services/tripLedger.js`, zentral über `logChanges` eingehängt. Verifiziert: Snapshot-Änderung → `content_hash`-Bruch, gelöschter Eintrag → `prev_hash`-Bruch.


## [v3.46.0] - 2026-07-18

### Neu

- **Batterie-Gesundheitszertifikat (SoH-PDF, S09).** Die Batterie-Ansicht („Prognose") erzeugt jetzt ein **SoH-Zertifikat als PDF** — für Leasingrückgabe, Wiederverkauf oder Garantie. Enthält Fahrzeugdaten (FIN, Kennzeichen, Kilometerstand), die aktuelle Reichweite bei 100 % Ladung, die Degradationsrate (%/Jahr), die Datengüte (R²), die Datenbasis und die Prognose (Reichweite in 3 Jahren, Zeit bis 80 %). Optional lässt sich die WLTP-Neu-Reichweite eingeben, dann wird die Batteriegesundheit als **SoH in %** ausgewiesen. Rein statistische Schätzung (lineare Regression aus den `battery_snapshots` über das bestehende `/api/battery/forecast`), clientseitig via jsPDF, mit klarem Gewährleistungs-Ausschluss. i18n ×7.


## [v3.45.0] - 2026-07-18

### Neu

- **Dienstwagen-Versteuerungs-Assistent (S09).** Neue Ansicht (`/dienstwagen-steuer`, Navigation unter „Auswertungen", nur Dienstwagen) stellt die **1-%-Regel der Fahrtenbuchmethode** gegenüber und rechnet den monatlichen/jährlichen geldwerten Vorteil. Der maßgebliche Satz bei E-Fahrzeugen (0,25 % Viertelung / 0,5 % Halbierung / 1 %) ist **datumsabhängig** — die Ansicht fragt das Anschaffungs-/Überlassungsdatum ab und wendet die zum Datum geltende Bruttolistenpreis-Grenze an (BEV ≤ 60.000 € bis 2023, ≤ 70.000 € ab 2024, ≤ 100.000 € ab 01.07.2025; Sonderregelung bis Ende 2030). Für Plug-in-Hybride greift 0,5 % nur bei ≤ 50 g/km CO₂ oder E-Mindestreichweite (≥ 40/60/80 km je nach Jahr). Die Reduktion wirkt auch auf den 0,03-%-Pendlerzuschlag und (Fahrtenbuch) auf die Abschreibung. Kosten/Privatanteil kommen aus TCO-Cockpit + Fahrten-Klassifizierung. Reine clientseitige Orientierungsrechnung (keine Steuerberatung), deutschsprachig. Rechenlogik in `frontend/src/lib/companyCarTax.js` (unit-getestet).


## [v3.44.0] - 2026-07-18

### Neu

- **PV-Überschussladen über Home Assistant (S08).** Neue Ansicht (`/pv-solar`, Navigation unter „Planung") lädt nur mit Solarüberschuss: TeslaView liest den aktuellen Überschuss aus einem Home-Assistant-Sensor (lokale REST-API, Long-Lived Token) und leitet die empfohlene Ladestromstärke ab (`Überschuss ÷ (Spannung × Phasen)`, gedeckelt auf den max. Ladestrom; unter 5 A gilt „nicht ladbar"). „Jetzt anwenden" setzt den Ladestrom und startet/stoppt das Laden am Fahrzeug (Fleet-API + Virtual Key). Admin-Konfiguration (HA-URL/Token/Entity, Mindest-Überschuss, Phasen, Spannung, Max-Strom) in `tenant_settings`, Token in GET-Antworten redacted. Backend: `homeAssistantService.js` + `GET/PUT /api/pv/config`, `GET /api/pv/status`, `POST /api/pv/:vehicleId/apply`. Rein lokal, kein Cloud-Zwang. i18n ×7, Handbuch 6 Sprachen.


## [v3.43.0] - 2026-07-17

### Neu

- **Dienstlich/Privat-Kostensplit für die Heimladen-Erstattung (S08).** Die Kostenabrechnung (Dienstwagen) hat eine neue Sektion „Dienstlich / Privat — Erstattung" mit zwei Methoden: **Pauschale** (steuerfreier Auslagenersatz nach § 3 Nr. 50 EStG — 30 € mit Lademöglichkeit beim Arbeitgeber, 70 € ohne, × Anzahl abgerechneter Monate) und **Fahranteil** (dienstlicher km-Anteil aus `trip_type` [business + commute] ÷ gesamt × tatsächliche Heimladekosten des Zeitraums). Jede Methode erzeugt ein unterschriftsreifes **Erstattungs-PDF** (clientseitig via jsPDF). Backend: neuer `GET /api/billing/:vehicleId/reimbursement` (Heimladekosten + km nach trip_type je Jahr/Monat). Nur für Dienstwagen (`category=company`); deutschsprachig (deutsches Steuerthema, wie die übrige Abrechnung).


## [v3.42.0] - 2026-07-17

### Neu

- **Ladeplaner — günstigste Ladeslots bis zur Abfahrt (S08).** Neue Ansicht (`/ladeplan`, Navigation unter „Planung") berechnet aus dem dynamischen Stromtarif (aWattar/Tibber), in welchen Stunden bis zur Abfahrt am günstigsten geladen wird. Eingaben: aktueller/Ziel-Ladestand, Akkukapazität, Ladeleistung und Abfahrtszeit (lokal im Browser gemerkt). Der Planer wählt die **günstigsten — auch nicht zusammenhängenden — Stunden** (Greedy) statt nur das nächste zusammenhängende Fenster und zeigt vier Kennzahlen: nachzuladende Energie (inkl. erreichtem Ladestand), reine Ladedauer, optimale Kosten und die Ersparnis gegenüber sofortigem Durchladen (€ und %). Darunter ein Balkendiagramm des Planungsfensters mit grün markierten Ladestunden. Reicht die Zeit bis zur Abfahrt nicht für den Ziel-Ladestand, wird der maximal erreichbare Ladestand genannt. Ladeverluste (AC ~10 %) sind in Energie und Kosten eingerechnet. Backend: `planCharge()` in `tariffService.js` + `GET /api/tariff/charge-plan` — reine Auswertung der Preiskurve, **kein Tesla-/Fleet-Call**. i18n ×7, Handbuch DE/EN/ES/FR/TR/EL.


## [v3.41.5] - 2026-07-13

### Geändert

- **Dependabot-PRs bleiben nicht mehr hinter `main` hängen (Auto-Rebase).** Bei jedem Push auf `main` zieht der Auto-Merge-Workflow jetzt alle offenen Dependabot-PRs per `update-branch` nach. Vorher blieben Bot-PRs mit aktiviertem Auto-Merge dauerhaft „behind" liegen, sobald sich `main` bewegte, und mussten manuell aktualisiert werden.
- **Neuer Workflow `security-autofix.yml` (CVE-Selbstheilung).** Täglicher Lauf: (1) `npm audit fix` (nur semver-kompatible Fixes, ohne `--force`) über backend + frontend — Änderungen landen idempotent in einem PR auf `chore/security-autofix`; (2) trivy-Filesystem-Scan (HIGH/CRITICAL, nur fixbare) pflegt ein einzelnes Sammel-Issue, das bei 0 Findings automatisch geschlossen wird. Muster aus den Schwester-Repos (Skillmatrix, indasys-fleet) übernommen; kein Approve-Schritt — der Merge bleibt hinter den Required-Checks.

---

## [v3.41.4] - 2026-07-11

### Behoben

- **Karten-Zoom-Drossel, Teil 2: Host-nginx.** Der Fix aus v3.41.3 griff nur auf App-Ebene — auf Setups nach `deploy/nginx-host.conf.template` drosselte zusätzlich der Host-nginx alle `/api`-Pfade (inkl. Kacheln) auf 120 Anfragen/Minute mit Burst 20 pro IP, mit demselben Effekt (nach einem Karten-Zoom `429` auf alles bis zum Reload). Das Template hat jetzt eine eigene nginx-Zone für `/api/tiles/` (1200/Minute, Burst 300). **Bestehende Installationen:** Template neu anwenden (`setup.sh` bzw. `sed`-Zeile im Template-Kopf) und nginx neu laden — das Update des Containers allein ändert die Host-nginx-Konfiguration nicht.

---

## [v3.41.3] - 2026-07-11

### Behoben

- **Karten-Zoom legte die App lahm (bis zum Seiten-Reload).** Die Kachel-Anfragen des OSM-Tile-Proxys (`/api/tiles`) zählten gegen das allgemeine API-Rate-Limit (120 Anfragen/Minute pro IP). Ein einziger Zoom über mehrere Stufen lädt 50–150 Kacheln — danach bekam dieselbe IP für den Rest der Minute nur noch `429` auf **alle** API-Aufrufe: Menüpunkte schienen nicht mehr zu reagieren, Seiten blieben leer, erst ein Neuladen „half" (weil bis zum App-Start das Minutenfenster ablief). Kacheln haben jetzt ein eigenes, großzügiges Limit (1200/Minute pro IP) und sind vom allgemeinen API-Limit ausgenommen.

---

## [v3.41.2] - 2026-07-10

### Behoben

- **Zu niedrige Geschwindigkeiten in alten Telemetrie-Fahrten korrigiert.** Telemetrie-Punkte, die vor dem mph→km/h-Fix (v3.35.3, 03.07.) erfasst wurden, speicherten die Geschwindigkeit unkonvertiert in mph — alte Fahrten zeigten dadurch ~38 % zu niedrige Werte in Fahrtwerten, Charts und Zonen-Analyse. Eine einmalige Migration (Marker in `tenant_settings`, keine Doppel-Konvertierung möglich) rechnet die betroffenen Punkte beim ersten Start nach dem Update um; der Demo-Mandant ist nicht betroffen.

---

## [v3.41.1] - 2026-07-09

### Geändert

- **Navigation thematisch statt alphabetisch geordnet.** Die alphabetische Reihenfolge aus v3.40.0 ist ersetzt: Innerhalb der Gruppen steht Zusammengehöriges jetzt beieinander — Fahrzeug (Dashboard → Technik → Steuerung → Batterie), Auswertungen (Fahren → Laden/Energie → Kosten → Pflege/Daten), Planung (Route → Ladeinfrastruktur → Tracking/Automation → Grok/App-Hub). Eine individuell angepasste Reihenfolge wird dabei erneut einmalig zurückgesetzt (Ausgeblendetes bleibt); danach greift wieder die eigene Anpassung im Profil.

---

## [v3.41.0] - 2026-07-09

### Neu

- **Heatmap: Ebenen-Farben anpassbar.** Der Farbpunkt neben jeder Anzeigeoption (Fahrten/Ladevorgänge/Ladeorte/Fahrwege) ist jetzt ein Farbwähler — die gewählten Farben gelten für Karte und Checkboxen und werden im Browser gespeichert; „↺ Standardfarben" setzt zurück.

### Behoben

- **Karte beim Zoomen weiterhin teils leer — zweite Runde.** Drei zusätzliche Maßnahmen: (1) Der Tile-Cache liegt jetzt standardmäßig im persistenten `data/`-Verzeichnis (`data/tiles`) statt im flüchtigen `/tmp` — nach Container-Updates startete der Cache sonst leer und jeder Zoom lief in frische OSM-Abrufe. (2) Der Proxy versucht fehlgeschlagene Kacheln einmal erneut über eine andere OSM-Mirror-Subdomain (300 ms Backoff). (3) Das Frontend lädt fehlgeschlagene Kacheln bis zu 2× mit Backoff nach (neuer gemeinsamer `osmTileLayer`-Helper, genutzt von allen 5 Karten) — bisher blieb ein Loch bis zum nächsten Zoom bestehen.
- **NavBar-Menüs lagen hinter der Karte.** Leaflet-Panes haben z-Indizes bis 700 und überdeckten geöffnete NavBar-Auswahlen. Alle Karten-Container sind jetzt mit `isolation: isolate` gekapselt (Heatmap, Fahrtenbuch-Karte, Live-Karte, Routenplaner — Fahrtdetail hatte es bereits).

---

## [v3.40.0] - 2026-07-09

### Neu

- **Heatmap: Fahrwege-Layer.** Vierte Anzeigeoption „Fahrwege" blendet die GPS-Routen der Fahrten als Linien ein (violett, halbtransparent, unter den Dichte-Punkten). Neuer Endpoint `GET /api/trips/route-lines`: pro Fahrt eine downsampled Polyline (max. 60 Stützpunkte, 5 Nachkommastellen), gedeckelt auf die 300 jüngsten Fahrten im Zeitraum; Punktquelle je nach Fahrt-Typ (`telemetry_points`/`trip_points`). Lazy geladen — erst beim Aktivieren des Layers.
- **App-Hub: eigene Apps verwalten.** Der Admin kann unter *App-Hub verwalten* jetzt eigene Web-Apps anlegen, ändern und löschen (Emoji, Name, URL, Notiz; nur http/https, Zwei-Klick-Löschbestätigung). Eigene Apps erscheinen für alle Nutzer im App-Hub unter der Kategorie „Eigene"; Speicherung pro Mandant (`launcher_custom_apps`), Audit-Log-Einträge für Anlegen/Ändern/Löschen.

### Geändert

- **Fahrtwerte: „Alle" als Umfang wählbar.** Die Tabelle war bisher auf maximal 500 Fahrten begrenzt; die neue Option „Alle" lädt sämtliche Fahrten (`limit=0` → unbegrenzt).
- **Navigation alphabetisch sortiert.** Die Einträge innerhalb der bestehenden Gruppen (Fahrzeug/Auswertungen/Planung/Admin) sind jetzt alphabetisch geordnet, Dashboard bleibt vorn. Eine individuell angepasste Reihenfolge wird dabei **einmalig zurückgesetzt** (ausgeblendete Einträge bleiben erhalten); danach greift wieder die eigene Anpassung im Profil.

### Behoben

- **Karte beim Zoomen leer (Tile-Proxy).** Beim Zoomen fordert die Karte dutzende Kacheln gleichzeitig an; der Proxy reichte alle parallel an OpenStreetMap durch und lief in die Drosselung — die Karte blieb leer. Jetzt: parallele Anfragen derselben Kachel werden zusammengefasst, Upstream-Fetches auf 8 gleichzeitige begrenzt (Warteschlange), und bei Upstream-Fehlern wird eine abgelaufene Cache-Kachel statt eines Lochs ausgeliefert. Zusätzlich ist das Cache-Verzeichnis per `TILE_CACHE_DIR` auf ein persistentes Volume legbar (Standard `/tmp/tc-tiles` ist im Container flüchtig).

---

## [v3.39.0] - 2026-07-08

### Neu

- **Zonen-Analyse im Fahrtdetail.** Neue Karte „Zonen-Analyse" unter dem GPS-Track mit drei Modi, jeweils tabellarisch und mit Hervorhebung auf der Karte:
  - **Tempo-Zonen:** Geschwindigkeits-Bereiche (0–30/30–50/50–100/100–130/>130 km/h, einheiten-bewusst) mit Strecke, Zeit, Ø-Leistung und Netto-Energie je Bereich; Häkchen färbt die zugehörigen Streckenabschnitte auf der Karte, Abgewähltes wird ausgegraut; Summenzeile über die Auswahl.
  - **Meine Zonen:** welche definierten Geofences und Ladeorte die Fahrt berührt — Ein-/Ausfahrtszeit, Aufenthaltsdauer und Strecke in der Zone; Zonen-Kreise (echter Radius) auf der Karte einblendbar.
  - **Abschnitt:** frei wählbarer Bereich per Von/Bis-Regler mit Strecke, Zeit, Ø/Max-Geschwindigkeit, Ø/Max-Leistung, stärkster Rekuperation, Energie und SoC-Verlauf.
- **Karten-Hinweise im Fahrtdetail:** Checkbox „📍 Hinweise" markiert Vmax, höchste Leistung, stärkste Rekuperation und Stopps (≥ 1 min) als Marker mit Popup auf dem GPS-Track.
- Berechnung vollständig clientseitig aus den vorhandenen Trip-Punkten (Zeitlücken > 120 s werden gedeckelt, Energie netto inkl. Rekuperation). i18n ×7, Handbuch DE/EN.

---

## [v3.38.4] - 2026-07-08

### Behoben

- **Fahrtwerte-Tabelle war für Telemetrie-Fahrten leer.** Die Punkt-Kennzahlen (min/max/Ø Geschwindigkeit und Leistung) in `/fahrtwerte` aggregierten nur `trip_points` — die schreiben aber nur Poller- und OwnTracks-Fahrten. Fleet-Telemetrie-Fahrten speichern ihre Zeitreihe in `telemetry_points`, daher zeigten alle Telemetrie-Fahrten dort „—". Die Aggregation läuft jetzt über beide Punkt-Tabellen (`UNION ALL`).
- **Telemetrie-Fahrten zeigten Koordinaten statt Adressen.** Beim Fahrt-Ende über Fleet-Telemetrie wurde nie Reverse-Geocoding angestoßen (anders als bei OwnTracks-Fahrten) — Start-/Zieladresse blieben bis zum nächtlichen Backfill (max. 60/Nacht) leer, die UI zeigte nur Koordinaten. Jetzt werden Adressen direkt bei Fahrt-Start und -Ende aufgelöst (Nominatim, gedrosselt + gecacht).
- **Telemetrie-Fahrten ohne Start-/Ziel-Koordinaten repariert.** Das Gear-Datum bei Fahrt-Start/-Ende kommt bei sparser Telemetrie oft ohne GPS-Position — `start_lat`/`end_lat` blieben dann dauerhaft NULL: kein Heatmap-Punkt, keine Adresse. Beim Fahrt-Ende werden Start/Ziel jetzt aus den Trackpunkten nachgezogen; eine idempotente Migration repariert Bestandsfahrten beim ersten Start nach dem Update.

---

## [v3.38.3] - 2026-07-08

### Behoben

- **Heatmap-Layer waren auf der Karte praktisch unsichtbar.** Die Dichte-Punkte der Geo-Heatmap (`/heatmap`: Fahrten/Ladevorgänge, sowie die Fahrtenbuch-Karte) wurden als `L.circle` mit **Meter-Radius** (60–140 m) gezeichnet. Bei der automatisch rausgezoomten Übersichtskarte (Zoom ≤ 11) entspricht das weniger als einem Pixel — die aktivierten Anzeigeoptionen zeigten daher scheinbar nichts an, obwohl die Punktzähler stimmten. Jetzt rendern beide Karten `L.circleMarker` mit **zoomunabhängigem Pixel-Radius** (5–14 px, gewichtsabhängige Größe und Deckkraft): die Layer sind auf jeder Zoomstufe sichtbar. (`HeatmapMap.vue`, `LocationHeatmap.vue`)

---

## [v3.38.2] - 2026-07-06

### Geändert / Sicherheit

- **Webfonts selbst gehostet statt von Google — Datenschutz.** Bricolage Grotesque, Manrope und JetBrains Mono (Design „editorial") wurden bisher live von `fonts.googleapis.com`/`fonts.gstatic.com` geladen, was die IP jedes Besuchers an Google übermittelt hätte. Die Fonts liegen jetzt als variable `woff2` (SIL OFL 1.1, inkl. Subsets latin/-ext, cyrillic/-ext, greek/-ext für alle 7 UI-Sprachen) unter `frontend/public/fonts/` und werden same-origin ausgeliefert (`/fonts/fonts.css`). Der Google-`<link>` inkl. `preconnect` ist aus `index.html` entfernt — **die App fragt Google gar nicht mehr an**. In der Folge ist die **CSP wieder strikt** (`style-src 'self' 'unsafe-inline'`, `font-src 'self'`) — die in v3.36.7 nötige Font-Öffnung ist zurückgenommen. Lizenztext + Attribution: `frontend/public/fonts/LICENSE.md`.

---

## [v3.38.1] - 2026-07-06

### Dokumentation

- **Doku-Sync für Fahrtwerte (v3.37.0) & Heatmap (v3.38.0)** über alle Sprachen nachgezogen: neue Handbuch-Sektion „Fahrtwerte & Heatmap" ({#fahrtwerte-heatmap}) in allen **6** In-App-Handbüchern (de/en/es/fr/tr/el) und die zwei Feature-Zeilen in den READMEs **es/fr/tr/el/uk** (de/en waren bereits mit den Features gepflegt). Keine Code-Änderung.

---

## [v3.38.0] - 2026-07-05

### Neu

- **Geografische Heatmap.** Neue Ansicht (`/heatmap`, Navigation unter „Auswertungen") mit einer Karte, die die räumliche Dichte deiner Daten in drei einzeln ein-/ausblendbaren Layern zeigt: **Fahrten** (Start-/Zielpunkte, rot), **Ladevorgänge** (grün) und deine definierten **Ladeorte** (blaue Marker mit Namen). Zeitraum wählbar (30/90/365 Tage/alles), Karte zoomt automatisch auf die sichtbaren Punkte. Rendering ohne externes Karten-Plugin — gewichtete Circles je Rasterpunkt (dieselbe Technik wie die bestehende `LocationHeatmap`, MIT keiner zusätzlichen Abhängigkeit). Backend: neuer `GET /api/charging/location-heatmap` (aggregiert `charging_sessions` auf ~100-m-Raster) neben dem vorhandenen `GET /api/trips/location-heatmap`; Ladeorte aus `GET /api/charging-locations`. Alle Endpoints auf eigene Fahrzeuge beschränkt. Voll i18n (7 Sprachen).

---

## [v3.37.0] - 2026-07-05

### Neu

- **Fahrtwerte — tabellarische Fahrt-Analyse.** Neue Ansicht (`/fahrtwerte`, Navigation unter „Auswertungen" + Button in der Fahrten-Liste) mit einer sortierbaren Tabelle über alle aufgezeichneten Fahrten: Datum, Strecke (Start→Ziel), Dauer, Verbrauch (kWh/100 km), Geschwindigkeit als **Ø/Max/Min** und Antriebsleistung als **Ø/Max/Min** (Min-Leistung negativ = Rekuperation) sowie SoC Start→Ziel. Dazu Summen-Kacheln (Fahrten, Gesamtstrecke, Gesamtenergie, Gesamtfahrzeit) und **CSV-Export** (Semikolon + BOM, Excel-freundlich). Alle Werte respektieren die gewählten Einheiten (km/mi, km/h/mph, kWh/100 km · Wh/km · mi/kWh). Backend: `GET /api/trips/metrics` aggregiert die `trip_points`-Zeitreihe je Fahrt in **einem** SQL-Query (kein N+1), zugriffsbeschränkt auf eigene Fahrzeuge. Voll i18n (7 Sprachen).

---

## [v3.36.9] - 2026-07-05

### Behoben

- **`null.toFixed`-Render-Crash abgefangen.** An mehreren Stellen wurde `.toFixed()` direkt auf potenziell leeren Feldern aufgerufen (Vorkonditionierungs-Vorschlag ohne Temperatur in `Battery.vue`, Hover-/Summen-km in `TripsHeatmap.vue`, Ø/Peak-kW-Tooltip in `ChargingHeatmap.vue`). Fehlte der Wert, warf der Render `Cannot read properties of null (reading 'toFixed')`. Alle betroffenen Aufrufe sind jetzt mit `?? 0` abgesichert.

---

## [v3.36.8] - 2026-07-05

### Behoben

- **Logout bei jedem Reload — die tatsächliche Ursache: Router-Guard-vs-Session-Restore-Race (#14).** Serverseitig war alles korrekt (`/auth/refresh` **und** `/auth/me` lieferten beim Reload nachweislich `200`, die Cookies passten) — trotzdem landete man auf der Anmeldeseite. Grund: Die Initial-Navigation des Routers lief **parallel** zur Session-Wiederherstellung. Der `beforeEach`-Guard prüfte `isAuthenticated` in dem Moment, in dem `refresh` schon lief, aber `this.user` noch nicht gesetzt war → `false` → Umleitung auf `/login`. Wenn `refresh`+`me` kurz danach mit `200` zurückkamen, stand die App längst auf `/login` und navigierte nicht zurück. Fix: neue geteilte Promise `ensureSessionRestored()` in `store/auth.js` — Boot (`main.js`) **und** Router-Guard warten auf **dieselbe** einmalige Wiederherstellung, bevor `isAuthenticated` gelesen wird. Es fliegt genau **ein** `/auth/refresh` (kein Refresh-Token-Rotations-Race). Damit sind die vorherigen Anläufe (v3.36.4 `no-store`, v3.36.6 Service-Worker) als Fehldiagnosen bestätigt — beide bleiben als sinnvolle Härtung erhalten.

---

## [v3.36.7] - 2026-07-05

### Behoben

- **CSP für Google Fonts an der richtigen Stelle korrigiert.** Der ausgelieferte `Content-Security-Policy`-Header stammt vom **Host-Edge-nginx** (`deploy/nginx-host.conf.template`), nicht von helmet — der helmet-Fix aus v3.36.6 blieb daher wirkungslos für den echten Header. Jetzt erlaubt das nginx-Template `https://fonts.googleapis.com` (`style-src`) und `https://fonts.gstatic.com` (`font-src`). **Hinweis:** Dieses Host-Template wird nur über `setup.sh` angewendet, nicht vom Deploy — auf dem Live-Host muss `/etc/nginx/sites-available/tesla-carview` einmalig nachgezogen + nginx neu geladen werden.

---

## [v3.36.6] - 2026-07-05

### Behoben

- **Logout bei jedem Reload — die echte Ursache lag im Service-Worker, nicht am Server.** Der `no-store`-Fix aus v3.36.4 hat es nicht gelöst, weil das Problem clientseitig war: Der SW-`fetch`-Handler versuchte auch fremde Requests (z. B. `chrome-extension://` von Browser-Erweiterungen) zu cachen — `cache.put` wirft dann „unsupported scheme". Zusätzlich konnte der Navigations-Fallback `undefined` zurückgeben („Failed to convert value to 'Response'"). Beides ließ die HTML-Navigation beim Reload scheitern → die App bootete nie → die Session wurde nie wiederhergestellt → Anmeldeseite. Fix in `sw.js`: es werden nur noch eigene Same-Origin-GETs behandelt, jedes `cache.put` ist gegen Fehler abgesichert, und der Navigations-Fallback liefert **immer** eine gültige Response. Cache-Version `tcv-v4` → `tcv-v5`.
- **Temporäres Auth-Diagnose-Log/-Endpoint (`GET /api/auth/_diag`) endgültig entfernt.** War in v3.36.5 secret-gated nochmal aktiv, um #14 einzugrenzen; Ursache jetzt bestätigt (SW-seitig), Security-Finding erledigt.

### Geändert

- **CSP erlaubt Google Fonts** (`styleSrc`: `fonts.googleapis.com`, `fontSrc`: `fonts.gstatic.com`) — die Konsolen-CSP-Blocker beim Laden der App-Schrift sind weg.

---

## [v3.36.4] - 2026-07-04

### Behoben

- **Logout bei jedem Reload in Safari.** API-Antworten trugen kein `Cache-Control`, aber ein `ETag` — Safari cacht GETs dann aggressiv und lieferte `GET /api/auth/me` beim Reload aus dem Cache (alte/Fehlantwort), während der Refresh serverseitig erfolgreich war. Session-Restore scheiterte → Rausflug (Chrome betroffen: nein). Fix: alle `/api`-Antworten senden jetzt `Cache-Control: no-store` (Kartenkacheln `/api/tiles` bleiben cachebar). Zugleich gute Härtung — sensible API-Antworten werden nicht mehr zwischengespeichert.
- **Temporäres Auth-Diagnose-Log/-Endpoint entfernt** (`GET /api/auth/_diag` inkl. Ringpuffer). War nur zur Eingrenzung von #14 gedacht; behebt zugleich das Observability-Security-Finding.

---

## [v3.36.0] - 2026-07-03

### Hinzugefügt

- **Geschwindigkeit in mph oder km/h wählbar.** Die Geschwindigkeitsanzeige folgt jetzt der bestehenden Einheiten-Einstellung (**Einstellungen → Assistent → Einheiten → Strecke: km / Meilen**): bei „Meilen" werden Geschwindigkeiten in **mph** angezeigt, sonst in **km/h**. Neuer Helfer `fmtSpeed` (in `useUnits`) rechnet konsistent um; angewandt im Fahrt-Detail (Ø-Geschwindigkeit, Schieber-Wert, Verlaufskurve inkl. Achsenbeschriftung) und in der Live-Telemetrie. Basiseinheit intern bleibt km/h. (Wind-/Tempolimit-Anzeigen aus externen Quellen bleiben vorerst in km/h.)

---

## [v3.35.3] - 2026-07-03

### Behoben

- **Telemetrie-Geschwindigkeit war in mph statt km/h.** Tesla streamt `VehicleSpeed` in **mph**; der Decoder speicherte den Wert aber ungerechnet in der `speed_kmh`-Spalte — im Fahrt-Detail-Schieber standen also mph unter dem Label „km/h" (Werte ~1,6× zu niedrig). Jetzt wird `VehicleSpeed` mit `× 1,60934` auf km/h umgerechnet, konsistent mit Odometer, Live-Endpoint und `dataSync`. Gilt für neue Fahrten; bereits gespeicherte Telemetrie-Punkte behalten ihren alten (mph-)Wert.
- **Diagnose-Log entfernt.** Das temporäre `[FleetTelemetry][diag]`-Log aus v3.35.2 ist raus — der Value-Typ-Fix ist bestätigt (SoC & Leistung werden wieder erfasst: 742 SoC-/213 Leistungs-Punkte in 3 h, vorher 0).

---

## [v3.35.2] - 2026-07-02

### Behoben

- **Batterie & Leistung in Fahrten/Telemetrie waren immer leer.** Über die gesamte Historie hatten 0 von >15.000 Telemetrie-Punkten einen SoC- oder Leistungswert. Ursache: Tesla sendet `Soc`/`PackVoltage`/`PackCurrent` nicht als `float`, sondern oft als `int`/`string` (z. B. SoC als `"82.3"`) — der Decoder las aber nur `float_value`/`double_value` und verwarf den Rest. Neue Hilfsfunktion `numVal` liest alle Zahlen-Value-Typen (double/float/int/string) robust; damit werden SoC, Spannung und Strom (→ berechnete Leistung) wieder gespeichert und erscheinen in Fahrt-Detail, Live-Ladekurve etc. (Enthält vorübergehend ein selbst-begrenztes Diagnose-Log, um den Value-Typ final zu bestätigen.)

---

## [v3.35.1] - 2026-07-02

### Behoben

- **Fahrt-Detail: GPS-Strecke unsichtbar & unsinnige Slider-Werte bei Telemetrie-Fahrten.** Fleet Telemetry streamt jedes Feld in eigenem Takt, daher trägt jede `telemetry_points`-Zeile nur einen Teil der Werte — viele Punkte ohne lat/lon. Die Fahrt-Detailansicht behandelte aber jeden Punkt als vollständigen GPS-Trackpunkt: die Route-Polylinie riss an `null`-Koordinaten (Strecke unsichtbar) und der Schieberegler landete auf Feld-nur-Zeilen (fehlende/„null"-Werte). `GET /api/trips/:id` liefert jetzt **kohärente Trackpunkte**: Geschwindigkeit/Leistung/SoC werden fortgeschrieben (LOCF) und nur Punkte **mit** Position zurückgegeben; Leistung/Geschwindigkeit werden gerundet (keine langen Dezimalen mehr). Frontend zeigt fehlende Leistung als „–" statt „null". OwnTracks-Fahrten (immer mit Position) sind unverändert.

---

## [v3.35.0] - 2026-07-02

### Hinzugefügt

- **Live-Ladekurve (S07)** ([#174](https://github.com/KnevS/Tesla-Carview/issues/174)): Neue Karte **„Live-Ladevorgang"** in der Laden-Ansicht zeigt die aktuell laufende Ladesession in Echtzeit — Leistung (kW) und Ladestand (%) über die Zeit, dazu Live-Eckdaten (aktuelle Leistung, SoC, geladene kWh, Dauer) und eine **Erwartungskurve** aus einer vergleichbaren, abgeschlossenen Session (soc→kW). So wird eine Drosselung (Tapering/Temperatur) sofort gegen den Normalverlauf sichtbar. Neuer Endpoint `GET /api/charging/current`; nutzt die vom Poller ohnehin geschriebenen `charging_points` — **kein zusätzlicher Tesla-API-Call**. 30-Sekunden-Poll, blendet sich automatisch aus, wenn keine Session läuft.

---

## [v3.34.0] - 2026-07-02

### Hinzugefügt

- **Fahrstil- & Effizienz-Score (S07)** ([#175](https://github.com/KnevS/Tesla-Carview/issues/175)): Neue Dashboard-Karte „Fahrstil-Score" bewertet die Fahrweise der letzten 30 Tage als **relativen Effizienz-Index gegen den eigenen Langzeit-Schnitt** (0–100 mit Ampel-Band) — bewertet also an der eigenen Historie, nicht an einem absoluten Ideal. Dazu bis zu drei **datenbelegte Tipps**: Kälte-Erklärung, erhöhte Durchschnittsgeschwindigkeit, hoher Kurzstrecken-Anteil oder Lob bei Verbesserung. Median-basiert (robust gegen Ausreißer), erscheint erst ab genügend Fahrten (≥ 8 aktuell, ≥ 20 Basis). Neuer Service `buildEcoScore` + Endpoint `GET /api/insights/eco-score`. Reine Statistik, lokal, keine KI.

---

## [v3.33.0] - 2026-07-02

### Hinzugefügt

- **Reifendruck-Trend & Slow-Leak-Warnung (S07)** ([#176](https://github.com/KnevS/Tesla-Carview/issues/176)): TeslaView zeichnet den Reifendruck je Reifen als Zeitreihe auf (neue Tabelle `tire_pressure_snapshots`, alle 15 Min im Poller) und erkennt im 6-stündigen Companion-Lauf einen **langsamen Druckverlust**. Die Werte werden **temperaturbereinigt** (ideales Gasgesetz, normiert auf 20 °C), damit Kältetage keine Fehlalarme auslösen. Bei stetigem Abfall (Trend ≤ −0,03 bar/Tag und ≥ 0,2 bar Gesamtverlust über mehrere Tage) gibt es **höchstens einmal pro Reifen und Woche** eine Warnung über die bestehenden Kanäle (Web-Push, Telegram, E-Mail). Die Reifenkarte (`TireMap`) zeigt einen pulsierenden Warn-Ring, ein ⚠️-Badge und den Trend im Tooltip. Neuer Endpoint `GET /api/telemetry/:id/tire-history`. Reine Statistik, lokal.

---

## [v3.32.6] - 2026-07-01

### Behoben

- **Setup schlug bei der Admin-Erstellung fehl (`Transaction function cannot return a promise`)** ([#170](https://github.com/KnevS/Tesla-Carview/issues/170)): Der `db.transaction()`-Callback in `/api/setup/init` war `async` — das lehnt better-sqlite3 ab. Der Callback ist jetzt synchron (der bcrypt-Hash lief ohnehin schon außerhalb der Transaktion). Frische Installationen können den Setup-Wizard (Schritt 2) wieder abschließen.

---

## [v3.32.5] - 2026-07-01

### Behoben

- **Fleet-Telemetrie-Daten werden jetzt dekodiert.** Firmware 2026.20.3 sendet die Telemetrie als **FlatBuffers-Envelope mit eingebettetem Protobuf**, nicht als reines Protobuf — der bisherige Decoder scheiterte an jedem Paket (`invalid wire type 4`). Der Receiver (`fleetTelemetry.js`) entpackt den Envelope jetzt mit einem schlanken FlatBuffers-Reader (VIN, Timestamp, Payload) und dekodiert das eingebettete Protobuf. Zusätzlich `Field.Soc` von 12 auf **8** korrigiert (Tesla-Enum). Live verifiziert: PackVoltage/PackCurrent kommen mit plausiblen Werten an (≈391 V / −0,5 A), keine Decode-Fehler mehr. Damit ist die Fleet-Telemetry-Kette Ende-zu-Ende funktionsfähig.

---

## [v3.32.4] - 2026-07-01

### Behoben

- **Fleet-Telemetry-Aktivierung + Streaming-Routing repariert — fünf Fehler, die verhinderten, dass Fahrzeuge den Stream überhaupt aufbauen.** Bislang schlug `fleet_telemetry_config` immer fehl, und die Fehlermeldung schickte Nutzer grundlos in den Tesla-Support („Partner-Zugang beantragen"), obwohl alle Tesla-Voraussetzungen erfüllt waren. Nach diesen Fixes akzeptiert Tesla die Config und das Fahrzeug baut den Telemetrie-Stream zum Receiver auf (die Dekodierung der Streaming-Pakete an Teslas aktuelles Protobuf-Format folgt separat):
  - **Falscher Endpoint/Body**: Das Anlegen läuft über den Fleet-Level-Endpoint `POST /api/1/vehicles/fleet_telemetry_config` mit `{ vins:[…], config }` — nicht über den per-VIN-Pfad (der kennt nur GET/DELETE und liefert bei POST einen irreführenden HTML-404).
  - **Irreführender Fehlertext entfernt**: Ein 404 wird nicht mehr als „nicht freigeschaltet" interpretiert; der echte Tesla-Fehler wird durchgereicht. `skipped_vehicles` (fehlender Virtual Key / HW / Firmware / Limit) wird jetzt pro Fahrzeug ausgewiesen.
  - **Ungültige `alert_types` entfernt** (`autopilot` wird von Tesla abgelehnt).
  - **`exp` auf 360 Tage begrenzt** (Tesla lehnt > ~364 Tage ab).
  - **`ca` enthält jetzt eine echte Zertifikatskette** statt eines leeren Strings (den Tesla mit „ca is not a valid PEM" ablehnt) — live per TLS-Handshake gegen die eigene Domain ermittelt, wahlweise via `TELEMETRY_CA` / `TELEMETRY_CA_PATH` überschreibbar.
- **WebSocket-Routing für den Telemetrie-Stream (`deploy/nginx-internal.conf`)**: Tesla-Fahrzeuge (Hermes-Client) verbinden sich auf dem Root-Pfad `/` der Domain; solche Upgrade-Requests werden jetzt an den Backend-Receiver geroutet, statt die Frontend-HTML auszuliefern. Ohne diese Weiche kamen nie Streaming-Daten an.

---

## [v3.32.3] - 2026-06-21

### Geändert

- **Handbuch-Übersetzungen nachgezogen (fr/es/tr/el)**: Die vier KI-Sprach-Handbücher erhalten die Drop-Absätze v3.24–v3.32 (Ladeverlauf/Kosten/Ladefenster, Batterie-Prognose + Standby-Drain, persönliche Reichweite, vorausschauende Wartung + 12-Monats-Kostenausblick, Betriebs-Selbsttest) — damit sind alle sechs Handbücher inhaltlich gleichauf. Schließt den letzten Doku-Backlog der Value-Drop-Reihe.

---

## [v3.32.2] - 2026-06-21

### Geändert

- **Deploy-Healthcheck**: Der Deploy-Workflow prüft nach dem Hochziehen jetzt aktiv `http://localhost:8080/api/health` (bis zu 12× über ~36 s) und schlägt fehl, wenn das Backend über den Host-nginx-Port nicht antwortet — inklusive Ausgabe der letzten Backend-Logs und des nginx-Port-Mappings. Lehre aus dem 502-Ausfall vom 21.06., der zuvor unbemerkt als „success" durchlief.

---

## [v3.32.1] - 2026-06-21

### Geändert

- **i18n-Nachzug für `TariffWidget` und `ServiceIntervalsCard`**: Beide Komponenten waren deutsch-hartkodiert und sind jetzt vollständig lokalisiert (Strompreis-Widget + Wartungsintervalle inkl. Status-Labels, Fällig-/Prognose-Texte, Modal, Buttons, Alerts) — in allen sieben Sprachen. Datums-, Zahlen- und Preisformatierung folgt jetzt der aktiven Sprache. Reine Verbesserung, keine Verhaltensänderung.

---

## [v3.32.0] - 2026-06-21

### Neu

- **Betriebs-Selbsttest (Roadmap-Drop 06 — Abschluss der Value-Drop-Roadmap)**: Neuer Admin-Selbsttest unter **System** prüft auf Knopfdruck (und automatisch wöchentlich im nächtlichen Wartungslauf) Sicherheit und Backup-Integrität: MFA-Abdeckung, Verschlüsselungsschlüssel, kritische Secrets, Audit-Log-Aktivität, **SQLite-Integritätsprüfung** sowie Aktualität und **Integrität des letzten Backups** (Datei vorhanden, Größe, JSON gültig, alle Tabellen enthalten) — als Ampel-Report. Neuer Service `backend/src/services/selfCheck.js` + Routen `GET/POST /api/system/self-check[/run]` (requireAdmin), Wochenlauf in `nightlyMaintenance`. Persistenz über `tenant_settings` (keine DB-Migration). Reine Diagnostik, keine KI. Das bestehende System-Health-Banner (Tesla-API-Budget, Poller-Latenz, Circuit-Breaker) bleibt als Live-Betriebsübersicht daneben.

---

## [v3.31.0] - 2026-06-21

### Neu

- **Vorausschauende Wartung & 12-Monats-Kostenausblick (Roadmap-Drop 05)**: Die Wartungs-Intervalle zeigen jetzt neben „noch X km" eine **Zeitprognose** — aus deiner tatsächlichen Fahrleistung (Ø km/Tag der letzten 90 Tage) wird hochgerechnet, wann ein km-Intervall fällig wird („≈ in ~6 Wochen"). Das TCO-Cockpit bekommt einen **12-Monats-Kostenausblick** (Wartung + Strom aus den letzten 12 Monaten fortgeschrieben, plus Versicherung/Steuer). Der HU/TÜV-Termin läuft als reguläres Intervall mit Countdown mit. Backend: `computeStatus` um `predicted_days`/`km_per_day` erweitert, neue Route `GET /api/tco/vehicles/:id/forecast`. Reine Statistik, keine KI, keine DB-Migration. Lokalisiert in allen sieben Sprachen.

---

## [v3.30.0] - 2026-06-21

### Neu

- **Proaktive Wochen-Insights (Roadmap-Drop 04)**: Neue Dashboard-Karte „Deine Woche" — der Assistent meldet sich von selbst mit kurzen Klartext-Hinweisen aus den letzten 7 Tagen: Fahrleistung, Verbrauch vs. deinem 90-Tage-Schnitt (inkl. datengetriebener Begründung „… vermutlich wegen Kälte" anhand der Wochentemperatur), Ladekosten und offene Auffälligkeiten. Neuer Service `backend/src/services/insightEngine.js` + Route `GET /api/insights/weekly` (user-gescoped über `vehicle_users`). **Reine Statistik, keine KI** — eine optionale LLM-Veredelung (lokal via Ollama) lässt sich später andocken, sobald ein KI-Provider aktiv ist; die Karte funktioniert ohne jeden Provider. Lokalisiert in allen sieben Sprachen.

---

## [v3.29.0] - 2026-06-21

### Neu

- **Persönliche Reichweite statt WLTP (Roadmap-Drop 03)**: Der Routenplaner schätzt den Ankunfts-Ladestand jetzt aus deinem **eigenen, temperatur-abhängigen Verbrauch** statt aus der WLTP-Reichweite. Neuer Service `backend/src/services/consumptionModel.js` bildet aus der Trip-Historie den erwarteten kWh/100-km-Verbrauch; ist die Ziel-Temperatur bekannt, zählen nur Fahrten aus einem ±7-°C-Fenster (Kälte-/Hitze-Mehrverbrauch datengetrieben). Der Planer zeigt zusätzlich ein **Vertrauensband** (erwartete Einzelfahrt-Schwankung), die Datenbasis (Verbrauch bei X °C bzw. persönlicher Schnitt) und eine **„Könnte knapp werden"-Warnung**, wenn das Band ins Kritische reicht. Neue Route `GET /api/routing/consumption-model` (nach Fahrzeug gescoped; schätzt zudem die nutzbare Kapazität aus rated range + WLTP-Modellverbrauch). Reine Statistik, keine KI; fällt ohne genügend Daten sauber auf die bisherige WLTP-Schätzung zurück. Lokalisiert in allen sieben Sprachen.

---

## [v3.28.0] - 2026-06-21

### Neu

- **Standby-Drain-Trend-Warnung (Roadmap-Drop 02, Teil 2 — Drop 02 abgeschlossen)**: Die Phantom-Drain-Sektion warnt jetzt nicht mehr nur bei Einzel-Spikes, sondern erkennt einen **dauerhaft erhöhten** Standby-Verlust: Der Median der letzten 7 Tage wird gegen die 30 Tage davor verglichen. Bei anhaltend >0,8 %/h (erhöht) bzw. >1,5 %/h (stark) erscheint ein farbiger Hinweis-Banner mit Handlungsempfehlung (Sentry-Modus, dauerverbundene Apps, BMS prüfen). `GET /api/battery/phantom-drain` liefert dazu einen `assessment`-Block (recent-/baseline-Median, Trend, Severity). Reine Statistik, keine KI. Lokalisiert in allen sieben Sprachen; README + Handbuch (DE/EN) für Drop 02 ergänzt.

---

## [v3.27.0] - 2026-06-21

### Neu

- **Batterie-Gesundheit mit Prognose (Roadmap-Drop 02, Teil 1)**: Neue Sektion „Gesundheit & Prognose" in der Batterie-Ansicht. Aus den vorhandenen `battery_snapshots` wird die je Tag auf 100 % SoC normierte Reichweite gebildet, darauf eine Kleinste-Quadrate-Regression gerechnet und in die Zukunft fortgeschrieben — mit 95-%-Konfidenzband. Zeigt Degradationsrate (%/Jahr und km/Jahr), heutige Reichweite bei 100 %, prognostizierte Reichweite in 3 Jahren (inkl. Spanne) und die geschätzte Zeit bis 80 % des Startwerts; Chart mit Messwerten, 7-Tage-Glättung, Prognoselinie und Band. **Reine Statistik, keine KI** — bewusst ohne externe Mathe-Bibliothek (Supply-Chain-Hygiene). Neue Route `GET /api/battery/forecast` (nach Fahrzeug/Tenant gescoped via `vehicle_users`, Admin sieht alle) + Service `backend/src/services/batteryForecast.js`. Lokalisiert in allen sieben Sprachen.

### Hinweise

- Zweiter Roadmap-Drop (siehe `docs/roadmap.md`). Die Prognose erscheint erst ab ≥ 14 Messtagen — bis dahin ein erklärender Hinweis statt eines leeren Charts. Referenz „100 %" ist der Startwert der jeweiligen Messreihe (konsistent mit der bestehenden Degradations-Übersicht).

---

## [v3.26.0] - 2026-06-21

### Neu

- **Günstige Ladefenster (Roadmap-Drop 01, Abschluss Lade-Trilogie)**: Neue Sektion „Günstige Ladefenster" in der Laden-Ansicht. Zeigt den aktuellen Strompreis, das günstigste **4-Stunden- und 8-Stunden-Fenster** der nächsten 24 Stunden (Start/Ende/Ø-Preis) sowie ein beschriftetes Stundenraster mit Preisklassen-Färbung (grün < 10 ct, gelb < 25 ct, rot darüber; das günstigste 4h-Fenster grün hervorgehoben). Datenquelle ist die bestehende Route `GET /api/tariff/prices` (aWattar/Tibber). Ist kein Tarif-Anbieter eingerichtet, erscheint ein erklärender Hinweis statt eines Fehlers. Neue Komponente `frontend/src/components/ChargingTariffWindows.vue` — anders als das kompakte Dashboard-`TariffWidget` vollständig lokalisiert in allen sieben Sprachen.

---

## [v3.25.0] - 2026-06-21

### Neu

- **Kostenaufschlüsselung nach Ladeort (Roadmap-Drop 01)**: Neue Sektion „Kosten nach Ort" in der Laden-Ansicht zeigt je Ladeort die Anzahl Ladungen, geladene kWh, Gesamtkosten und den durchschnittlichen €/kWh-Preis — mit Heim-/Auswärts-Kennzeichnung. Als kostenlos markierte Ladungen zählen mit 0 €. Backend: neue aggregierende Route `GET /api/charging/cost-by-location` (reine SQL-Aggregation, nach Tenant/Fahrzeug gescoped, vor `/:id` gemountet). Lokalisiert in allen sieben Sprachen.

---

## [v3.24.0] - 2026-06-21

### Neu

- **Ladeverlauf je Ladesession (Roadmap-Drop 01)**: In der Ladeliste öffnet „📈 Verlauf ansehen" eine Detailansicht der einzelnen Session. Sie zeigt die **Leistungs- und Ladestandskurve über die Zeit** (Doppelachse kW/%, aus den bereits erfassten `charging_points`), dazu Eckdaten: Dauer, Ladestand-Verlauf inkl. Δ, nachgeladene kWh, durchschnittliche und Spitzenleistung sowie Kosten und Tarif. Zusätzlich werden **Netzentnahme und Ladeverlust als klar gekennzeichnete Schätzung** ausgewiesen — Tesla meldet nur die batterieseitig nachgeladene Energie, daher wird mit einem je Ladetyp angenommenen Wirkungsgrad hochgerechnet (AC ~88 %, DC/Tesla ~94 %). Neue Komponente `frontend/src/components/ChargingSessionDetail.vue`, gespeist aus dem bestehenden `GET /api/charging/:id`; vollständig lokalisiert in allen sieben Sprachen.

### Hinweise

- Erster von sechs zweiwöchigen „Value-Drops" — die geplante Reihenfolge steht in `docs/roadmap.md`. Die aggregierte Ladekurve in „Batterie" (Ø-Spitzenleistung je SOC-Band über alle Sessions) bleibt unberührt; diese Ansicht zeigt bewusst den Verlauf **einer** Session.

---

## [v3.23.8] - 2026-06-21

### Geändert

- **Browser-Sprache hat Vorrang vor dem Mandanten-Default**: Die Sprach-Auflösung wurde umgestellt. Neue Reihenfolge (höchste Priorität zuerst): explizite Benutzer-Präferenz (`user.lang`) → Browser-Sprache (`navigator.language`, beim ersten Besuch in `localStorage` gemerkt) → `localStorage` → Mandanten-Standard (`tenantDefaultLocale`, nur beim allerersten Besuch ohne Browser-Match) → `de`. Bisher überschrieb der Mandanten-Default nach dem Login die vom Browser erkannte Sprache. `applyFromUser()` wendet jetzt **nur noch eine explizit gesetzte `user.lang`** an und lässt die erkannte Browser-Sprache sonst unangetastet (`frontend/src/store/lang.js`).

### Behoben

- **Geo-Spracherkennung aktualisiert jetzt auch den Pinia-Store**: Wenn die Geo-Antwort eine abweichende Sprache liefert, wird neben `i18n.global.locale` und `localStorage` nun auch der Sprach-Store (`useLangStore().current`) nachgezogen, sodass die Sprachauswahl in der UI sofort korrekt angezeigt wird — die Anpassung geschieht über dynamischen Import, um eine zirkuläre Abhängigkeit zu vermeiden (`frontend/src/plugins/i18n.js`).

---

## [v3.23.7] - 2026-06-21

### Behoben

- **CI: Versions-Badge bleibt nicht mehr veraltet hängen**: Der Workflow „Update Version Badge" hat nach jedem Versionssprung per `git push` direkt auf `main` geschrieben — das scheitert an der Branch-Protection (9 Pflicht-Checks müssen auf jedem neuen Commit grün sein), weshalb das README-Badge zuletzt auf `v3.22.0` festhing, obwohl der Code längst auf `v3.23.6` war. Der Workflow ist jetzt **ersatzlos entfernt**; stattdessen liest das Badge in `README.md`/`README.en.md` die Version über einen dynamischen [shields.io](https://shields.io)-Endpoint (`github/package-json/v`) direkt aus `backend/package.json` — es aktualisiert sich von selbst, ohne Commit, Push oder PAT.
- **CI: Dependabot-Auto-Merge labelt Major-Bumps wieder korrekt**: Der Schritt „Label major bumps" rief `gh label create` ohne Repo-Kontext auf und scheiterte mit `fatal: not a git repository` (der Job hat bewusst keinen Checkout). Behoben durch ein Job-Level-`GH_REPO: ${{ github.repository }}`, das allen `gh`-Aufrufen den Repo-Bezug gibt. Patch-/Minor-Bumps wurden weiterhin sauber gemergt (deren `gh pr merge` leitet das Repo aus der vollen PR-URL ab).

---

## [v3.23.6] - 2026-06-20

### Sicherheit

- **Partner-Registrierung & Telemetry-Konfig gegen unauthentifizierten Zugriff abgesichert**: `backend/src/routes/telemetryConfig.js` ist in `index.js` an zwei Stellen gemountet — öffentlich unter `/.well-known/appspecific` (vor `app.use(requireAuth)`, damit Tesla den Public-Key abrufen kann) und unter `/api/fleet` (hinter Auth). Dadurch waren `POST /partner/register`, `POST /telemetry/configure[/:vin]` und `GET /telemetry/status` über den öffentlichen Mount auch **ohne Authentifizierung** erreichbar; da `getTenantSetting` bei fehlender Tenant-DB auf `.env` zurückfällt, hätte ein Unbefugter eine Tesla-Partner-Registrierung mit den Operator-Credentials auslösen können. Fix: die schreibenden Routen sind jetzt `requireAuth + requireAdmin`, die Status-Route `requireAuth`; nur die Public-Key-GET-Route bleibt offen.
- **Registrierungs-Domain nicht mehr client-steuerbar**: `POST /partner/register` übernahm in v3.23.5 eine optionale `domain` aus dem Request-Body als Fallback. Dieser Body-Wert wird nicht mehr gelesen — die Domain wird ausschließlich serverseitig bestimmt (`FRONTEND_URL`, sonst der vom Server beobachtete `Host`-Header). Tesla verifiziert die Domain ohnehin über den Public-Key-Pfad, womit kein abweichender Wert registrierbar ist.

---

## [v3.23.5] - 2026-06-20

### Neu

- **Tesla-App-Registrierung direkt im Wizard („Königsklasse")**: Bisher musste die einmalige Partner-Registrierung bei Tesla (`POST /api/1/partner_accounts`) von Hand per `curl` erfolgen — Voraussetzung dafür, dass Fleet Telemetry (Live-GPS) überhaupt freigeschaltet werden kann. Jetzt erledigt der Einrichtungs-Assistent (Admin-Hub → 🛠️) das selbst: Client ID + Secret eintragen, die erkannte Domain einmal bestätigen, ein Klick auf „🔑 Jetzt bei Tesla registrieren" (oder einfach „Weiter") — TeslaView holt im Hintergrund ein `client_credentials`-Token und meldet die App bei Tesla an. Erfolg wird gemerkt und bei Domain-Wechsel eine Re-Registrierung angeboten. Neue Felder in `GET /api/system/tesla-credentials` (`domain`, `partner_registered_domain`); `POST /api/fleet/partner/register` akzeptiert jetzt eine optionale `domain` (Fallback, falls `FRONTEND_URL` fehlt) und persistiert den Erfolg in `tenant_settings`.

### Sicherheit

- **Sicherheits-Hygiene der Auto-Registrierung**: Das Client Secret verlässt nie den Server (verschlüsselt in `tenant_settings`, gelesen serverseitig, gesendet nur an Teslas Token-Endpoint — nie an den Browser). Die registrierte Domain ist nicht frei wählbar: `FRONTEND_URL` (die Betriebs-Domain) ist autoritativ, ein vom Client gesendeter Wert dient nur als Fallback. So kann kein abweichender Wert aus dem Browser eine falsche Domain registrieren; Tesla verifiziert die Domain ohnehin über den Public-Key unter `/.well-known/appspecific/com.tesla.3p.public-key.pem`. Die Eingabe wird als Hostname validiert, die Route ist Admin-only.

---

## [v3.23.4] - 2026-06-20

### Behoben

- **Fleet-Login blieb im pausierten Owner-Modus hängen (`OWNER_API_PAUSED`)**: Wer sein Tesla-Konto einmal im Owner-API-Modus verbunden hatte (`tesla.auth_mode='owner'`) und die Owner-API anschließend pausierte, blieb auch nach einem korrekten Fleet-OAuth-Login in diesem Zustand gefangen — denn `exchangeCode()` setzte den Modus nie zurück. Folge: Jeder Fleet-API-Aufruf (inkl. `fleet_telemetry_config`) warf intern den Sentinel `OWNER_API_PAUSED`, obwohl gültige Fleet-Tokens vorlagen; das Telemetry-Setup pro Fahrzeug scheiterte mit „Letzter Versuch fehlgeschlagen". Fix: Ein erfolgreicher Fleet-Login in `backend/src/services/teslaApi.js` setzt nun spiegelbildlich zu `exchangeOwnerCode()` `tesla.auth_mode='fleet'` und hebt `tesla.owner_api_paused` auf.

---

## [v3.23.3] - 2026-06-15

### Sicherheit

- **IDOR-Read-Pfade in Battery-Companion (anomalies-persisted, precondition-suggestions) geschlossen**: `GET /api/battery/anomalies-persisted` und `GET /api/battery/precondition-suggestions` filterten bisher nur über einen optionalen `vehicle_id`-Query-Parameter. Ein Fahrer-Account konnte damit Listen aller Battery-Anomalien und Vorklim-Vorschläge des Mandanten lesen (inkl. Display-Namen und Detail-JSON fremder Fahrzeuge) und durch wechselnde `vehicle_id`-Werte gezielt enumerieren. Fix: für Non-Admin wird die WHERE-Klausel um `vehicle_id IN (SELECT vehicle_id FROM vehicle_users WHERE user_id=?)` ergänzt, sodass Fahrer ausschließlich Rows zu ihnen zugewiesenen Fahrzeugen sehen; Admin-Sicht unverändert. Ergänzt den IDOR-Fix aus v3.23.2 auf den Write-Pfad.
- **Bekannte verbleibende IDORs in `backend/src/routes/battery.js`**: `GET /snapshots`, `GET /degradation`, `GET /charging-curve`, `GET /efficiency-by-temp`, `GET /phantom-drain`, `GET /anomalies`, `GET /health-summary` und `POST /snapshot` filtern weiter ungeprüft auf einem User-übergebenen `vehicle_id`. Wird in einem separaten Sweep mit ESLint-Regel oder Middleware-Pattern adressiert, sobald die Frontend-Aufrufer auditiert sind.

---

## [v3.23.2] - 2026-06-15

### Sicherheit

- **IDOR (Authorization) auf TCO-Lesepfaden geschlossen**: `GET /api/tco/vehicles/:id` und `GET /api/tco/vehicles/:id/service-records` lieferten Daten an jeden eingeloggten Nutzer aus, der die `vehicle_id` kannte — kein Owner-Check. Damit konnte ein Fahrer-Account TCO-Kennzahlen und Service-Historie fremder Fahrzeuge desselben Mandanten enumerieren. Fix: neuer Helper `assertVehicleAccess(req, vehicleId)` in `backend/src/routes/tco.js` mit Admin-Bypass plus `SELECT 1 FROM vehicle_users WHERE vehicle_id=? AND user_id=?` für Fahrer, antwortet `403 'Kein Zugriff auf dieses Fahrzeug'` wenn nicht zugewiesen. Pattern aus `routes/owntracks.js` übernommen. Die schreibenden TCO-Endpoints sind unverändert admin-only und damit nicht betroffen.
- **IDOR (Authorization) auf Battery-Anomaly-Mutationen geschlossen**: `POST /api/battery/anomalies-persisted/:id/seen`, `…/dismiss` und `POST /api/battery/precondition-suggestions/:id/dismiss` führten ihren `UPDATE` ausschließlich auf der `id` aus. Ein Fahrer-Account konnte damit fremde Battery-Anomalien und Vorklim-Vorschläge als gesehen/verworfen markieren. Fix: die drei `UPDATE`-Statements bekommen eine zusätzliche `vehicle_id IN (SELECT vehicle_id FROM vehicle_users WHERE user_id=?)`-Klausel mit Admin-Bypass (`? = 1 OR …`); wenn `r.changes === 0` antwortet der Endpoint mit `404`, sodass weder Existenz noch Zugriff der fremden Anomalie offengelegt werden.

---

## [v3.23.1] - 2026-06-15

### Behoben

- **Neustart-Banner in den Admin-Einstellungen war während des Neustarts unsichtbar**: Der "Server startet neu…"-Banner in `AdminSettings.vue` war mit `sticky top-2 z-50` positioniert, das `MaintenanceOverlay` (das den Bildschirm während des Backend-Neustarts abdeckt) liegt aber als `fixed inset-0 z-index:100`. Damit verschwand der Banner exakt in dem Moment, in dem er gebraucht wurde — nach dem Klick auf "Sofort neu starten" sah der Admin nur die Maintenance-Seite, keine Fortschritts- oder Erfolgsmeldung. Fix: Banner auf `fixed top-2 left-1/2 -translate-x-1/2 z-[200]` mit responsiver `w-[min(640px,calc(100vw-1rem))]` umgestellt, sodass er zentriert über dem Overlay schwebt und der grüne Erfolgs-Banner nach dem `app-up`-Event sichtbar bleibt.

---

## [v3.23.0] - 2026-06-11

### Security — Supply-Chain-Hardening

Externe Security-Review am 2026-06-11 hat zwei Hauptrisiken bei AI-assistierter Entwicklung benannt: AI-Slop in PII/Auth/Crypto-Bereichen und blindes Hinzufügen von NPM-Dependencies. Dieser Release schließt die noch offenen Lücken in der CI-Pipeline:

**CI-Workflows ergänzt** (`.github/workflows/`):
- `security.yml` → neue Jobs:
  - **`semgrep` (SAST)** mit OWASP-Top-10 + JS/TS + Secrets Rule-Packs, `--metrics=off` für Datensparsamkeit. **Aktuell informational** (`continue-on-error: true`) — die heutige Baseline hat 17 Findings (Dockerfile-USER, nginx host-header, GCM-no-tag-length, express-traversal, tls-verification, h2c-smuggling). Diese werden in eigenen Folge-PRs triagiert; danach wird der Job auf blockierend gestellt.
  - **`sbom` (CycloneDX)** für Backend und Frontend als Build-Artefakt, 90 Tage Retention. Per `npx @cyclonedx/cyclonedx-npm` ad-hoc generiert — keine neue runtime-Dependency.
- `ci.yml` → `npm ci` durch `npm ci --ignore-scripts` ersetzt (Backend + Frontend). Blockt blindes Ausführen von `postinstall`-Hooks externer Pakete im CI-Runner. Lint/Build brauchen keinen Native-Code; Production-Dockerfiles bauen native Deps (`argon2`, `better-sqlite3`) in eigenem Schritt.

**Was vorher schon stand und unverändert bleibt:** gitleaks (Secret-Scan über volle Historie), trivy fs (Lockfiles + Dockerfile-Basisimages), npm audit (Backend + Frontend, prod-only blockierend, wöchentlich Mo 06:00 UTC), CODEOWNERS für sensible Pfade (Auth, Crypto, DB, Audit, externe APIs, Lockfiles).

**Auto-Update (NEU):**
- `dependabot.yml` erweitert um `package-ecosystem: docker` für Backend und Frontend Dockerfiles. GitHub-Actions-Schedule auf wöchentlich Mo 06:00 Europe/Berlin synchronisiert; alle Ökosysteme gruppieren minor+patch.
- **`.github/workflows/dependabot-auto-merge.yml`** — neuer Workflow, der Dependabot-PRs für `patch` und `minor` automatisch mergt, sobald alle CI-Gates grün sind (`gh pr merge --auto --squash`). Major-Bumps werden mit `major-bump` + `needs-review` gelabelt.
- **Voraussetzung in GitHub-Settings**: „Allow auto-merge" auf Repo-Level aktivieren; Branch-Protection auf `main` darf keine Required-Reviews für `dependabot[bot]` erzwingen (Required-Checks bleiben aktiv).

**Geltungsbereich:** keine Code-Pfad-Änderung an Backend oder Frontend, kein Production-Deploy-Risiko. Reine CI-Erweiterung.


## [v3.22.0] - 2026-06-08

### Hinzugefügt — GPS-Setup-Assistent für Endnutzer

Neuer 5-Schritt-Wizard `GpsSetupWizard.vue`, der normale (Nicht-Admin-)User durch die OwnTracks-Einrichtung führt. Bisher mussten Nutzer entweder den AdminSetupWizard öffnen (Admin-only, viele irrelevante Felder) oder manuell durch die MyTracking-Seite — beides nicht ideal für Erstbenutzung.

**Schritte:**
1. **Willkommen** — Erklärung warum OwnTracks (Owner-API ist tot), was man bekommt, Datenschutzhinweis
2. **App installieren** — Plattform-Toggle (iOS/Android, initial via UA), Store-Links (App Store, Play Store, F-Droid empfohlen), Hintergrund-Standort-Hinweis
3. **Gerät anlegen** — Bezeichnung + Fahrzeug + Standard-Trip-Typ, dann QR-Code-Display + .otrc-Datei-Download
4. **Test-Aufzeichnung** — Live-Check ob erster Ping eingegangen ist, mit "Jetzt prüfen"-Button und Troubleshooting-Tips
5. **Bluetooth-Validierung (optional)** — iOS-Shortcut-Hinweis oder Android-Tasker-Hinweis, mit Skip-Note

**Trigger:**
- Button "🧭 Setup-Assistent" oben rechts in MyTracking.vue (für alle User)
- Nach Wizard-Finish: `load()` der Devices-Liste, damit das neue Gerät direkt sichtbar wird

**i18n:** Neue `gpsSetup`-Section mit ~50 Keys in allen 7 Sprachen (DE/EN/FR/ES/TR/EL/UK).

Folgt der Usability-Pflicht: jede Erstinstallation soll ohne externe Doku machbar sein.

---

## [v3.21.0] - 2026-06-08

### Hinzugefügt — Betriebsbuch-Einträge editierbar (mit Audit-Log)

Bisher konnten Betriebsbuch-Einträge nur angelegt und gelöscht werden. Korrekturen erforderten „löschen + neu anlegen", wodurch die Audit-Spur verlorenging. Jetzt:

- **Edit-Button (✎)** neben jedem Eintrag in der Liste
- Form wird wiederverwendet (POST oder PUT, abhängig von `editingId`)
- Header zeigt „Eintrag bearbeiten" statt „Neuer Eintrag"
- Im Eintrag sichtbar: kleines blaues `✎ bearbeitet`-Badge mit Tooltip „Zuletzt geändert: …" wenn `updated_at > created_at`

**Audit-Log für ALLE Logbook-Mutations:**
- `logbook.create` → `{id, vehicle_id, title, category, entry_date, cost}`
- `logbook.update` → `{id, vehicle_id, changes: {field: {before, after}}}` — nur die tatsächlich geänderten Felder, kein Spam bei No-Op-Save
- `logbook.delete` → `{id, vehicle_id, snapshot: {…volle Eintragsdaten…}}` — ermöglicht manuelles Restore aus dem Log

**Backend-Härtung:**
- PUT prüft Existenz (404 statt stiller No-Op)
- DELETE prüft Existenz und liefert Snapshot im Audit für Restore
- PUT liefert die aktualisierte Zeile zurück (inkl. `created_by_username`)

**i18n (alle 7 Sprachen):**
- Neue Keys `maintenanceLog.editEntry`, `editTooltip`, `editedLabel`, `editedTooltip`

Folgt der Konsistenz-Pflicht: jede Backend-Mutation auditiert, Frontend invalidiert sofort.

---

## [v3.20.0] - 2026-06-08

### Hinzugefügt — TCO-Cockpit Leasing-Erweiterung

Bisher konnte das TCO-Cockpit nur Kauf-Fahrzeuge sauber abbilden. Jetzt unterstützt es zusätzlich Leasing-Verträge mit voller Kostenstellen-Aufschlüsselung.

**Schema (vehicles-Tabelle, neue Spalten):**
- `is_leasing` (0/1) — Finanzierungs-Art
- `leasing_down_payment_eur` — Anzahlung
- `leasing_monthly_rate_eur` — Monatsrate
- `leasing_term_months` — Vertragslaufzeit
- `leasing_buyback_eur` — Restwert/Rückkaufpreis (nur nach Vertragsende oder bei Übernahme angerechnet)
- `leasing_included_km` — Inklusiv-km gesamt
- `leasing_extra_km_rate_eur` — €/km für Mehrkilometer

**TCO-Berechnung bei Leasing:**
- Wertverlust-Posten = Anzahlung + (vergangene Monate × Monatsrate) + Rückkaufpreis (falls Laufzeit beendet)
- Mehrkilometer-Kosten = max(0, gefahrene_km − anteilig_erwartete_km) × Tarif
- Verlustberechnung bei Kauf bleibt unverändert (`depreciation_kind: 'purchase' | 'leasing'`)

**Tco.vue Frontend:**
- Toggle „💶 Kauf" / „📄 Leasing" am Anfang der Stammdaten-Form
- Bei Leasing: Anzahlung, Monatsrate, Laufzeit, Restwert, Inklusiv-km, Mehrkilometer-Tarif (statt Anschaffungspreis/Verkaufspreis)
- Lese-Modus zeigt Finanzierungs-Art als Badge an
- Mehrkilometer-Kosten werden im Lese-Modus als Warnhinweis (amber) angezeigt sobald > 0

**i18n (alle 7 Sprachen):**
- Neue Keys `tco.base.purchaseType.purchase` + `tco.base.purchaseType.leasing`
- Neue Subsection `tco.base.leasing.*` mit 12 Keys (startDate, termMonths, downPayment, monthlyRate, buyback, includedKm, extraKmRate, etc. + Tooltips)

### Behoben — Marketing-Site Bento-Karten 9-12 ohne Grid-Klassen

Die Karten App-Hub, In der Nähe, Ladeorte-Auto-Limit und OwnTracks-Validation waren nur als `.b-card` markiert ohne `.b-N`-Klasse. Damit fielen sie aus dem `repeat(12, 1fr)`-Grid raus und wurden „nackt" untereinander gerendert. Fix: `.b-9` span 8, `.b-10` span 4, `.b-11` span 7, `.b-12` span 5; plus responsive Stufen für Tablet und Mobil.

---

## [v3.19.0] - 2026-06-08

### Hinzugefügt — Mehrsprachigkeit komplett (Sprint „Vollständige 7-Sprachen-Coverage")

Alle Bereiche von TeslaView sind nun **vollumfänglich** in allen 7 Sprachen verfügbar:

**App-Frontend (`frontend/src/locales/`):**
- `uk.json` von 523 Keys (24 % Coverage) auf **2176 Keys (100 % Coverage)** ausgebaut — 35 fehlende Sections nachgezogen (adminSetup, wizard, control, settings, routes, handbook, system, setup, maintenanceLog, telemetry, energy, register, automations, mfa, users, billing, legal, chargers, sleep, webhooks, chargingLocations, annualReport, pair, climate, community, grok, invite, teslaUsage, exportPage, data, launcherAdmin, chargingHeatmap, logbook, locationHeatmap, drivers)
- Andere AI-Sprachen (fr, es, tr, el): bereits 100 % Coverage bestätigt durch Audit
- Übersetzung via 8 parallele KI-Subagents in einem Sprint

**README (7 Sprachen):**
- Neu: `README.fr.md`, `README.es.md`, `README.tr.md`, `README.el.md`, `README.uk.md`
- Sprach-Cross-Link-Header in DE+EN auf alle 7 Sprachen erweitert
- AI-Disclaimer in jeder Sprache nach Header

**docs/* (16 Files × 7 Sprachen = 112 Files):**
- Neu in FR/ES/TR/EL/UK je 16 Dateien: README, 01-quickstart, 02-deployment, 03-authentication, 04-tesla-api, 05-security-architecture, 06-fail2ban, 07-setup-wizard, 08-dokploy, 09-tesla-api-usage, 10-configuration, 11-operations, 12-high-availability, 13-roadmap-ideas, 14-network-access, 15-raspberry-pi-storage
- AI-Disclaimer als Banner direkt nach H1

**Wiki (`.github/wiki/`, 14 Seiten × 7 Sprachen = 98 Files):**
- Neu in UK: alle 14 Wiki-Seiten (Backup-and-Restore, Configuration, Features, First-Login, Home, Installation, Legal-Content, License-and-Usage, Multi-Tenant, Network-Access, Raspberry-Pi-Storage, Security, Tesla-API-Setup, Troubleshooting)
- EL von 2 auf 14 Seiten vervollständigt (12 neu)
- Wiki-Sync-Workflow triggert automatisch auf `.github/wiki/**` Push

**Marketing-Site (separates Repo, bereits in v3.18.0):**
- Slide-Dropdown-Sprachumschalter mit allen 7 Sprachen
- 160 Marketing-Keys vollständig in 7 Sprachen

**Setup-Wizards (AdminSetupWizard + Wizard-Section):**
- Vollständig in UK übersetzt (208 + 168 Keys), Konsistenz mit anderen 6 Sprachen

### Roadmap

- **v3.20.0**: TCO-Cockpit Leasing-Erweiterung
- **v3.21.0**: GPS-Setup-Wizard

---

## [v3.18.0] - 2026-06-08

### Geändert — Marketing-Site: Sprachumschalter als Slide-Dropdown + Sprache UK statt ZH

Der 7-Button-Sprach-Toggle der Marketing-Site nahm zu viel Platz in der Top-Nav ein. Jetzt: kompakter Single-Button mit aktueller Flagge + Code, der per Klick ein Slide-Dropdown mit allen 7 Sprachen einblendet (Outside-Click und Escape schließen wieder).

- **Slide-Dropdown** statt 7-Button-Reihe — opacity + translateY-Transition (180 ms), Chevron rotiert um 180° wenn offen
- Aktive Sprache ist im Menü dezent rot hervorgehoben (`rgba(227,25,55,.14)` + `--r-300`)
- ARIA: `role="listbox"`, `aria-haspopup`, `aria-expanded`, `data-open`-Attribut für CSS-State
- Outside-Click + Escape-Key schließen das Menü zuverlässig

### Geändert — App + Marketing: Chinesisch (zh) ersetzt durch Ukrainisch (uk)

Chinesisch wurde nach Reflexion zurückgezogen — Ukrainisch passt zum Self-Hosted-Open-Source-Profil von TeslaView besser (höhere Tesla-Affinität pro Kopf in der ukrainischen Diaspora, dazu Solidaritäts-Aspekt).

- **App-Frontend**: `frontend/src/locales/zh.json` ersetzt durch `uk.json`. `SUPPORTED_LOCALES` und `AI_TRANSLATED_LOCALES` enthalten jetzt `uk` statt `zh`. `fallbackLocale: { uk: ['en', 'de'] }`. `LANGS`-Eintrag mit Flagge 🇺🇦 und Label `Українська`
- **Marketing-Site**: `i18n.js` `zh:`-Block komplett durch `uk:`-Block ersetzt (160 Keys übersetzt). Browser-Auto-Detect erkennt jetzt `uk-*` statt `zh-*`
- AI-Disclaimer in allen 7 Sprachen aktualisiert: `FR/ES/TR/EL/UK` → `FR/ES/TR/EL/UK`
- Locale-Map für `screens_updated` Datums-Format um `uk: "uk-UA"` erweitert
- Stat-Sub für Sprach-KPI: `DE · EN · FR · ES · TR · EL · UK`

---

## [v3.17.0] - 2026-06-08

### Hinzugefügt — Marketing-Site auf 7 Sprachen + KI-Disclaimer

Die Marketing-Site teslaview-web war bisher nur DE+EN. Jetzt 7 Sprachen analog zur App: **DE + EN + FR + ES + TR + EL + UK**.

- Sprach-Toggle erweitert von 2 auf 7 Buttons (DE/EN/FR/ES/TR/EL/中)
- Browser-Auto-Detect erkennt jetzt `zh-*`, `fr-*`, `es-*`, `tr-*`, `el-*` und schaltet automatisch
- AI-Disclaimer prominent im Footer: „🤖 Übersetzungen für FR/ES/TR/EL/UK sind KI-unterstützt aus DE/EN. Korrekturen willkommen via GitHub." in jeweils Native-Sprache
- 155 Marketing-Keys × 5 neue Sprachen = 775 neue Übersetzungen
- Übersetzungen wurden parallel von 5 Subagents in einem Sprint generiert

### Geändert — MyTracking-Nav verschoben

Bisher in der Rubrik „Auswertungen". Logisch falsch — MyTracking ist Setup/Konfiguration. Jetzt in der Rubrik „Planung" (`plan`-Gruppe) neben Ladeorten und Automationen.

### Vorbereitung

- **v3.18.0** = TCO-Cockpit Leasing-Erweiterung (Anzahlung, Monatsrate, Laufzeit, Restwert/Rückkauf, Inklusiv-km)
- **v3.18.x** = GPS-Setup-Wizard für MyTracking
- **v3.19.x** = App-zh.json komplett ausgebaut (statt 10 % Coverage → 100 %)

---

## [v3.16.1] - 2026-06-08

### Behoben — TCO-Cockpit: Direktlink zu den Stammdaten

Wenn im TCO-Cockpit der Banner „Stammdaten unvollständig" erschien, musste der User den Stammdaten-Bereich selbst suchen. Jetzt:

- Im Banner ein klickbarer **„✎ Stammdaten jetzt eintragen →"**-Button
- Klick öffnet das Stammdaten-Formular **und** scrollt smooth dorthin (Anchor `#tco-base-form`)
- i18n-Key `tco.jumpToBase` in allen 7 Sprachen
- Folgt der Usability-Pflicht: jede Warnung soll auf einen Klick zur Handlungsaufforderung führen

---

## [v3.16.0] - 2026-06-08

### Hinzugefügt — Chinesisch (zh) als 7. Sprache + KI-Übersetzungs-Transparenz

**Sprachen ausgebaut von 6 auf 7:** Chinesisch (vereinfacht, zh) ergänzt — China ist einer der größten EV/Tesla-Märkte, konsequente Mehrsprachigkeit.

- `frontend/src/locales/zh.json` mit ~220 zentralen Strings (10% Coverage der ~2174 DE-Keys). Wichtigste Sektionen voll übersetzt: `common`, `nav`, `dashboard`, `trips`, `charging`, `battery`, `myTracking`, `footer`, `auth`, `notices`, `tripDetail`, `poi`, `nearby`, `launcher`, `lang`
- Restliche Strings fallen via `fallbackLocale: { zh: ['en', 'de'] }` auf Englisch (sekundär) und Deutsch (tertiär) zurück
- `SUPPORTED_LOCALES = [..., 'zh']` + `LANGS`-Array um Chinesisch erweitert (Flagge 🇨🇳, Label `中文`)
- Sprach-Toggle in `LangSwitcher.vue` zeigt automatisch alle 7 Sprachen
- Auto-Erkennung via `navigator.language` greift jetzt auch bei `zh-*`

### Hinzugefügt — KI-Übersetzungs-Transparenz

- Neue Konstante `AI_TRANSLATED_LOCALES = ['fr', 'es', 'tr', 'el', 'zh']`
- **AppFooter** zeigt bei diesen Sprachen einen dezenten Disclaimer: „🤖 Übersetzungen für FR/ES/TR/EL/UK sind KI-unterstützt aus DE/EN. Korrekturen willkommen via GitHub."
- i18n-Key `footer.aiTranslation` in allen 7 Sprachen — keine Mehrdeutigkeit, jeder Native-Speaker sieht es in seiner Sprache
- Memory-Pattern festgehalten in `feedback_ai_translation_transparency.md` für alle künftigen mehrsprachigen Projekte

### Datenkonzept

Disclaimer = passive UI-Marker, kein Tracking, kein Phone-Home. Ein Native-Speaker kann via GitHub-Issue Korrekturen einreichen.

### Roadmap

- **v3.17.0**: GPS-Setup-Wizard (analog zu AdminSetupWizard) — Step-by-Step durch OwnTracks-Anlage + Bluetooth-Setup
- **Marketing-Site separater Sprint**: i18n.js der teslaview-web auf 7 Sprachen erweitern (~159 Keys × 5 neue Sprachen = ~795 Strings, eigener Push)

---

## [v3.15.2] - 2026-06-08

### Hinzugefügt — App-Hub: TFF-Forum

[**TFF-Forum**](https://tff-forum.de) ist im App-Hub aufgenommen — die größte deutschsprachige Tesla-Community mit täglich neuen Beiträgen zu Reichweite, Laden, Tesla-Software-Updates, Tipps & Tricks. Kein Account-Zwang, datenschutzfreundlich, läuft im Tesla-Browser.

Region: DE-tagged (zeigt nur bei deutschsprachiger Tenant-Region, sofern Filter aktiv).

---

## [v3.15.1] - 2026-06-08

### Geändert — Hygiene-Nachzug für v3.15.0

- **Handbuch in allen 6 Sprachen** um `### Setup auf Android (statt iOS)`-Block in der `{#owntracks-validation}`-Sektion erweitert — analog zur App-UI mit MacroDroid/Automate/Tasker
- **Wiki Features (FR/ES/TR/EL)** um Messenger-FAQ-Block ergänzt (DE/EN waren in v3.15.0 schon)
- Pure Doku, keine Code-Änderung

---

## [v3.15.0] - 2026-06-08

### Hinzugefügt — Android-Setup für Bluetooth-Validierung

Bluetooth-Setup-Tab in MyTracking jetzt mit Plattform-Auswahl 📱 iOS / 🤖 Android. Plattform wird per User-Agent automatisch vorausgewählt, kann manuell umgeschaltet werden.

**Android-Anleitung** für drei Apps:
- **MacroDroid** (empfohlen, kostenlose Version): Bluetooth-Trigger + HTTP-GET-Request — Schritt-für-Schritt-Anleitung
- **Automate** (Llamalab, kostenlos bis 30 Blöcke): visueller Flow
- **Tasker** (3,49 € einmalig): Android-Power-User-Goldstandard

Ehrlicher Disclaimer: die Anleitung ist nicht auf Android live verifiziert — Sven hat kein Android-Gerät. Bei Problemen: GitHub-Issue → iterative Verbesserung.

### Geändert — iOS-Anleitung präziser

`iosFindHint` ergänzt: konkreter Hinweis wo „Inhalte aus URL abrufen" zu finden ist (Suchfeld „URL", Globus-Symbol) + „Leere Automation erstellen" muss explizit gewählt werden (nicht die Apple-Vorschläge).

### Geändert — Performance (Companion-Engine + Location-Actions)

Drei Push-Loops von sequenziell auf parallel via `Promise.allSettled` umgestellt — pro Anomalie/Vorklim-Suggestion/Location-Action laufen die Web-Push-Round-Trips an alle berechtigten User jetzt parallel. Bei einem Tesla mit 2-3 Fahrer-Accounts spart das ~200-600 ms pro Notification.

### Geändert — Datenbank-Indexes

Zwei neue Hot-Path-Indexe ergänzt:
- `idx_battery_anomalies_status` — beschleunigt `notifyNewAnomalies`-Query (`WHERE status='new'`)
- `idx_precondition_status` — beschleunigt `notifyOpenSuggestions`-Query

Auto-Migration in `runTenantMigrations`.

### Doku

- README + README.en um FAQ-Block „Warum Telegram, nicht WhatsApp / Signal?" — Tabelle mit Begründung pro Messenger, nachvollziehbar dokumentiert
- Wiki Features (DE + EN) gleiche Erklärung
- Android-Setup-Anleitung in allen 6 i18n-Sprachen (`amd1`-`amd5`, `androidApp1/2/3`, `automateDesc`, `taskerDesc`, `androidFeedback`, `androidUntested`, `androidAlternatives`)

---

## [v3.14.0] - 2026-06-08

### Geändert — Bluetooth-Setup radikal vereinfacht

Bisher umständliches Setup (Bluetooth-Name in iOS notieren, in TeslaView eintragen, POST-Methode konfigurieren) → jetzt **5-Schritte-Prozess mit Copy-URL + QR-Code**:

- **GET-Endpoints zusätzlich** zu POST: `/api/owntracks/in-vehicle/start|end/:token` reagiert jetzt auch auf GET. Damit funktioniert iOS-Kurzbefehle-Aktion „Inhalte aus URL abrufen" ohne Methoden-Konfiguration.
- **Bluetooth-Pairing-Name NICHT mehr Pflicht**: Setup gilt als aktiv, sobald der erste `in-vehicle/start`-Ping reinkommt. Neue Spalte `owntracks_devices.bluetooth_first_seen_at` markiert das. Vor dem ersten Ping läuft das Device im Legacy-Modus (keine Filter), danach strikt.
- **Schnell-Setup-UI in MyTracking** mit Copy-Buttons + QR-Codes pro URL (für Desktop→iPhone-Transfer) + Live-Status „✓ aktiv" nach erstem Ping.

### Hinzugefügt — IP-Schutz

Drei passive Marker gegen kommerzielle Code-Übernahme. **Keine Telemetrie**, kein Phone-Home, kein Server-Call — nur statische Wasserzeichen:

- **A) Copyright-Header** in allen 198 eigenen `.js`/`.vue`-Dateien unter `backend/src` und `frontend/src`: `© 2025-2026 Sven Krische · TeslaView · PolyForm Noncommercial 1.0.0`
- **B) Canary-Marker**: Demo-VIN-Prefix von `DEMO` → `DEMOKRSC` — bei einem GitHub-Code-Search nach `DEMOKRSC` findest du jeden Fork. (Heimlich, schwer zu entfernen ohne Source-Refactoring.)
- **D) Brand-Footer** in `AppFooter.vue`: „Powered by [TeslaView](github.com/KnevS/Tesla-Carview) · © Sven Krische · PolyForm Noncommercial" — auf jeder Seite sichtbar.
- **F) Prior-Art-Disclosure** in README.md + README.en.md: alle technischen Verfahren werden explizit zum Commit-Datum als „prior art" deklariert. Verhindert spätere Patent-Anmeldungen durch Dritte auf dieselben Verfahren.

Datenschutz-Garantie: Drittinstallationen senden **nichts** an irgendwen. Marker werden nur sichtbar wenn DU aktiv auf GitHub nach `DEMOKRSC`, dem Footer-Text oder einem Source-Snippet suchst.

### Backend

- `owntracks_devices.bluetooth_first_seen_at` Spalte + Auto-Migration in `runMasterMigrations`
- `/qr.png` Endpoint unterstützt jetzt `?text=`-Parameter für freie URLs (neben dem OwnTracks-Deep-Link)
- Webhook-Filter-Logik: Bluetooth-Validierung greift erst nach erstem `in-vehicle/start` (statt wie bisher nach Setzen des Pairing-Names)

### Frontend

- `MyTracking.vue` Bluetooth-Sektion komplett neu: 2 große URL-Boxen mit Copy-Button + QR-Code je URL, 5-Schritt-iOS-Anleitung, Live-Status-Badge
- 13 neue i18n-Keys × 6 Sprachen (Setup-Anleitung)

### Doku

- README + README.en um Prior-Art-Disclosure-Block
- Setup-Beschreibung im Frontend selbst (Schnell-Setup-Aufklapper)

---

## [v3.13.1] - 2026-06-08

### Geändert — Marketing & Basis-Repo Doku-Refresh

Die sieben neuen Highlights vom heutigen Sprint waren in CHANGELOG + Handbuch dokumentiert, aber im **Marketing-Bento** und in der **README-Feature-Tabelle** fehlten sie noch. Nachgezogen:

**README.md + README.en.md** — Feature-Tabelle erweitert um:
- Battery-Health-Companion (Phase 1 + 2 zusammengefasst)
- App-Hub (v3.9.0)
- In der Nähe (v3.13.0)
- Ladeorte mit Auto-Limit (v3.12.0)
- OwnTracks-Validation (v3.11.0)
- Adresse vor Koordinaten (v3.10.0)
- Auto-Geocoding (v3.8.0)

**Marketing-Site teslaview-web** — neue Bento-Cards:
- bento8 umgebaut: "Energie & Klima" → "Battery-Health-Companion"
- bento9: 🚀 App-Hub
- bento10: 📍 In der Nähe (POIs & Geocaches)
- bento11: 🏠 Ladeorte mit Auto-Ladelimit
- bento12: 🔵 OwnTracks-Validation
- Stat-Zahl 50+ → 60+ Features

**Wiki (.github/wiki + Wiki-Repo)** — Features-Page (DE+EN) um die fünf neuen Sektionen erweitert: App-Hub, Nearby, Charging-Locations + Auto-Limit, OwnTracks-Validation, Adresse-First + Auto-Geocoding.

---

## [v3.13.0] - 2026-06-08

### Hinzugefügt — Phase 4: In der Nähe (POIs + Geocaches)

Neue View `/nearby` mit Points-of-Interest im Umfeld deines Autos, deiner aktiven Lade-Session oder des letzten Trip-Endpunkts. Sinnvoll bei Schnelllade-Stopps — „wo ist die nächste Toilette / das Café / der Spielplatz?".

**Kategorien:** Café · Restaurant · Fast Food · Bäckerei · Supermarkt · WC · Trinkwasser · Spielplatz · Park · Picknick · Aussichtspunkt · Geldautomat · Apotheke · **Geocaches**.

**Datenquelle**: OpenStreetMap Overpass-API (kostenlos, no-account, no-API-key). Server-seitiger Call, lokale Persistenz in `poi_cache` für 24 h. Datensouverän, keine Cloud-Drittpartei.

**Radius**: 500 m / 1.5 km / 3 km. Klick auf POI öffnet OpenStreetMap.

**Filter**: jede Kategorie als Toggle — z. B. nur Geocaches für eine Schatzsuche während des Ladens.

### Backend

- Neuer Service `backend/src/services/poiService.js` mit Overpass-Anbindung + Distance-Sort + Cache
- Schema `poi_cache` (lat_key, lon_key, radius_m, types_key) — Auto-Migration in `runTenantMigrations`
- Routes in `backend/src/routes/poi.js`:
  - `GET /api/poi/types` — verfügbare Typen
  - `GET /api/poi/nearby?lat&lon&radius&types`
  - `GET /api/poi/nearby/charging/:sessionId` — POIs an einer Lade-Session
- 15 Overpass-Filter (amenity/shop/leisure/tourism)
- User-Agent gemäß Overpass-ToS, Timeout 15s, Fail-soft (alter Cache als Fallback)

### Frontend

- Neue Komponente `NearbyPOIs.vue` (wiederverwendbar)
- Neue View `Nearby.vue` mit Source-Picker (Fahrzeug / aktive Lade-Session / letzter Trip-End)
- Nav-Eintrag „📍 In der Nähe" in der Planung-Gruppe
- Touch-optimiertes Tile-Layout, Filter-Toggles pro Kategorie

### Doku

- Handbuch-Sektion `{#nearby}` in allen 6 Sprachen
- 25 neue i18n-Keys × 6 Sprachen (POI-Typen, Sources, Headings)
- Nav-Label + Tooltip 6-sprachig

### Datenkonzept

Overpass-Calls laufen server-seitig, das Frontend sieht nur die aggregierten POI-Listen. Cache-TTL 24 h ist großzügig — POI-Daten ändern sich selten. Pro Position max. 1 Overpass-Call/Tag.

---

## [v3.12.0] - 2026-06-08

### Hinzugefügt — Location-Aktionen: automatisches Ladelimit bei Ankunft

Pro Ladeort (in `charging_locations`) lässt sich jetzt ein **default_charge_limit** in % konfigurieren. Wenn dein Tesla via OwnTracks-Trip-Ende innerhalb des Standort-Radius eintrifft, setzt TeslaView das Limit automatisch:

- **Mit Fleet API aktiv**: TeslaView sendet sofort den `set_charge_limit`-Befehl an das Auto → Bestätigungs-Push „Ladelimit X % gesetzt".
- **Ohne Fleet API**: Push-Notification „Limit X % manuell setzen" mit Deep-Link auf den Charging-View.
- **Manueller Trigger**: „🔋 Jetzt setzen"-Button auf jedem Ladeort.

### Hinzugefügt — Frontend-View für Ladeorte (`/charging-locations`)

Bisher konnten Ladeorte nur via API gepflegt werden — keine UI. Jetzt:

- **Tabellen-Ansicht** mit allen Ladeorten (Name, Adresse, GPS, Radius, Tarif, Limit)
- **Edit-Inline-Form** pro Ort
- **Anlage-Form** für neue Orte
- **Nav-Eintrag** „🏠 Ladeorte" in der Planung-Gruppe

### Backend

Neuer Service `backend/src/services/locationActions.js`:
- `applyLocationActionsOnArrival(db, tenantId, vehicleId, lat, lon)` — Haversine-Match gegen alle Ladeorte des Fahrzeugs, sendet Tesla-Befehl oder Push
- Wird vom OwnTracks-Webhook beim Trip-Close fire-and-forget aufgerufen

Routes erweitert in `backend/src/routes/charging-locations.js`:
- `POST /charging-locations/:id/apply-charge-limit` — manueller Trigger

Schema-Migration in `runTenantMigrations`: `charging_locations.default_charge_limit INTEGER` wird automatisch angelegt.

### Doku

- Handbuch-Sektion `{#charging-locations}` in allen 6 Sprachen um Charge-Limit-Block erweitert
- 30 neue i18n-Keys × 6 Sprachen
- Nav-Label „Ladeorte" + Tooltip 6-sprachig

### Datenkonzept

Match-Logik komplett lokal. Tesla-API-Call nur wenn Fleet API aktiv, sonst Fallback auf Push. Keine externen Dienste.

---

## [v3.11.0] - 2026-06-08

### Hinzugefügt — OwnTracks-Validation (3 Schutzlinien)

**Problem das wir lösen**: OwnTracks pushed GPS-Daten vom Smartphone an TeslaView. Bei Fahrten mit Fremdauto oder als Beifahrer würden falsche Trips als Tesla-Fahrten erscheinen. Bei mehreren Personen mit OwnTracks im selben Tesla gäbe es Doppelerfassung.

Drei kombinierte Schutzlinien:

**A) Bluetooth-Validierung (automatisch, empfohlen)**
- iOS-Kurzbefehl meldet via POST `/api/owntracks/in-vehicle/start|end/:token`, wann das Phone mit dem Tesla-Bluetooth verbunden ist
- TeslaView verwirft jede OwnTracks-Position außerhalb dieser Phase
- Opt-In: nur aktiv wenn `bluetooth_pairing_name` im Device gesetzt ist

**B) Trip-Lock (automatisch)**
- Erstes OwnTracks-Device das losfährt, beansprucht den Trip pro Fahrzeug
- Andere Devices werden für die Trip-Dauer ignoriert
- Auto-Release nach 15 min Inaktivität
- Spalten `vehicles.active_trip_owntracks_device_id` + `active_trip_locked_until`

**C) Manueller Pause-Toggle (Notbremse)**
- ⏸-Knopf in `/my-tracking` pro Device
- Persistiert in `owntracks_devices.active_paused`
- Endpoints `POST /devices/:id/pause|resume`

### Backend

- Neue Spalten in `owntracks_devices` (master.db): `bluetooth_pairing_name`, `in_vehicle`, `in_vehicle_since`, `active_paused`
- Neue Spalten in `vehicles` (Tenant-DB): `active_trip_owntracks_device_id`, `active_trip_locked_until`
- Migrations in `runMasterMigrations` + `runTenantMigrations` — bestehende Datenbanken bekommen die Felder automatisch
- `POST /api/owntracks/in-vehicle/start|end/:token` (Token-Auth für iOS-Shortcut)
- `POST /api/owntracks/devices/:id/pause|resume` (Cookie-Auth)
- `PATCH /api/owntracks/devices/:id/bluetooth` (für Bluetooth-Pairing-Name)
- Webhook-Filter prüft alle drei Gates vor Trip-Aufzeichnung

### Frontend

- `MyTracking.vue`: Status-Indicator pro Device (🟢🟡🔵⏸), Pause-Toggle, Bluetooth-Setup-Aufklapper mit Schritt-für-Schritt-iOS-Shortcut-Anleitung inkl. einsetzbarer URLs

### Doku

- Handbuch-Sektion `{#owntracks-validation}` in allen 6 Sprachen mit ausführlicher iOS-Shortcut-Anleitung
- Wiki Features (DE/EN/FR/ES/TR/EL) — Kurz-Eintrag mit Verweis aufs Handbuch
- 24 neue i18n-Keys × 6 Sprachen

### Datenkonzept

Alles bleibt lokal — iOS-Shortcut spricht direkt mit deinem TeslaView-Backend. Kein externer Service.

---

## [v3.10.0] - 2026-06-08

### Geändert — Adresse vor Koordinaten (überall)

Wo immer ein Ort angezeigt wird, hat die **Adresse Vorrang** vor den GPS-Koordinaten. Erst wenn keine Adresse hinterlegt ist (oder das Geocoding-Backfill noch nicht durch war), erscheinen lat/lon als sauber formatierter Fallback (4 Dezimalstellen, ~11 m).

Konkret umgestellt:

- **Fahrtenliste** (`/trips`): Start → Ziel zeigen jetzt Adressen oder Koordinaten statt nur „Start" / „Ziel"
- **Fahrtdetail** (`/trips/:id`): einheitlicher Fallback-String (i18n) statt Rohkoordinaten
- **Lade-Sessions** (`/charging`): location_name oder Koordinaten statt nur „Unbekannter Ort"
- **Fahrtenbuch** (`/fahrtenbuch`): `coordStr`-Helper jetzt über zentralen `formatCoords`

Neuer Helper `frontend/src/lib/location.js`:
- `formatLocation({ address, lat, lon, fallback })` — Adresse first, Koordinaten zweitrangig
- `formatCoords(lat, lon)` — 4-Dezimalstellen-Format
- `coordTooltip(lat, lon)` — als Hover-Tooltip wenn Adresse angezeigt wird
- `hasAddress(address)` — Predicate

### Hinzugefügt

- `tripDetail.noData` i18n-Key in 6 Sprachen (zentralisiert ehemals hartkodiertes „— keine Daten —")
- Handbuch-Notiz in 6 Sprachen, an die `{#auto-geocode}`-Sektion angehängt

### Vorbereitung

Diese Konsolidierung ist die Foundation für **v3.11.0** (Location-basierte Aktionen wie Charge-Limit pro Standort).

---

## [v3.9.1] - 2026-06-08

> Hinweis: der erste Deploy-Lauf scheiterte am Backend-Container-Stop-Race; ein Re-Trigger via Empty-Commit hat das aufgelöst.

### Behoben

- **Signal aus App-Hub-Katalog entfernt**: Signal hat keine Web-App, `signal.org` ist nur die Marketing-Seite — im Tesla-Browser nutzlos. Eintrag wurde komplett aus dem Katalog gestrichen.
- **Admin-Link führte ins Leere**: Der Link „Apps verwalten (Admin)" in `/launcher` zeigte auf `/admin?tab=launcher`, eine Route die es nicht gab. Jetzt:
  - Neue View `LauncherAdmin.vue` unter `/admin/launcher`
  - AdminHub-Karte „🚀 App-Hub" hinzugefügt
  - Toggle-Buttons pro App (Aktiv/Aus), schreibt direkt gegen die bestehenden `/api/launcher/admin/*`-Endpoints
  - 18 neue i18n-Keys × 6 Sprachen für `launcherAdmin.*`

---

## [v3.9.0] - 2026-06-08

### Hinzugefügt — App-Hub (`/launcher`)

Neue View mit **kuratiertem Katalog von Web-Apps**, die im Tesla-Browser laufen und die Tesla nativ NICHT anbietet:

- **Audio (ÖR)**: ARD Audiothek, Deutschlandfunk Live
- **EV-Welt**: GoingElectric, electrive, OpenChargeMap, A Better Routeplanner
- **Messaging**: Telegram Web, Signal
- **Wissen**: Wikipedia

Aufnahme-Kriterien strikt: kostenfrei, sicher (HTTPS), keine zwingende App-Store-Installation, datenschutzfreundlich, **kein Tesla-Native-Duplikat** — Spotify, Apple Music, Spiele, Karten und Streaming-Dienste sind bewusst nicht enthalten, weil Tesla das schon liefert.

### Backend

- Neuer Service `launcherCatalog.js` mit statischem Katalog + Tenant-Whitelist via `tenant_settings['launcher.disabled_slugs']`
- Routes:
  - `GET  /api/launcher/apps` — gefilterter Katalog für den Tenant
  - `GET  /api/launcher/admin` — voller Katalog mit `enabled`-Flag (Admin-only)
  - `POST /api/launcher/admin/disable/:slug` — App ausblenden
  - `POST /api/launcher/admin/enable/:slug` — App wieder einblenden
- Beide Mutations schreiben Audit-Log

### Frontend

- Neue `Launcher.vue` mit Touch-optimiertem Tile-Grid (Tesla-Browser-friendly: große Buttons, dark mode, kein Bluetooth/Mikrofon nötig)
- Category-Filter (Audio/EV/Messaging/Wissen)
- Nav-Eintrag „App-Hub" 🚀 in der Planung-Gruppe
- Hinweis-Sektion: erklärt warum Spotify/Apple Music/Spiele bewusst fehlen (Tesla-Native)

### Doku

- Sektion `{#app-hub}` in allen 6 Sprachen
- 33 neue i18n-Keys × 6 Sprachen (App-Labels, Notes, Kategorien, Hilfetexte)
- Nav-Label + Tooltip 6-sprachig

### Datenkonzept

Apps öffnen in neuem Tab — kein Proxy, kein TeslaView-Backend-Traffic. Sven's Audio läuft wie immer via Bluetooth ins Tesla-Audio (kein Software-Eingriff nötig).

---

## [v3.8.0] - 2026-06-08

### Hinzugefügt — Automatische Adress-Auflösung aus GPS

Trips und Lade-Sessions, die GPS-Koordinaten aber keinen Adress-Text haben, werden ab sofort automatisch via Reverse-Geocoding aufgelöst:

- **Live-Hooks**: 
  - OwnTracks-Trip-Close → `start_address` + `end_address` werden im Hintergrund gefüllt
  - Charging-Session-Insert → `location_name` wird gefüllt wenn leer
- **Nightly-Backfill** im `nightlyMaintenance`-Lauf: max. 60 Lookups pro Tenant
- **Admin-Sofort-Lauf**: `POST /api/system/geocode-backfill` (Admin-only), z.B. zum Initial-Backfill aller Altdaten

**Datenquelle**: Nominatim (OpenStreetMap Foundation, EU) — kostenlos, kein Account, kein API-Key, einhaltend des 1-req/s-Rate-Limits.

**Persistenter Cache**: neue Tabelle `geocode_cache` speichert jeden Lookup auf 4 Dezimalstellen (~11 m) gerundet. Weitere Trips/Sessions am selben Ort treffen den Cache — keine zweite externe Anfrage. Datensouverän, alles in der Tenant-SQLite.

### Geändert

- Schema-Migration für bestehende Tenants: `geocode_cache`-Tabelle wird automatisch in `runTenantMigrations` angelegt.
- Nightly-Maintenance-Report enthält jetzt `tasks.geocode` mit Lookup-/Update-Zahlen pro Tenant.

---

## [v3.7.0] - 2026-06-07

### Hinzugefügt — Companion Phase 2: Persistierte Anomalien + Vorklim-Empfehlung

Zwei neue Sektionen auf `/battery`, alles aus vorhandenen Daten + einem einzigen externen Wetter-Lookup:

- **Companion-Alerts** — persistierte Anomalien (`battery_anomalies`-Tabelle). Detection-Engine (`backend/src/services/companionEngine.js`) läuft nightly (eingehängt in `nightlyMaintenance`) und alle 6 Stunden (`companionScheduler.js`). Jede neue Anomalie wird **1× pro Vorfall** via Web Push + Telegram gemeldet. UI hat Aktionen „✓ Als gesehen markieren" und „✕ Verwerfen". Anomalietypen: SOC-Sprung, Range-Sprung, Phantom-Drain-Spike, Effizienz-Ausreißer. Dedup über UNIQUE(vehicle_id, hash).
- **Vorklimatisierungs-Empfehlung** — `precondition_suggestions`-Tabelle. Aus Open-Meteo-Forecast + den häufigsten Abfahrtszeit-Buckets der letzten 30 Tage. Push wenn morgen <5 °C oder >30 °C erwartet wird. UNIQUE(vehicle_id, for_date) verhindert Mehrfach-Vorschläge.

### Backend

Neue Endpoints in `backend/src/routes/battery.js`:
- `GET  /battery/anomalies-persisted` (mit Status-Filter)
- `POST /battery/anomalies-persisted/:id/seen`
- `POST /battery/anomalies-persisted/:id/dismiss`
- `GET  /battery/precondition-suggestions`
- `POST /battery/precondition-suggestions/:id/dismiss`

Neue Services:
- `companionEngine.js` — Detection-Logik + Persistenz + Push-Dispatch
- `companionScheduler.js` — 6h-Cycle für Anomalien (ohne Wetter-Calls)

Migrations: `battery_anomalies` + `precondition_suggestions` werden automatisch in bestehende Tenant-DBs eingepflegt (siehe `runTenantMigrations`).

### Frontend

`Battery.vue` um 2 SortableSections erweitert (`companionAlerts`, `precondition`). Action-Buttons mit Tooltip. `usePageLayout` hängt sie an bestehende Layouts.

### Doku

- Handbuch um Sektion `{#companion-phase-2}` in allen 6 Sprachen (DE/EN/FR/ES/TR/EL)
- Wiki Features-Seite (DE/EN/FR/ES/TR/EL) erweitert: Phase-1+2-Übersicht
- 14 neue i18n-Keys × 6 Sprachen
- i18n-Hygiene: `routes.chargeToTip` aus EN/FR/ES/TR/EL entfernt (orphan)

### Datenkonzept

Alle Companion-Berechnungen lokal in der Tenant-SQLite. **Einziger externer Call**: Open-Meteo-Forecast (nur lat/lon, kein Account, kein API-Key). Datensouverän bleibt sicher.

---

## [v3.6.2] - 2026-06-07

### Behoben

- **OwnTracks-Device-Anlage über „Mein GPS" funktionierte für Admins nicht**: Backend forderte explizit `user_id` im Request, das Frontend `MyTracking.vue` sendet diese aber nicht (es ist Self-Service — der eingeloggte User legt für sich selbst an). Fehlermeldung „✗ vehicle_id, user_id, label erforderlich". **Fix:** Wenn ein Admin keine `user_id` mitschickt, gilt sein eigener User als Fallback. Mit expliziter `user_id` (AdminSetupWizard) bleibt das Verhalten unverändert.

---

## [v3.6.1] - 2026-06-07

### Korrigiert — Doku: Fleet-API-Kosten-Aussage

Bisher stand in Handbuch und Marketing-Site `~10 €/Monat` als Fleet-API-Kosten — das war die alte Worst-Case-Schätzung und hat viele Nutzer abgeschreckt. **Tatsächlich:** Tesla gewährt **$10 Freikontingent pro Account und Monat** (Stand 2026), das einen typischen Privat-Use-Case (1 Auto + Streaming-Telemetry + alltägliche Commands) **vollständig abdeckt → 0 €/Monat**.

Klargestellt in:
- Tabelle der drei Datenquellen (alle 6 Handbücher)
- API-Kosten-Sektion mit echten Tesla-Preisen: Streaming 150.000 Signale = $1, Commands 1.000 = $1, Polling 500 Requests = $1, Wake-Ups 50 = $1
- Streaming-Telemetry kostet ~$0,0067/h, Polling ~$0,12/h — Streaming bevorzugen wird begründbar
- Marketing-Site `api_fleet_p` und `api_fleet_caveat` (DE+EN) komplett neu formuliert
- Marketing-Site `index.html`-Defaults synchron

Quelle: [Tesla Developer — Billing and Limits](https://developer.tesla.com/docs/fleet-api/billing-and-limits).

---

## [v3.6.0] - 2026-06-07

### Hinzugefügt — Companion Phase 1: Battery-Health-Dashboard

Vier neue Sektionen auf `/battery`, **rein statistisch**, ohne KI, ohne Cloud — alles aus den eigenen Daten:

- **Ladekurve** — Aggregat über SOC-Bänder (0-20 %, 20-50 %, 50-80 %, 80-100 %) + Scatter-Plot kW vs Start-SOC. Macht Tapering oberhalb 80 % sichtbar und enttarnt BMS-Auffälligkeiten in der mittleren Zone.
- **Effizienz vs. Außentemperatur** — kWh/100 km in 5-°C-Buckets aus den Trip-Daten. Der Winter-Mehrverbrauch ist endlich greifbar.
- **Phantom-Drain** — SOC-Verlust pro Stunde im Stillstand, sauber von Trip- und Lade-Intervallen befreit. Median, Mittel und Top-10-Ereignisse als Tabelle.
- **Anomalien** — SOC-Sprünge ≥10 % ohne Trip/Charge, Range-Sprünge ≥30 km, Effizienz-Ausreißer (>35 oder <7 kWh/100km).

### Backend

Neue Endpoints in `backend/src/routes/battery.js`:
- `GET /battery/charging-curve` — Sessions + Band-Aggregat
- `GET /battery/efficiency-by-temp` — Temperatur-Buckets
- `GET /battery/phantom-drain` — Stillstands-Events mit Median/Avg
- `GET /battery/anomalies` — Outlier nach Typ
- `GET /battery/health-summary` — Daten-Volumen + Kern-KPIs

Alle robust gegen leere/teildaten, alle pro Vehicle filterbar.

### Frontend

`Battery.vue` um 4 SortableSections erweitert. `usePageLayout` hängt die neuen Sections automatisch an bestehende User-Layouts an. Charts: Line (bestehend), Scatter (Ladekurve), Bar (Temp-Effizienz). Tooltips + Info-Texte auf allen neuen KPIs (Usability-Pflicht).

### Doku

- Handbuch um Sektion `{#battery-health}` in allen 6 Sprachen (DE/EN/FR/ES/TR/EL)
- Bullet-Update im Überblick aller Handbücher
- 33 neue i18n-Keys × 6 Sprachen

### Datenkonzept

Quellen: `battery_snapshots`, `trips`, `charging_sessions` — alles aus eigener SQLite. Kein externer Aufruf, keine Cloud, kein Modell. Vollkommen datensouverän.

### Roadmap

- **Phase 2** (geplant): Push-Notifications bei Anomalien, Vorklimatisierungs-Empfehlungen
- **Phase 3** (geplant): tiefer Companion-Chat über Ollama — bleibt lokal

---

## [v3.5.8] - 2026-06-07

### Geändert

- **i18n-Vollständigkeit in 6 Sprachen erreicht**: Bisher fehlten in FR/ES/TR/EL exakt 99 Sub-Keys gegenüber DE (in den Bereichen `adminSetup.oauth.*`, `adminSetup.owntracks.*`, `adminSetup.external.*` für Ollama, `adminSetup.vehicles.*` für manuelle Anlage, `adminSetup.virtualKey.ownerSkipBody`, `adminSetup.telemetry.ownerSkipBody`, `adminSetup.done.ownerSkipBanner`, `wizard.sOauth.*`, `telemetry.refresh*`, `common.copy/optional`). Diese fielen via `fallbackLocale='de'` auf deutschen Text zurück — funktional OK, aber Hygiene-Schramme. Jetzt: vollständig übersetzt in FR, ES, TR, EL. **Alle 6 Sprachen sind nun 100 % parallel zur deutschen Referenz** (1991 Keys, 0 fehlend).

---

## [v3.5.7] - 2026-06-06

### Hinzugefügt

- **In-App-Handbuch in 6 Sprachen aktualisiert**: Neue Sektion „⚠️ Tesla-API-Anbindung Stand 2026" mit fünf Unter-Abschnitten (`#tesla-api-2026`, `#owntracks-setup`, `#manual-vehicle`, `#tco-cockpit`, `#ai-provider`, `#my-gps`). Erklärt die Owner-API-Schließung, vergleicht die drei Datenquellen (Fleet API / OwnTracks / Manuell) tabellarisch, beschreibt Step-by-Step die OwnTracks-Einrichtung via QR-Code und nennt klar was wo wann läuft. Vollständige Übersetzungen in DE, EN, FR, ES, TR, EL (alle 6 in-app-Sprachen). Eingefügt nach „Sortierreihenfolge", vor „Voraussetzungen" — damit neue Selbsthoster die Information früh im Handbuch finden.

---

## [v3.5.6] - 2026-06-06

### Geändert

- **i18n-Hygiene: drei neue Top-Level-Blöcke in alle Sprachen**: `myTracking` (Smartphone-GPS-Self-Service-Page), `tco` (TCO-Cockpit) und `notices` (System-Update-Banner) wurden bisher nur in DE+EN gepflegt — die anderen vier Sprachen (FR, ES, TR, EL) fielen via `fallbackLocale: 'de'` automatisch auf den deutschen Text zurück. Jetzt: vollständige Übersetzungen für FR + ES + TR + EL. Drei Sprachen mit ~30 Strings pro Block × 4 Sprachen = 360 neue i18n-Strings.
- **Handbook-Update (`handbook.*.md` in allen 6 Sprachen) noch ausstehend**: OwnTracks, Owner-API-Status, TCO-Cockpit und Ollama-Mode werden im in-App-Handbook noch nicht beschrieben — bewusst als separate Aufgabe geparkt weil Markdown-Übersetzungen in 6 Sprachen ein eigener Sweep ist.

---

## [v3.5.5] - 2026-06-06

### Behoben

- **Wizard-Schritte 5 + 6 (Virtual Key, Telemetry) im Owner-Mode ehrlich**: Bisher zeigten beide Schritte im Owner-API-Modus entweder „Lade…" oder eine leere Setup-Form — beides nutzlos, weil ohne Fleet API ja gar nichts aktivierbar ist. Jetzt: bei Owner-Mode wird der Step-Content durch eine ehrliche Erklärungs-Box ersetzt („Virtual Key/Telemetry sind Teil der Fleet API — im Owner-Modus nicht aktivierbar — überspringen oder nach Fleet-API-Approval Modus umschalten"). Done-Banner oben sagt nicht mehr „eingerichtet" sondern „benötigt Tesla Fleet API — überspringbar". Telemetry-Step bekommt im Backend `wizard-prefill` jetzt auch `done: true` im Owner-Mode (analog zu virtualkey).

### Hinzugefügt

- **System-Notices: One-Shot-Banner für Update-Hinweise**: Neuer Mechanismus für „seit deinem letzten Update hat sich was Wichtiges geändert"-Benachrichtigungen. Bei jedem Login werden noch nicht dismissed Notices als ein-/ausklappbare Banner direkt unter der NavBar angezeigt. Default-Notice ab dieser Version: **tesla_api_2026** — erklärt was die Owner-API-Schließung bedeutet, nennt OwnTracks + manuelle Anlage als Auswege, verlinkt auf den Wizard.
  - Backend: hartkodierte `NOTICES`-Liste in `routes/notices.js`, persistierte Dismissal pro Tenant via `tenant_settings.notices.<id>.dismissed_at`. Admin-Klick auf „Verstanden" macht Notice für den ganzen Tenant unsichtbar. Nicht-Admin-Nutzer sehen den Notice aber können nicht dismissen.
  - Frontend: neue Komponente `NoticesBanner.vue` direkt nach `DemoBanner` in `App.vue` → auf JEDER Route sichtbar wenn pending Notice existiert. Init-State expanded (User soll den Inhalt sofort sehen). Severity-Stufen (info/warn/critical) mit unterschiedlichen Farben.
  - Erweiterbarkeit: weitere Notices durch Hinzufügen eines Eintrags in `NOTICES`-Array — keine UI-Änderung nötig.

---

## [v3.5.4] - 2026-06-06

### Behoben

- **Wizard Schritt 5 „Virtual Key" hing in „Lade…"**: Beide Wizard-Komponenten (AdminSetupWizard, SettingsWizard) riefen `GET /api/telemetry/status` und `POST /api/telemetry/configure/:vin` — Backend-Mount für diese Routen ist aber `/api/fleet/telemetry/...` (telemetryConfigRoutes wird unter `/api/fleet` registriert, nicht unter `/api/telemetry`). Andere Views (Settings.vue, AdminSettings.vue) riefen bereits den korrekten Pfad — die Wizards wurden bei der Pfad-Migration übersehen. Frontend-Aufrufe in beiden Wizards auf `/fleet/telemetry/...` korrigiert. Folgen: „Lade…"-Hänger weg, Schritt 5 zeigt korrekt Virtual-Key-Status und Telemetry-Setup-Button.

---

## [v3.5.3] - 2026-06-06

### Hinzugefügt

- **Manuelle Fahrzeug-Anlage ohne Tesla-API**: Der bisherige Wizard-Schritt „Fahrzeuge" rief ausschließlich `POST /api/vehicles/sync` auf, was eine funktionierende Tesla-Verbindung voraussetzte. Ohne Fleet-API-Approval blieb der Wizard hier hängen. Ab v3.5.3 stehen im Step zwei gleichberechtigte Wege nebeneinander: „☁ Tesla-Sync (Cloud)" wie bisher UND „✍ Manuell anlegen" mit Form für Bezeichnung, Kennzeichen, VIN (optional, sonst synthetisch), Modell, Initial-Kilometerstand.
  - Neuer Endpoint `POST /api/vehicles/manual` (Admin oder `can_add_vehicles`): legt eine vehicle-Row mit `tesla_id="manual-<uuid>"` und ggf. synthetischer VIN `MANUAL<...>` an. Trägt den anlegenden User direkt als Fahrer in `vehicle_users` ein, damit das neue Fahrzeug sofort in `/vehicles` für ihn sichtbar ist und er ein OwnTracks-Device darauf registrieren kann.
  - Initial-Kilometerstand wird sowohl in `vehicles.initial_odometer_km` (für TCO-Berechnung) als auch in `vehicles.odometer_km` (für die Anzeige) gesetzt — damit Odometer-Werte ab Tag 1 sinnvoll sind.
  - Wizard-Intro-Banner erklärt offen: Tesla-Sync braucht Approval, manuell geht sofort. Bestehende Fahrzeuge zeigen jetzt einen „· manuell"-Indikator falls per Synthetic-ID angelegt.

---

## [v3.5.2] - 2026-06-06

### Hinzugefügt

- **OwnTracks-Self-Service für jeden Fahrer**: Bisher konnten nur Admins Geräte anlegen. Ab jetzt hat jeder eingeloggte Benutzer eine eigene Seite `/my-tracking` → „Mein GPS" in der Navigation, dort kann er für sein eigenes Smartphone ein Gerät anlegen und sieht den QR-Code zum Direkt-Scan. Vehicle-Auswahl ist auf Fahrzeuge gefiltert, die ihm in `vehicle_users` zugewiesen sind — er kann GPS nicht versehentlich auf ein fremdes Auto pushen. Bestehende Admin-Funktionalität im Wizard bleibt unverändert (Admin kann weiterhin für andere Fahrer Geräte vorbereiten und ihnen den QR-Code geben).
  - Backend-Berechtigungsmodell: `GET /api/owntracks/devices` zeigt für Fahrer nur eigene, für Admin alle. `POST /devices` forced bei Fahrer `user_id = req.user.sub` und prüft `vehicle_users`-Zuweisung — Admin kann frei wählen. `PATCH/DELETE` analog mit Owner-Check.
  - Neuer Endpoint `GET /api/owntracks/devices/:id/token` ermöglicht es Admin und Fahrer, den Token (und damit den QR-Code) eines existierenden Geräts erneut abzurufen — nicht nur einmalig nach Create. Praktisch wenn Admin ein Gerät für einen Fahrer anlegt und ihm den QR später per Chat schickt, oder wenn ein Fahrer sein Handy verloren/getauscht hat.

---

## [v3.5.1] - 2026-06-06

### Hinzugefügt

- **OwnTracks-App-Setup per QR-Code**: Statt URL/DeviceID/TrackerID manuell in der App eintippen, scannt der Endnutzer einen QR-Code mit der nativen iPhone-Kamera. Workflow: Kamera-App → QR-Code → „In OwnTracks öffnen" → Konfiguration importieren bestätigen → fertig. Im Wizard nach Device-Anlage wird der QR direkt angezeigt (420×420 px), darunter eingeklappt der manuelle Fallback (Webhook-URL + .otrc-Download).
  - Neue Routes (Token-basiert, kein JWT — Token in URL ist die Auth wie beim Webhook):
    - `GET /api/owntracks/config.otrc?token=<device_token>` — liefert die `_type: configuration`-JSON für die OwnTracks-App
    - `GET /api/owntracks/qr.png?token=<device_token>` — PNG mit `owntracks:///config?url=…`-Deep-Link, scannbar mit iOS/Android-Kamera
  - Konfiguration wird mit Hardware-tauglichen Defaults vorbelegt: `mode: 3` (HTTP), `monitoring: 1` (significant changes — akku-schonend), `locatorDisplacement: 200` (alle 200 m ein Punkt), `ignoreInaccurateLocations: 100` (GPS-Spikes >100 m verwerfen), `pubExtendedData: true` (Speed/Heading mitsenden).

### Geändert

- **Telemetry-View „Noch keine Daten"-Banner ist jetzt ehrlich**: Vorher zeigte die Telemetry-Seite "Telemetry läuft erst wenn der Poller das erste Mal vom Tesla antwortet bekommt" — was im Owner-API-Modus seit Tesla's 2026-Sperre eine falsche Hoffnung war (es kommt eben nie eine Antwort). Neuer Banner für Owner-Mode-Instanzen: erklärt die Tesla-Änderung, benennt beide Auswege (OwnTracks sofort verfügbar, Fleet API langfristig), verlinkt direkt auf den Einrichtungs-Assistenten und developer.tesla.com.

- **README mit Tesla-API-Status-Sektion**: Neuer Block ganz oben (DE+EN) erklärt offen den 2026er-Stand: Owner API tot, Fleet API einziger offizieller Weg (Wartezeit + Kosten), OwnTracks als kostenlose Sofort-Alternative für Fahrtenbuch-Use-Case. Tabelle mit allen Anbindungs-Optionen + was sie liefern. Keine falschen Erwartungen mehr für neue Selbsthoster.

---

## [v3.5.0] - 2026-06-06

### Hinzugefügt — Major: Datensouveräner KI-Chat by Default

- **Ollama als gebündelter Service im Compose-Stack**: Jede TeslaView-Installation enthält ab v3.5.0 automatisch einen lokalen LLM-Runtime — der KI-Chat funktioniert vollständig offline, Daten verlassen die eigene Instanz NIE. Kein externes Cloud-Konto mehr nötig.
  - Neuer Service `ollama` (`ollama/ollama:latest`) in `docker-compose.prod.yml` + `docker-compose.yml`. Kein Host-Port-Mapping — nur Backend-intern via `tesla-net` erreichbar.
  - Persistentes Named Volume `ollama_models` (1–20 GB je nach gepulltem Modell).
  - Konservatives Memory-Limit **2 GB Default** (anpassbar via `OLLAMA_MEMORY_LIMIT` ENV), CPU 1.5 Cores (`OLLAMA_CPU_LIMIT`). Modelle werden nach 5 Min Idle entladen (`OLLAMA_KEEP_ALIVE=5m`) um RAM auf kleinen Hosts freizugeben.
  - Backend bekommt `OLLAMA_URL=http://ollama:11434` als ENV-Default — Wizard-tenant_setting `ai.ollama_url` hat Vorrang falls externe Ollama-Instanz gewünscht.
  - **Deaktivieren** auf Hosts mit zu wenig RAM (< 4 GB): `COMPOSE_PROFILES=lite docker compose up -d` — Service wird nicht gestartet, Stack bleibt schlank. Oder im Wizard `KI-Provider = Aus`.

- **Wizard-Integration: Modell-Installation mit einem Klick**: Im Schritt „Externe APIs" → Ollama-Card erscheint nach erfolgreichem Verbindungs-Test eine neue Sektion „Modell installieren". Admin wählt aus kuratierter Liste mit Hardware-Empfehlungen je Eintrag (RAM, Disk, Geschwindigkeit, Hardware-Klasse), klickt „⬇ Installieren", sieht **live Progress-Bar mit MB/MB + Prozent** während der Pull läuft. Pull ist SSE-gestreamt — funktioniert auch bei Multi-GB-Modellen über langsame Verbindungen (Timeout 1h).
  - Neue Routes: `GET /api/grok/ollama-recommended` (kuratierte Liste), `POST /api/grok/ollama-pull` (SSE-Pull mit Progress).
  - Kuratierte Modelle: `llama3.2:1b` (Pi 4 4 GB), `qwen2.5:1.5b` (Pi 4 8 GB), `qwen2.5:3b` (Pi 5/VPS — empfohlen), `phi3:3.8b`, `llama3:8b`, `qwen2.5:7b`.

- **README mit ehrlicher Hardware-Tabelle**: Neue Sektion „System-Voraussetzungen" mit minimaler/empfohlener Hardware UND einer separaten „KI-Modus-Hardware-Tabelle" für Ollama mit realistischen tok/s-Erwartungen je Hardware-Klasse (Pi 4/5, VPS, GPU). Klare Anleitung wie Ollama deaktiviert wird falls Hardware nicht reicht. DE+EN.

### Hintergrund

Bis v3.4.27 war der KI-Chat ausschließlich über xAI Grok möglich — Cloud, jede Frage geht an US-Server. Verletzt das Datensouveränitäts-Prinzip von TeslaView. Mit v3.5.0 läuft KI **standardmäßig lokal**, Cloud-Mode (Grok) bleibt als optionale Alternative für Power-User mit Performance-Anspruch verfügbar.

---

## [v3.4.27] - 2026-06-06

### Hinzugefügt

- **Ollama als KI-Provider — datensouveräne Alternative zu Grok**: Bisher lief der KI-Chat ausschließlich über xAI Grok (Cloud, jede Frage geht an US-Server). Ab dieser Version kann jeder Admin im Einrichtungs-Wizard zwischen drei Providern wählen:
  - 🏠 **Ollama** (lokal): LLM läuft auf eigener Hardware via [Ollama](https://ollama.com). Modell-Empfehlungen je Hardware: Pi 4 → `llama3.2:1b`, Pi 5 → `qwen2.5:3b`, VPS → `llama3:8b`. Daten verlassen die Instanz NIE. Kostenlos (außer Strom).
  - ☁ **Grok / xAI** (Cloud): wie bisher, Fragen gehen an api.x.ai, pro-Token bezahlt mit Tagesbudget-Wächter.
  - ⊝ **Aus**: KI-Chat komplett deaktiviert.
  - Neue Provider-Abstraktion `services/aiService.js` dispatched anhand `ai.provider` tenant-setting. `services/ollamaService.js` mirror't die `streamChat`-Signatur von `grokService.js`, sodass die Routen blind delegieren — Frontend-Chat funktioniert für alle Provider identisch.
  - Backward-Compat: Bestandsinstallationen mit `xai.api_key` konfiguriert bleiben automatisch auf Grok, bis Admin aktiv umschaltet (Migrations-Default ohne explizites Setting).
  - Neue Routes: `GET /api/grok/ai-config`, `PUT /api/grok/ai-config`, `GET /api/grok/ai-health`, `GET /api/grok/ollama-health`. Bestehende `/api/grok/*`-URLs unverändert.
  - Admin-Wizard-Schritt „Externe APIs" zeigt jetzt die KI-Provider-Wahl vor der Grok-API-Key-Karte mit 3-Karten-Auswahl, Ollama-URL/Modell-Inputs, Verbindungs-Test mit Live-Modell-Liste und Hardware-spezifischen Empfehlungen.
  - Neue tenant_settings: `ai.provider`, `ai.ollama_url` (Default `http://localhost:11434`), `ai.ollama_model` (Default `qwen2.5:3b`).
  - i18n DE+EN.

---

## [v3.4.26] - 2026-06-06

### Hinzugefügt

- **TeslaView Mesh — Phase 1: Foundation**: Erster Schritt einer föderierten, privacy-preserving Schwarm-Intelligenz-Infrastruktur zwischen selbsthostenden TeslaView-Instanzen. Phase 1 ist reine Infrastruktur ohne aktive Datenübertragung — User-sichtbare Schwarm-Features folgen in Phase 2.
  - Neue Tabelle `mesh_contributions` in master.db (instance_uuid, topic, dimensions_key, metrics_json, sample_count, contributed_at). Generisches Schema für mehrere Topics + Dimensionen — kein Bind an einen konkreten Datentyp.
  - Neue tenant_settings-Keys: `mesh.enabled`, `mesh.optin.<topic>`, `mesh.hub_url`, `mesh.instance_uuid`. Default überall OFF — keine implizite Datenübertragung.
  - Neue Admin-Routes unter `/api/mesh/`: `status`, `optin`, `hub-url`, `contributions` (Delete-Stub). Hub-Side-Routes (POST contributions, GET aggregates) folgen in Phase 2 zusammen mit dem ersten konkreten Topic (range_curve).
  - Datenschutz-Garantien im Schema-Kommentar dokumentiert: Min-Group-Size ≥ 5 beim Lesen, instance_uuid ohne Personenbezug, kein Standort, kein VIN, opt-in pro Topic, jederzeit löschbar.
  - **Prinzip: föderiert ≠ extern.** Hub-URL ist konfigurierbar; im typischen Betrieb läuft der Hub auf einer der eigenen TeslaView-Instanzen (P2P-fähig). Niemals geht ein Datum an kommerzielle Drittanbieter (OpenAI, Anthropic, Google, Tesla, ChargeMap…).

### Geändert

- **`EditorialStatusBar.vue` Kommentar-Cleanup**: Hinweis auf externe Design-Inspiration aus dem Code-Kommentar entfernt — TeslaView ist eigenständig und referenziert keine externen Projekte mehr im Quelltext.

---

## [v3.4.25] - 2026-06-06

### Hinzugefügt

- **TCO-Cockpit (Total Cost of Ownership)**: Neue Seite `/tco` zeigt pro Fahrzeug die echten Gesamtkosten und den ehrlichen €/km-Wert — anders als reine Verbrauchs- oder Lade-Statistiken bezieht das TCO-Cockpit *alle* Posten ein:
  - **Wertverlust** = Anschaffungspreis − (Verkaufspreis falls verkauft, sonst geschätzter Restwert über 8 Jahre lineare Abschreibung auf 25%)
  - **Versicherung & Steuer** = jährlicher Betrag × Jahre seit Kauf
  - **Strom** = Summe der `charging_sessions.cost` (kommt schon aus Heimladen-Abrechnung oder Monta-Sync)
  - **Wartung, Reifen, Reparaturen** = neue Tabelle `service_records` mit Einzelposten (Datum, Kategorie, Kosten, Werkstatt, Notizen, optional km-Stand)
  4 KPI-Karten (€/km, Gesamt, Wertverlust, Strom) + Kostenaufschlüsselung mit Anteilen + Service-Records-CRUD + Stammdaten-Form (Anschaffung, Verkauf, Versicherung, Steuer, Initial-Kilometer). Admin-only Schreiben, Lesen für alle eingeloggten Nutzer.
  - Neue Spalten an `vehicles`: `purchase_price_eur`, `purchase_date`, `sale_price_eur`, `sale_date`, `insurance_eur_year`, `tax_eur_year`, `initial_odometer_km` — alle nullable.
  - Neue Tabelle `service_records` mit Kategorien `service|tires|repair|inspection|tuv|accessories|other`.
  - Neue Routes unter `/api/tco/vehicles/:id` (+ `/service-records[/:rid]`).
  - Navigation: Eintrag „📊 TCO-Cockpit" zwischen Abrechnung und Export.
  - i18n in DE+EN.

### Behoben

- **Deploy-Skript: `Container ... Error when allocating new name: Conflict`**: Der bisherige `docker compose up -d --pull always backend frontend` scheiterte intermittierend daran, den laufenden Container vor dem Recreate zu stoppen — Docker meldete „cannot remove container: container is running" und legte einen Random-Prefix-Container an. Der Deploy meldete trotzdem `success`, aber das neue Image lief nie. Neue Sequenz: `pull → stop → rm → up` plus Auto-Cleanup für etwaige Random-Prefix-Container aus vorherigen Deploys. Downtime steigt um ~10 Sekunden (sauberer Stop vor Recreate), dafür kein zerschossener Deploy mehr.

---

## [v3.4.24] - 2026-06-06

### Hinzugefügt

- **OwnTracks-Integration (Smartphone-GPS als Fleet-API-Alternative)**: Da Tesla seit 2026 sowohl die Owner API gegenüber Fleet API mit HTTP 401 abriegelt als auch Vehicle-Endpoints auf owner-api.teslamotors.com mit HTTP 412 schließt, bleibt ohne Fleet-API-Approval kein Weg zu GPS-Daten aus dem Fahrzeug. OwnTracks (https://owntracks.org) ist eine Open-Source-iOS+Android-App, die Location direkt an einen eigenen Webhook pushed — kein Drittanbieter, kein Cloud-Konto. Implementierung:
  - Neue Tabelle `owntracks_devices` in master.db (analog zu telegram_links — pre-auth-Token-Lookup nötig). Felder: tenant_id, vehicle_id, user_id, device_token (32 Byte base64url), label, default_trip_type, is_active, current_trip_id, stationary_since, last_ping_at.
  - Webhook `POST /api/owntracks/webhook?token=<token>` (ohne JWT, Token in URL). Auto-Trip-State-Machine: Speed >5 km/h ohne offenen Trip → neuer Trip mit `source='owntracks'` und virtuellem Start-Odometer (vom letzten Trip oder vehicles.odometer_km). Speed >5 km/h mit offenem Trip → Punkt in trip_points anhängen, Stationär-Timer zurücksetzen. Speed ≤5 km/h länger als 5 Minuten → Trip schließen, Distanz via Haversine aus allen Punkten neu berechnen, end_odometer_km = start_odometer + distanz.
  - Admin-CRUD `GET/POST/PATCH/DELETE /api/owntracks/devices`. POST gibt einmalig den Token + die vollständige Webhook-URL zurück.
  - Neuer Wizard-Step „Smartphone-GPS (OwnTracks)" nach dem Vehicles-Step im Admin-Setup. Übersichtsliste mit Pause-/Resume-/Delete-Buttons, Form für neues Gerät (Bezeichnung, Fahrzeug, Fahrer, Standard-Fahrtart), klar erklärter Hinweis-Text was OwnTracks ist und warum es nötig ist.
  - i18n vollständig in DE+EN.

---

## [v3.4.23] - 2026-06-06

### Behoben

- **Owner-API-Wahrheit im UI**: Post-Deploy-Verifikation von v3.4.22 zeigte: Tesla stellt zwar Token mit `audience: <fleet-api-url>` korrekt aus (Refresh OK), aber die Fleet API lehnt diese Token mit `HTTP 401 "invalid bearer token"` ab. Die beiden API-Ökosysteme sind seit 2026 komplett getrennt — der Community-Workaround „ownerapi → Fleet API URL" funktioniert nicht mehr. Konsequenz im UI: das grüne „✅ Owner API verbunden — Verbindung aktiv" wurde durch ein ehrliches „⚠️ Owner API verbunden, aber Tesla blockiert Vehicle-Daten" mit Erklärungstext ersetzt. System-Health-Banner zeigt jetzt einen neuen Check `tesla_api_mode`, der den Zustand sichtbar macht.

### Hinzugefügt

- **Owner API Pause/Resume-Toggle**: Admin-Wizard und Settings-Wizard haben jetzt einen Knopf, um die Owner-API-Verbindung zu pausieren ohne die Tokens zu löschen. Hintergedanke: falls Tesla die Owner API später wieder für Vehicle-Daten öffnet — oder falls jemand parallel Fleet OAuth einrichtet — kann die gespeicherte Konfiguration mit einem Klick reaktiviert werden. Neue Endpoints: `POST /api/auth/tesla/owner-api/pause`, `POST /api/auth/tesla/owner-api/resume`. Neue tenant_setting: `tesla.owner_api_paused` (default `false`). Im pausierten Zustand wirft `getAccessToken()` einen `OWNER_API_PAUSED`-Fehler, damit Poller und API-Routen sauber abbrechen statt unsinnig Tesla zu kontaktieren.

---

## [v3.4.22] - 2026-06-05

### Behoben

- **Owner-API-Vehicle-Endpoints lieferten HTTP 412**: Tesla hat `owner-api.teslamotors.com` für Fahrzeug-Endpoints (`/api/1/vehicles`, `/vehicle_data`) abgeschaltet — Antwort ist „Endpoint is only available on fleetapi". Owner-Mode-Tokens (aus `client_id=ownerapi`) sind aber weiterhin gültig und werden von der Fleet-API akzeptiert. Fix: `getApiBase()` routet alle Vehicle-Calls jetzt unabhängig vom Auth-Modus auf die Fleet-API-URL (`fleet-api.prd.eu.vn.cloud.tesla.com`). Zusätzlich schicken `connectOwnerToken()`, `exchangeOwnerCode()` und der Owner-Mode-Pfad in `refreshTokens()` jetzt explizit `audience: <fleet-api-url>` beim Token-Exchange mit, damit Tesla den Token von Anfang an für die Fleet-API ausstellt. Bestehende Owner-Mode-Tokens funktionieren ab Deploy ohne Re-Connect — sie werden beim nächsten Refresh automatisch mit korrekter Audience neu ausgestellt.

---

## [v3.4.21] - 2026-06-05

### Sicherheit

- **Security-Dependency-Updates (#107)**: Nightly Security-Routine. 0 offene Dependabot-Alerts, 0 Vulnerabilities im `npm audit` (Frontend 292 + Backend 386 Pakete). Lock-file-only Updates (semver-Ranges unverändert): `marked` 18.0.4 → 18.0.5 (patch, Frontend), `@aws-sdk/client-s3` 3.1061.0 → 3.1062.0 (patch, Backend), `protobufjs` 8.5.0 → 8.6.0 (minor, Backend). Zurückgehalten zur manuellen Prüfung: `express` 4 → 5 (breaking), `geoip-lite` (Engine-Mismatch Node 24).

---

## [v3.4.20] - 2026-06-04

### Behoben

- **QR-Code-Login im Tesla-Display hing in einer "Code abgelaufen"-Schleife**: Beim Cross-Device-Pair-Flow (Tesla-Display generiert QR, eingeloggtes Phone scannt und bestätigt) lief eine Race-Condition: Nach der Passkey-Confirm hat das Phone-Frontend in `PairLogin.vue` zusätzlich einen `GET /api/pair/poll/{token}` ausgeführt — der "Self-Auth"-Block für den Same-Device-Flow. Das Phone bekam den JWT, der Backend-Endpoint setzte `used_at` als consumed-Marker. Der parallel pollende Tesla-Display sah daraufhin `used_at != null` und bekam `status: 'expired'` zurück → Frontend zeigt "abgelaufen", User generiert neuen QR-Code, Race repetiert. Fix: das Phone macht den Self-Auth-Poll nur noch wenn `authStore.accessToken` leer ist (= dieser Browser hat noch keinen Login). Bei einem bereits eingeloggten Phone überlassen wir den JWT-Claim dem urspr. pollenden Gerät. Same-Device-Flow (ein einziger Browser macht init+confirm+poll) bleibt unverändert funktional, da dort `accessToken` vor dem Confirm leer ist.

---

## [v3.4.19] - 2026-06-04

### Behoben

- **Installer scheiterte bei Fremd-Klonen**: `deploy/setup.sh` setzte hart auf `docker compose pull` aus `ghcr.io/knevs/tesla-carview/{backend,frontend}:main`. Die GHCR-Pakete sind aktuell mit Visibility=`private` veröffentlicht — ein Downloader ohne GitHub-OAuth-Token bekam HTTP 404 ("not found" aus Sicht eines anonymen Aufrufers) und der Container-Start brach ab. Zwei robuste Fallbacks:
  - **`docker-compose.prod.yml`**: backend und frontend bekommen zusätzlich zur `image:`-Referenz einen `build:`-Block mit `context: ./backend` bzw. `./frontend`. Wenn der Pull aus GHCR fehlschlägt, baut Docker aus dem geklonten Source.
  - **`deploy/setup.sh`**: Pull-Step ist jetzt fehlertolerant (`pull || echo …`), gefolgt von einem expliziten `docker compose build --pull`. So funktioniert die Installation auch ohne öffentliches GHCR.
  - Side-Effect: Bei einem Raspberry Pi 3 mit ARMv7 dauert die Erstinstallation jetzt 5–10 Min länger (Vite-Build + npm ci), x86_64/arm64-Maschinen mit GHCR-Visibility=public pullen weiterhin sekundenschnell.

---

## [v3.4.18] - 2026-06-04

### Wartung

- **Frontend- und Backend-Lockfiles auf aktuellen `main` synchronisiert** (PR #106): Patch-/Minor-Bumps aus der nightly Security-Routine. Frontend: `axios` 1.16.1 → 1.17.0, `dompurify` 3.4.7 → 3.4.8. Backend: `axios` 1.16.1 → 1.17.0, `@aws-sdk/client-s3` 3.1057.0 → 3.1061.0 plus Patch-Bumps der `@aws-sdk/*`-Sub-Pakete. `npm audit` clean vor und nach dem Update, kein Major-Bump, kein Code im `src/`-Tree berührt. Bewusst zurückgestellt für manuelles Review: `express` 4.22.2 → 5.x (Breaking-Changes) und `geoip-lite@2.0.2` (verlangt Node ≥ 24, Container läuft Node 22 — kosmetische Warnung, kein Build-Fehler).

---

## [v3.4.17] - 2026-06-03

### Behoben

- **Tooltips blieben im Tesla-Fahrzeug-Browser offen**: Die globale `v-tooltip`-Direktive (`frontend/src/directives/tooltip.js`) hat bisher per `mouseenter`/`mouseleave` ein- und ausgeblendet. Auf Touch-Geräten (Tesla-Center-Display ist Touch-only) feuert `mouseleave` nach einem Tap nicht zuverlässig — der Tooltip blieb dauerhaft sichtbar und überlagerte andere UI-Elemente. Umstellung auf `pointerType`-gestützte Pointer-Events:
  - **Maus/Stift** (`pointerType === 'mouse' | 'pen'`): unverändert — `pointerenter` zeigt, `pointerleave` blendet aus
  - **Touch** (`pointerType === 'touch'`): Tap auf das Owner-Element toggelt den Tooltip; ein zweiter Tap oder ein Tap ausserhalb schliesst ihn; zusätzlich Auto-Hide nach 4 Sekunden als Safety-Net
  - **Tastatur**: `focus`/`blur` unverändert
  - Document-`pointerdown`-Listener in der capture-Phase damit der Tooltip dismisst bevor andere Handler den Event verarbeiten

---

## [v3.4.16] - 2026-06-03

### Aktualisiert

- **Backend-Docker-Image `node:20-alpine` → `node:22-alpine`** (PR #105): Node 22 (Active LTS) liefert mehr Prebuilt-Binaries für musl arm64, wodurch `better-sqlite3@12` und `argon2@0.44` seltener auf den `node-gyp`-Fallback fallen, der unter QEMU arm64 mit SIGILL (exit 132) crasht. Vorher blockierte dieser Crash zwei aufeinanderfolgende Deploys auf `main` (CI-Run [26806992094](https://github.com/KnevS/Tesla-Carview/actions/runs/26806992094)). Produktion (amd64) war nie betroffen; die Änderung betrifft ausschließlich den arm64-Image-Build für Raspberry-Pi-4/5-Setups. Kommentar in `.github/workflows/ci.yml` aktualisiert, damit nachvollziehbar bleibt, warum `arm/v7` weiterhin ausgeschlossen ist und welche Bedingungen unter `arm64` noch zu SIGILLs führen können. Nebeneffekt: Die `geoip-lite@2.0.2`-`EBADENGINE`-Warnung (verlangt Node ≥ 24, war reine Advisory) entfällt unter Node 22 ebenfalls nicht — bleibt also kosmetisch, hat aber keinen Einfluss auf Builds.

### Wartung

- **Frontend-Lockfile auf aktuellen `main` synchronisiert** (PR #104): Reine `npm update`-Patch-/Minor-Bumps in `frontend/package-lock.json` (Babel-Tools auf 7.29.7, `@typescript-eslint/*` 8.59.4 → 8.60.1, `@rollup/pluginutils` 5.3.0 → 5.4.0). `npm audit` clean vor und nach dem Update, keine Major-Bumps, kein Code im `frontend/`-Quelltree berührt. CI-`build`-Step der Reverse-Routine bestätigt grünen Vite-Build.

---

## [v3.4.15] - 2026-06-02

### Aktualisiert (Major-Dependencies)

- **`vue-router` 4.6.4 → 5.1.0** (PR #87): Frontend-Router auf neueste Major-Linie. Composition-API-Aufrufe (`useRouter`, `useRoute`, `router.push/replace`, `beforeEach`-Guards) sind weiter API-stabil — keine Code-Anpassungen nötig. Lokaler Build verifiziert, alle Vue-Files (Login, NavBar, Mobile-TabBar, Settings, PasswordReset, MfaVerify, Profile, Pair, Demo, TripsHeatmap) bauen ohne Warnings.
- **`@simplewebauthn/server` 10.0.1 → 13.3.1** (PR #88): WebAuthn-Library drei Major-Versionen hoch. Drei Stellen migriert:
  - `routes/passkey.js` register-verify — `verification.registrationInfo` jetzt mit geschachteltem `credential: {id, publicKey, counter}` statt Top-Level `credentialID/credentialPublicKey/counter`
  - `routes/passkey.js` login-verify + `routes/pair.js` confirm — Parameter `authenticator: {credentialID, credentialPublicKey, ...}` umbenannt zu `credential: {id, publicKey, counter, transports}`
  - `generateRegistrationOptions().excludeCredentials[].id` bleibt string — keine Änderung

### Doku

- **Handbook DE + EN**: neue Sektion `## 💬 Telegram-Bot` mit Einrichtungsschritten, vollständiger Befehlsliste, Inline-Button-Übersicht, Push-Quellen und Sicherheitshinweis zu `door_unlock`. Lücke bestand seit v3.3.3 (Bot-Einführung). Andere Handbook-Sprachen (fr, es, el, tr) folgen in einer dedizierten i18n-PR.

---

## [v3.4.14] - 2026-06-02

### Neu

- **Telegram-Befehlsmenü im Client sichtbar**: Beim Bot-Start wird jetzt `setMyCommands` aufgerufen, sodass alle 12 Befehle direkt im Telegram-Client erscheinen — beim Tippen von `/` als Vorschlagsliste und über den Menü-Button (▤) rechts neben dem Eingabefeld. Bisher musste man `/help` kennen, um die Befehle zu sehen. Jetzt sieht man sie alle mit Kurzbeschreibung + Emoji. Wird einmal pro Bot-Init gesetzt (kein Performance-Overhead), Fehler werden geschluckt damit ein temporäres Telegram-API-Problem den Bot nicht blockiert. Zusätzlich wird der Menü-Button-Typ explizit auf `commands` gesetzt (statt Default-Webapp), damit Tap darauf die Befehlsliste öffnet.

---

## [v3.4.13] - 2026-06-02

### Verbessert

- **Onboarding-Vorab-Hinweis im Setup-Wizard**: Bevor der Wizard nach Tesla-Werten fragt, erscheint ein gelb hervorgehobener Block mit den drei Tesla-spezifischen Vorbereitungen: (1) Developer-Account anlegen (Approval kann 1–3 Wochen dauern — leer lassen erlaubt, Felder später per `setup-wizard.sh` nachtragen), (2) Region NA/EU/Asia, (3) Virtual-Key-Setup-Hinweis mit Verweis auf `docs/04-tesla-api.md`.
- **README Quickstart-Section**: Beide Sprachversionen bekommen ganz oben einen Blockquote-Hinweis, dass die Tesla-Approval extern und zeitintensiv ist, aber die Installation parallel laufen kann. Verlinkt direkt auf `docs/04-tesla-api.md` für die Detailschritte.

Hintergrund: Neue Nutzer haben oft erst beim Wizard-Schritt 2 gemerkt, dass die Tesla-Approval Wochen dauert — die Setup-Zeit war damit gefühlt schlecht eingeschätzt. Mit dem Vorab-Hinweis weiß man von Anfang an: das App-Setup ist nicht der Engpass.

---

## [v3.4.12] - 2026-06-02

### Neu

- **Telegram `/clean all` — aggressiverer Chat-Cleanup**: Mit dem Argument `all` (oder `alle`) erweitert sich der Scan-Bereich von 200 auf bis zu 1500 Message-IDs rückwärts und ignoriert die Consecutive-Failure-Bremse. Praktisch für Chats mit langen User-Message-Blöcken am Stück (dort hätte der Default-Modus mit 25 Failures in Folge zu früh abgebrochen). Bestätigungstext bekommt den Hinweis, dass eigene User-Nachrichten Telegram-API-bedingt nicht via Bot löschbar sind — Anleitung zum manuellen Verlauf-Leeren in der Bestätigung mit drin.

---

## [v3.4.11] - 2026-06-02

### Behoben

- **Telegram „Aktualisieren"-Button antwortete mit „Fehler: Bad Request: message is not modified"**: Wenn sich seit dem letzten `/status`-Render nichts am Fahrzeugzustand geändert hatte, lehnte Telegram den `editMessageText` ab (identischer Text + identische Buttons). Der Catch-Block reichte das wörtlich als CallbackQuery-Antwort durch. Jetzt wird genau dieser Fall erkannt und still als „Bereits aktuell" beantwortet — alle anderen Fehler bleiben sichtbar.

### Neu

- **Telegram `/clean`**: Räumt alle Bot-Nachrichten der letzten ~48 Stunden aus dem Chat. Praktisch nach längerem Hin-und-her mit `/status`, `/classify` oder Notifications. Bot löscht zuerst die `/clean`-Message selbst, dann iteriert er 200 Message-IDs rückwärts und löscht alle Bot-eigenen Einträge (User-Messages bleiben unberührt, Telegram-API erlaubt Bots eh nur die eigenen). Bestätigungs-Popup verschwindet nach 4 Sekunden selbst, sodass der Chat wirklich leer wird. Im `/help`-Menü dokumentiert.

---

## [v3.4.10] - 2026-06-01

### Neu

- **User-Einladung mit Name + E-Mail-Versand**: Die Admin-Form unter `Benutzer → Einladungslink erstellen` akzeptiert jetzt einen optionalen Anzeigenamen und eine optionale E-Mail-Adresse. Wird die Checkbox „Link per E-Mail senden" aktiviert und SMTP ist im Mandanten konfiguriert (`tenant_settings.smtp.*`), schickt das Backend den Einladungslink direkt per `nodemailer` an die angegebene Adresse — der Admin muss den Link nicht mehr manuell weitergeben. Versendete Einladungen zeigen ein `✉ gesendet`-Badge in der Liste. Bei fehlendem SMTP gibt es eine klare Meldung; der Link bleibt zum manuellen Kopieren stehen.
- **Akzept-Flow übernimmt E-Mail**: `POST /api/user-invites/:token/accept` setzt die Invite-E-Mail beim Anlegen des Users in `users.email` (sofern vorhanden), sodass der neue Nutzer ohne extra Klick eine kontaktierbare Adresse hat.

### Technisch

- Schema: `user_invites` um `display_name`, `email` und `email_sent_at` erweitert (Migration + frisches CREATE TABLE).
- `routes/users.js POST /invite` validiert `display_name` (≤80) + `email` (RFC) + `send_email` (boolean) via zod. Audit-Log enthält `email`, `email_sent`, `email_error`.
- `routes/userInvites.js` (public): `validate` liefert `displayName` + `email`; `accept` reicht `email` an `createUser()` durch.

---

## [v3.4.9] - 2026-06-01

### Neu

- **Telegram `/classify` — Fahrt direkt im Chat klassifizieren**: Neuer Bot-Befehl zeigt die letzte beendete Fahrt mit Datum, Strecke und aktueller Markierung. Inline-Buttons 🏠 Privat / 💼 Geschäftlich / 🏢 Pendel setzen `trips.trip_type` sofort und schlagen automatisch die nächst-ältere Fahrt vor, sodass mehrere Fahrten in Reihe klassifiziert werden können. Finanzamt-gesperrte Fahrten (`locked_at IS NOT NULL`) werden übersprungen. Jede Änderung landet als `telegram_classify_trip` in `audit_logs` mit `trip_id`, alter und neuer Klassifikation. Ergänzt das `/help`-Menü.

---

## [v3.4.8] - 2026-06-01

### Neu

- **Telegram-Push für proaktive Events**: Ladung beendet, Service-Erinnerungen, Notification-Rules (SOC-Alarme, Geofence-Events) und neue Software-Versionen kommen jetzt zusätzlich zur WebPush-Notification auch im Telegram-Bot an. Beide Kanäle laufen parallel über `notifyService.notifyAllInTenant()` — wer keinen Telegram-Account verknüpft hat, sieht nur die Web-Push, wer beides nutzt, bekommt beides. Sentry-Alarm lief bereits über diesen Kanal (seit v3.3.3), war aber der einzige Trigger.
- **Software-Update-Erkennung mit Push**: Beim ersten Sync nach einer Firmware-Aktualisierung erkennt der DataSync die neue `car_version` und schickt eine Notification mit der Version. Beim allerersten Tracking eines Fahrzeugs wird die Push unterdrückt (sonst würde jede Bestandsversion eine Erinnerung auslösen).

### Refactored

- **Notification-Pipeline konsolidiert**: Die alte `services/notifications.js` (WebPush-only, fahrzeug-basiert via `push_subscriptions`) wurde gelöscht. `dataSync.js` und `serviceReminders.js` nutzen jetzt einheitlich `notifyService.notifyAllInTenant()`. Vorteil: jede Mutation, die historisch nur Web-Push triggerte, deckt automatisch alle konfigurierten Channels ab. Audit-Konsistenz für die Multi-Channel-Strategie.

---

## [v3.4.7] - 2026-06-01

### Neu

- **Telegram-Inline-Buttons unter `/status`**: Neun Schnell-Aktionen direkt im Chat statt Tippen — 🔒 Lock / 🔓 Unlock, ❄️ Klima an / aus, 🛡 Sentry an / aus, ⚡ Laden start / stop, ⟳ Aktualisieren. Klick triggert den passenden Tesla-Befehl via `apiProxyPost` (gleiche Pipeline wie Frontend-Control-View). Nach jeder Aktion wird der Status neu gerendert, sodass die Wirkung direkt sichtbar ist.
- **Confirm-Schritt für Unlock**: 🔓 Unlock ist die einzige sicherheitskritische Aktion — sie fragt vorher "⚠️ Wirklich entriegeln?" mit zwei Buttons (✅ Ja / ✖ Abbrechen). Ohne Bestätigung wird kein Command an Tesla geschickt.
- **Audit-Log pro Aktion**: Jede Telegram-Vehicle-Action (auch Fehlschläge) landet als `telegram_command` in `audit_logs` mit `vehicle_id`, `command`, `body` und `result/error`. Konsistenz-Pflicht für Mutations gewahrt.
- **`/help` erweitert**: Hinweis auf Inline-Buttons unter `/status`.

---

## [v3.4.6] - 2026-06-01

### Neu

- **Telegram-Info-Befehle**: Fünf neue Read-only-Befehle für den Bot — `/location` (aktueller Standort mit Google-Maps-Link aus der letzten Telemetry-Position), `/range` (Restreichweite + SOC + Stand aus `battery_snapshots`), `/today` (Tagesbilanz: Anzahl Fahrten, km, Anzahl Ladungen, kWh, Kosten — Tagesgrenze in Europe/Berlin), `/service` (nächste fällige Wartungsintervalle, mit "ueberfaellig"-Markierung), `/firmware` (aktuelle Software-Version + Vorgänger aus `firmware_versions`). Alle Befehle nutzen das MarkdownV2-Escape-Pattern aus v3.4.3.
- **Help-Text erweitert**: `/help` listet jetzt alle neun Befehle inklusive der neuen.

### Behoben

- **`/battery` zeigte "Letzte Ladung: –"**: Statt `charge_energy_added` heißt die Spalte in `charging_sessions` real `energy_added_kwh`. Stiller Bug (kein Crash, nur leere Anzeige). Jetzt richtige Spalte; auch `/today` greift korrekt darauf zu.

---

## [v3.4.5] - 2026-06-01

### Behoben

- **OFFLINE-Anzeige nach Auto-Deploy**: Bei jedem Backend-Restart kappte der Container den persistenten Tesla→Backend FleetTelemetry-WebSocket. Der Tesla baut die Verbindung erst beim nächsten State-Event neu auf (Fahrt, Wake, Ladung). In der Zwischenzeit hielt der Poller `vehicle.telemetry_last_signal_at` für aktuell und übersprang das Polling-Fallback — Fahrzeugkarte zeigte "OFFLINE · kein Signal", Fahrten- und Schlafmonitor-Daten alterten unbemerkt. Beim Boot wird `telemetry_last_signal_at` jetzt auf `NULL` zurückgesetzt; der Polling-Loop übernimmt damit sofort, bis der Stream wieder etabliert ist.

### Neu

- **Refresh-Button im EditorialStatusBar**: Notbremse für OFFLINE-Status. Klickt der Nutzer "⟳ Aktualisieren" wird ein einmaliger `vehicle_data`-Force-Poll ausgelöst (verbraucht 1 vom Tages-Cap). Die Antwort enthält den verbleibenden Cap-Stand, das Frontend zeigt "Aktualisiert ({day}/{dayMax} heute)" bzw. bei erschöpftem Cap "Tages-Cap erreicht — Pause bis morgen". Backend: neuer Endpoint `POST /api/commands/:vehicleId/refresh`, intern via neuer Export `forcePollVehicle()` aus `poller.js`.

---

## [v3.4.4] - 2026-06-01

### Behoben

- **Telegram-Befehle scheitern mit `no such column: is_active`**: `/status` und `/battery` lasen Fahrzeuge mit `SELECT * FROM vehicles WHERE is_active=1 LIMIT 3`, doch die `vehicles`-Tabelle hat keine `is_active`-Spalte (das Flag existiert nur auf `users`). Der Bot antwortete mit `❌ Fehler: no such column: is_active`. Beide Stellen verwenden jetzt `ORDER BY id LIMIT 3`. Das `bot.catch()` aus v3.4.3 verhindert weiterhin, dass ein einzelner Befehl den gesamten Bot lahmlegt — der `is_active`-Fehler war aber nutzersichtbar pro Befehl.

---

## [v3.4.3] - 2026-06-01

### Behoben

- **Telegram-Bot reagiert nicht auf Befehle**: `/status`, `/battery` und `/trips` erzeugten Nachrichten mit unescapeten `.`-Zeichen aus `toLocaleString('de-DE')` (Tausenderpunkt im Kilometerstand), `toFixed()` (Dezimalpunkt bei kWh/km) und `toLocaleDateString('de-DE')` (Trennzeichen im Datum). MarkdownV2 markiert `.` als reserviert, Telegram antwortet mit `400 Bad Request: can't parse entities`. Der Polling-Loop crasht beim ersten Versuch und reagiert ab da nicht mehr. Alle drei Stellen escapen die dynamischen Werte jetzt über `esc()`. Zusätzlich fängt ein globaler `bot.catch()` einzelne Handler-Fehler ab, damit ein Bug in einem Befehl nicht den ganzen Bot stumm schaltet.

---

## [v3.4.2] - 2026-05-30

### Behoben

- **Telegram-Bot stumm hinter Reverse-Proxy**: `initTelegramBot()` registrierte einen Webhook auf `FRONTEND_URL/api/telegram/webhook`, sobald kein dediziertes `TELEGRAM_WEBHOOK_URL` gesetzt war. Steht davor eine Auth-Middleware (z. B. Authelia), antwortet die Route mit 401 — Telegram konnte den Bot daher nicht erreichen, gleichzeitig blieb Long-Polling deaktiviert. Fallback auf `FRONTEND_URL` entfernt: ohne explizite `TELEGRAM_WEBHOOK_URL` läuft der Bot jetzt im Polling-Modus.

---

## [v3.4.1] - 2026-05-26

### Neu

- **Monta für alle Fahrzeuge**: Monta-Integration nicht mehr auf Dienstwagen beschränkt. Privatfahrzeuge sehen Heim-Ladesessions (🏠-Badge, Monta-Sync); Kostenabrechnung (PDF, Erstattungsvorlage, Betrag-Spalten) bleibt Dienstwagen vorbehalten.
- **Wizard-Restart-Button**: Abschluss-Seite des Admin-Setup-Assistenten bietet nach Telegram-Konfiguration eine In-App-Schaltfläche zum Container-Neustart inkl. 12-Sekunden-Countdown und automatischem Seitenreload.
- **Admin-Einstellungen**: Monitoring-, Backup- und Externe-API-Sektionen (OCM, HERE Maps) aus der System-Seite in Admin-Einstellungen verschoben (gehören inhaltlich dorthin).

### Behoben

- **Profil-Seite blank**: fehlender `usePrefsStore`-Import führte zu leerem Profil (Regression aus v3.4.0).
- **VAPID-Fehlermeldung**: technische Fehlermeldung `VAPID-Key nicht konfiguriert (Admin: .env setzen)` durch benutzerfreundlichen Text ersetzt (Profil + Einstellungen).
- **Telegram-Fehlermeldung**: gleicher Fix für nicht konfigurierten Telegram-Bot.
- **`generateVAPIDKeys is not a function`**: `web-push` ESM-Export liefert die Funktion auf `default`, nicht als Named-Export — Fallback-Muster behebt den Fehler beim Key-Generieren im Admin-UI.

### Technisch

- `POST /api/system/container-restart` — neuer Endpoint (Admin, audit-logged); sendet 200 bevor `process.exit(0)` nach 400 ms aufgerufen wird; Docker `restart: unless-stopped` startet den Container neu.
- `docker-compose.prod.yml`: `backend/src/routes/system.js` als Volume-Mount hinzugefügt (verhindert Überschreiben durch Image-Updates, analog zu `demo.js`).

---

## [v3.4.0] - 2026-05-25

### Neu - Admin-Konfiguration via UI

- Tesla Fleet-API Zugangsdaten via Admin-UI setzbar (kein .env-Bearbeiten mehr noetig)
- VAPID-Keys fuer Web Push direkt im Browser generierbar
- Telegram Bot Token via UI konfigurierbar
- Grok/xAI API Key via UI setzbar
- ABRP Global App-Key via UI setzbar
- Neuer configService.js: liest aus tenant_settings (DB), faellt auf .env zurueck

### Neu - Admin-Setup-Assistent

- AdminSetupWizard.vue: gefuehrt durch alle System-Konfigurationen
- Wizard-Split: Admin-Setup-Assistent (System) vs. persoenlicher Wizard (Nutzer)

### Geaendert

- Fahrerverwaltung aus Profil in Admin-Einstellungen verschoben
- Geofences aus Profil in Admin-Einstellungen verschoben

### Technisch

- teslaApi.js, telemetryConfig.js: DB vor .env fuer Tesla-Credentials
- notifications.js, serviceReminders.js: DB vor .env fuer VAPID
- grokService.js: DB vor .env fuer xAI-Key
- abrpService.js: DB vor .env fuer ABRP-Key
- telegramBot.js: liest Token beim Start aus tenant_settings

---

## [v3.3.3] — 2026-05-24

### Neu — Benachrichtigungen: Web Push + Telegram Bot

- **Zentraler Benachrichtigungs-Dispatcher** (`services/notifyService.js`) — ein einziger `notify()`-Aufruf sendet gleichzeitig an alle konfigurierten Kanäle (Web Push + Telegram). Jeder Kanal schlägt unabhängig fehl ohne den anderen zu blockieren.
- **Telegram-Bot** (`services/telegramBot.js`, `routes/telegram.js`):
  - Bot via `@BotFather` erstellen → `TELEGRAM_BOT_TOKEN` in `.env` setzen
  - **Verknüpfungsflow**: Einstellungen → Benachrichtigungen → Code erzeugen → `/start <CODE>` im Telegram
  - **Bot-Befehle**: `/status` (Batterie, km, Schloss), `/battery` (SoC-Details), `/trips` (letzte 5 Fahrten), `/unlink`, `/help`
  - **Webhook + Polling**: Webhook-Modus wenn `TELEGRAM_WEBHOOK_URL` gesetzt (empfohlen); automatischer Fallback auf Long-Polling
  - Multi-Tenant: Ein Bot für alle Mandanten; `chat_id → tenant_id + user_id` über master DB
- **Web Push** (`routes/notifications.js`, Service Worker bereits integriert):
  - Nutzerbasierte Subscriptions ergänzen die fahrzeugbasierten
  - VAPID-Keys einmalig generieren: `docker exec <backend> npx web-push generate-vapid-keys`
  - Pro Gerät abonnieren/deabonnieren; Test-Button sendet sofortige Benachrichtigung
  - iPhone/iPad: Benachrichtigungen werden automatisch auf der **Apple Watch** gespiegelt
- **Wächter-Modus-Alarm** — wenn der Wächter-Modus aktiviert wird während kein Nutzer anwesend ist, erscheint sofort ein `🚨 Wächter-Alarm — Fahrzeug möglicherweise berührt` auf allen Kanälen
- **Ereignis-Einstellungen** — pro Nutzer konfigurierbare Schalter für: Ladeende, Akku-Warnung, Wächter-Alarm, Neue Fahrt, Fahrtenbuch-Erinnerung
- **Einstellungs-UI** (`Settings.vue`) — neuer Abschnitt „🔔 Benachrichtigungen" mit Web-Push-Verwaltung, Telegram-Verknüpfungs-Assistent und Ereignis-Checkboxen
- **Datenbank** (`master-schema.sql`): neue Tabellen `telegram_links`, `telegram_link_codes`, `user_push_subscriptions`
- **`.env.example`** mit `TELEGRAM_BOT_TOKEN` und `TELEGRAM_WEBHOOK_URL`

---

## [v3.3.2] — 2026-05-24

### Neu
- **Fahrtenbuch — Im Tesla öffnen** (`Fahrtenbuch.vue`) — Neuer Button „🚗 Im Tesla öffnen" erstellt eine Pair-Session mit `redirect=/fahrtenbuch` und zeigt ein Modal mit QR-Code und direktem Link. Der Tesla-Browser öffnet die URL, der Nutzer authentifiziert sich per Passkey direkt im Tesla-Browser (WebAuthn/FIDO2) und landet sofort im Fahrtenbuch — kein separates Gerät zum QR-Scannen notwendig. Das Modal auf dem sendenden Gerät zeigt bei erfolgreicher Anmeldung einen Erfolgs-State.
- **Pair Self-Authentication** (`PairLogin.vue`) — Nach erfolgreicher Passkey-Bestätigung ruft das bestätigende Gerät (z. B. Tesla-Browser) sofort `/pair/poll/:token` auf, um seinen eigenen JWT und Refresh-Token-Cookie zu erhalten, und navigiert dann zum konfigurierten `redirectPath`. Bisher bestätigte `/pair/<token>` die Session nur für ein anderes Gerät, das pollt.
- **Pair-Sessions mit Weiterleitungspfad** (`backend/routes/pair.js`) — `/pair/init` akzeptiert jetzt den optionalen Query-Parameter `?redirect=<path>` (validiert: muss mit `/` beginnen, nicht `//`, max. 200 Zeichen). Wird in `pair_sessions.redirect_path` gespeichert (Spalte via `ALTER TABLE … ADD COLUMN` nachgerüstet) und von `/pair/info/:token` sowie `/pair/poll/:token` zurückgegeben.
- **Copy-Icon** (`lib/icons.js`) — Neues SVG-Icon `copy` (Zwischenablage) für alle `AppIcon`-Verwendungen verfügbar.

### Verbessert
- **PairLogin.vue** — Zeigt das konfigurierte Weiterleitungsziel vor der Authentifizierung an. Nach erfolgreicher Self-Auth erscheint eine pulsierende „Weiterleitung…"-Meldung vor der Navigation.

---

## [v3.3.1] — 2026-05-24

### Behoben
- **Ladestationen-Suche — stille Fehler behoben** — Alle Fehlerzustände (Adresse nicht gefunden, fehlender OpenChargeMap-API-Key, Netzwerkfehler) zeigen jetzt ein sichtbares, erklärendes Banner statt einer leeren Ergebnisliste. Bei fehlendem API-Key erscheint ein direkter Link zu Admin → System zur Konfiguration.
- **Geolokalisierungs-Fehlerbehandlung** — Verweigert der Browser den Standortzugriff, erscheint ein sichtbarer Fehlerstate statt stillschweigendem Abbruch.

### Navigation neu strukturiert
- **„Übersicht" → „Fahrzeug"** — Die erste Navigationsgruppe wird umbenannt und spiegelt klar ihren Inhalt wider (Live-Fahrzeugstatus).
- **„Auswertungen" bereinigt** — Automationen und Ladestationen entfernt; verbleiben nur Datenauswertungen: Fahrten, Fahrtenbuch, Laden, Energiebericht, Schlaf-Monitor, Klimastatistiken, Betriebsbuch, Abrechnung, Export.
- **Neue Gruppe „Planung"** — Routenplaner, Ladestationen, Automationen und Grok-KI hier zusammengeführt. Alle sind aktions- und zukunftsorientierte Tools.
- **„KI"-Gruppe entfällt** — Grok ist unter „Planung" logisch besser aufgehoben.
- Alle 6 Locales mit neuen Gruppenbezeichnungen aktualisiert (`group_vehicle`, `group_plan`).
- Handbuch in allen 6 Sprachen aktualisiert: neue Desktop-Navigationstabelle, aktualisierte Mobile-Tab-Bar-Beschreibung, neue eigenständige Abschnitte für Ladestationen-Suche und Automationen.

---

## [v3.3.0] — 2026-05-24

### Verbessert
- **Mobile UX — iPhone / Android** — NavBar wird auf kleinen Bildschirmen ausgeblendet; die bestehende MobileTabBar enthält jetzt in einem iOS-typischen Bottom-Sheet („Mehr") auch Settings, Handbuch, Fahrzeugauswahl und Logout. Safe-Area-Insets (`env(safe-area-inset-*)`) verhindern, dass Inhalte hinter Notch und Home-Indicator verschwinden. Settings-Sektionen sind auf Mobile beim ersten Aufruf standardmäßig zugeklappt, um endloses Scrollen zu vermeiden.
- **Touch-Targets nach HIG** — Climate-Keeper-Buttons, Sitzheizungs-Pads und Temperatur-±-Buttons sind auf Mobile per responsiven Tailwind-Klassen auf mindestens 44 × 44 px vergrößert. iOS-Formulareingaben werden auf `font-size: 16px` gezwungen, um den automatischen Zoom zu unterdrücken.
- **Bundle-Größe −57 %** — Alle 25+ View-Imports auf Lazy `() => import()` umgestellt. Schwere Vendor-Bibliotheken (Leaflet, Chart.js, jsPDF, vue-i18n, marked, DOMPurify) via Vite `manualChunks` in separat gecachte Chunks ausgelagert. Ergebnis: 2,3 MB → 1,0 MB roh, ~670 KB → ~257 KB gzip.
- **Leaflet-CSS Lazy-Loading** — `leaflet/dist/leaflet.css` ist nicht mehr Teil des globalen Bundles; es wird dynamisch innerhalb von `LocationHeatmap.vue` importiert, wenn die Karten-Ansicht erstmals besucht wird.

### Neu
- **Hygiene-Check-Skript** (`scripts/hygiene-check.sh`) — 7-stufiger Systemcheck: Docker, Node, Disk, npm audit (Frontend + Backend), Bundle-Größe, `.env`-Vollständigkeit, Docker-Container-Gesundheit, SQLite-Integrität und SSL-Zertifikats-Ablauf. Flags: `--fix` (Images automatisch bereinigen, `npm audit fix` ausführen), `--ci` (keine Farbe, Exit 1 bei Fehlern). Wird am Ende von `deploy/setup.sh` automatisch aufgerufen.
- **Nächtliche Hygiene-Automatisierung** — `nightlyMaintenance.js` führt jetzt jede Nacht um 03:30 Europe/Berlin Docker-Image-Bereinigung, npm audit (kritische Befunde werden in das Tenant-Audit-Log geschrieben) und Bundle-Größen-Check durch. Ergebnisse sichtbar unter Admin → System → Wartung.
- **CI-Sicherheitsgates** — GitHub Actions führt `npm audit --audit-level=high` für Frontend und Backend als blockierenden Merge-Gate aus. Bundle-Größe wird nach jedem Build gemessen (Warnung > 800 KB, Block > 1,5 MB); Ergebnisse erscheinen in der PR-Step-Summary.
- **Dependabot** — Automatische wöchentliche npm-Dependency-PRs für `/frontend` und `/backend`; monatliche GitHub-Actions-Updates. Patch/Minor-Updates werden gruppiert; Major-Updates als einzelne PRs zur manuellen Prüfung.

### CI / Infrastruktur
- **`chunkSizeWarningLimit: 800`** in `vite.config.js` — Vite warnt jetzt lokal, wenn ein Chunk 800 KB überschreitet, passend zur CI-Schwelle.

---

## [v3.2.0] — 2026-05-22

### Neu
- **CO₂-Vergleich im Energiebericht** — Neuer Abschnitt zeigt Tesla-CO₂-Verbrauch vs. Diesel-Äquivalent, eingesparte Tonnen CO₂ sowie den Strommix-Faktor des deutschen Netzes (0,38 kg/kWh). Pro Woche werden CO₂-Einsparungen im Trend-Chart eingeblendet.
- **Wetter-Verbrauchskorrelation** — Temperatur-Balkendiagramm im Energiebericht: Durchschnittsverbrauch in 6 Temperatur-Buckets (< −10 °C bis > 30 °C). Zeigt wie Kälte und Hitze den Verbrauch beeinflussen. Neuer Backend-Endpoint `GET /api/trips/weather-consumption`.
- **Firmware-Update-Tracker** — Neue Tabelle `firmware_versions` speichert automatisch jede neue Softwareversion des Fahrzeugs beim Sync. Verlauf aller Updates (Datum, Version, Installationsdauer) in Admin → System sichtbar.
- **Klimastatistiken** — Neue Seite `/climate` mit täglicher Auswertung: Klimaanlagennutzung (Stunden), Sitzheizung Fahrer/Beifahrer, Vorklimatisierungen, kältester/wärmster Tag. Datenerfassung läuft automatisch bei jedem Fahrzeug-Sync via `hvac_daily_stats`-Tabelle.
- **Community Benchmark** (opt-in) — Anonymer Verbrauchsvergleich mit anderen Tesla-Fahrern desselben Modells. Opt-in per Toggle; Beiträge werden als SHA-256-gehashte Instance-UUID gespeichert, nie als Klardaten. k-Anonymität: mindestens 3 Teilnehmer nötig. Bandbreite P25–P75 sichtbar. Jederzeit widerrufbar.

### Verbessert
- **Bundle-Cache-Busting repariert** — Vite-Entry-Bundle bekam immer den Namen `index-local.js` (kein `.git` im Docker-Build-Context), was vom nginx `immutable`-Cache für 1 Jahr eingefroren wurde. CI übergibt jetzt `GIT_HASH` als `--build-arg`; jeder Deploy erzeugt `index-<7charHash>.js` als neuen, eindeutigen Dateinamen.

---

## [v3.1.5] — 2026-05-18

### Sicherheit
- **Argon2id ersetzt bcrypt für Passwort-Hashes** — Neue Passwörter und Passwort-Änderungen verwenden jetzt Argon2id (t=3, m=64 MB, p=4 — OWASP-Empfehlung 2024). Bestehende bcrypt-Hashes bleiben gültig und werden beim nächsten erfolgreichen Login transparent migriert. Kein manuelles Eingreifen nötig.
- **Encryption-Key von Datenbankdateien trennbar** — Der AES-256-GCM-Schlüssel kann jetzt über `ENCRYPTION_KEY_B64` (Umgebungsvariable, außerhalb von `data/`) oder als Docker Secret übergeben werden. Bestehende `data/.encryption-key`-Installationen funktionieren weiterhin unverändert.
- **Refresh-Tokens bei Passwort-Änderung invalidiert** — Nach einer Passwort-Änderung werden alle aktiven Sessions des Benutzers sofort beendet. Ein zuvor gestohlener Refresh-Token überlebt das Passwort-Reset nicht mehr.
- **Refresh-Tokens bei Benutzer-Löschung / Deaktivierung invalidiert** — Wenn ein Admin einen Benutzer löscht oder deaktiviert, werden dessen aktive Sessions sofort beendet.
- **`Permissions-Policy`-Header ergänzt** — Browser sperren Kamera, Mikrofon, Geolocation, Payment, USB und Bluetooth für die App.

---

## [v3.1.4] — 2026-05-18

### Behoben
- **Passkey-Anmeldung nach Update auf simplewebauthn v10** — Vier Breaking-Changes in der Library-API wurden behoben: Challenge wird jetzt als base64url-String statt als Uint8Array in der DB gespeichert; `excludeCredentials[].id` muss ein String sein (kein Buffer); `credentialID` aus `registrationInfo` ist Uint8Array und wird korrekt konvertiert; der Parameter `authenticator` in `verifyAuthenticationResponse` wurde auf `credential` umbenannt (mit `publicKey` statt `credentialPublicKey`). Passkeys konnten seit dem v10-Upgrade weder registriert noch verwendet werden.
- **Passkey-Platzhalter im Legal-Viewer korrekt dargestellt** — `<<NAME>>` und ähnliche ungefüllte Platzhalter in Impressum / Datenschutz wurden durch den HTML-Parser zu `<>` verstümmelt. Fix: die `<<`-Zeichen werden vor dem Markdown-Render als HTML-Entities kodiert (`&lt;&lt;NAME&gt;&gt;`).

### Geändert
- **Vollbackup enthält jetzt `passkey_credentials`** — Die Tabelle fehlte bisher in `BACKUP_TABLES`. Passkeys überleben damit einen JSON-Restore auf demselben Server (WebAuthn ist domain-gebunden; ein Restore auf eine andere Domain erfordert weiterhin eine neue Registrierung).

---

## [v3.1.3] — 2026-05-17

### Neu
- **ICS-Kalenderexport im Routenplaner** — Geplante Routen können als `.ics`-Datei heruntergeladen und in beliebige Kalender-Apps importiert werden. Der Export enthält Abfahrt, Ankunft, Zwischenladestopps und einen Hinweis auf die Kalender-„Privat"-Einstellung für geteilte Kalender. Datenschutzklasse `CLASS:PRIVATE` wird automatisch gesetzt.
- **Verbesserter Reifendruck-View (TireMap)** — Neuer SVG-Fahrzeug-Top-Down-View mit farbkodierten Reifen (grün / gelb / rot) und Glow-Effekt je nach Drucklevel. Legende und Tooltip mit Volltext-Bezeichnung pro Reifen.
- **Layout-Toggle in der Fahrzeugsteuerung** — Nutzer können zwischen Kachel-Layout und kompakter Listenansicht wechseln. Einstellung wird per `localStorage` gespeichert.
- **Rekuperationsstatistik in Fahrtdetails** — Zeigt rückgewonnene kWh, Rekuperationsanteil in % und Netto-Verbrauch nach Rekuperation. Berechnung via SQLite `LEAD()`-Fensterfunktion auf `trip_points.power_kw < 0`.

### Verbessert
- **Touch-Dropdowns im Tesla-Infotainment-Browser** — `e.stopPropagation()` auf Trigger-Klick verhindert sofortiges Schließen durch den Document-Listener; `touch-action: manipulation` eliminiert 300 ms Tap-Verzögerung in NavGroup und LangSwitcher.
- **Setup: nginx optional** — `deploy/setup.sh` fragt zu Beginn nach dem Deployment-Modus (Direct / Proxy). Modus 2 überspringt nginx/certbot-Installation und -Konfiguration vollständig — kein Konflikt mehr mit bestehenden Reverse-Proxy-Setups (z. B. WireGuard + VPS-nginx).
- **`TESLA_AUTH_BASE` ergänzt** — Variable wird von `setup-wizard.sh` automatisch in die `.env` geschrieben und ist in `.env.example` dokumentiert. `telemetryConfig.js` hat jetzt einen Fallback-Wert für Bestandsinstallationen.

### CI / Infrastruktur
- **Docker-Images in CI vorgefertigt (GHCR)** — Backend- und Frontend-Images werden jetzt als Multi-Arch-Build (amd64/arm64/arm/v7) in GitHub Actions gebaut und nach `ghcr.io/knevs/tesla-carview` gepusht. Der Server führt nur noch `docker pull + up` aus — keine lokale Kompilierung (node-gyp / better-sqlite3) mehr. Deploy-Dauer: ~3 min statt 10–37 min.
- **Deploy via `workflow_run`** — Deploy startet erst nach erfolgreichem CI-Abschluss; garantiert, dass die GHCR-Images existieren, bevor der Server sie zieht.
- **GitHub Actions auf Node.js 24 aktualisiert** — `actions/checkout`, `actions/setup-node`, `actions/upload-artifact`, `docker/build-push-action` auf aktuelle Hauptversionen gehoben; Deprecation-Warnungen für Node.js 20 entfernt.

---

## [v3.1.2] — 2026-05-17

### Neu
- **SMTP / E-Mail-Konfiguration im Wizard und Admin-UI** — E-Mail-Versand (Nodemailer) wird direkt in Admin → System oder im Monitoring-Schritt des Setup-Wizards konfiguriert. Kein serverseitiges `msmtp` mehr nötig; alle SMTP-Parameter (Host, Port, Benutzer, Passwort, Absenderadresse) werden in der Tenant-Datenbank gespeichert. Ein Test-Mail-Button bestätigt den Versand sofort.
- **Anthropic-API-Key im Wizard und Admin-UI** — Der Key für das KI-gestützte autonome Monitoring (autofix-ai / Claude Haiku) kann jetzt in Admin → System → Monitoring oder im Monitoring-Schritt des Wizards eingetragen werden. Vorher war direkter Serverzugriff nötig.

### Sicherheit
- **Git-Historie bereinigt** — Instanzspezifische Betreiber-Identität, Firmenname aus Demo-Fixtures und interne Betriebsdokumentation wurden aus beiden Repository-Historien via `git filter-repo` entfernt. Alle instanzspezifischen Werte (Domain, Repo-Namen, E-Mail-Adressen, Docker-Volume-Name) liegen jetzt ausschließlich in der gitignorierten `heal.conf` — das öffentliche Repo enthält in keinem Commit persönliche Daten.

---

## [v3.1.1] — 2026-05-16

### Neu
- **Einheitenpräferenzen in allen Views** — `useUnits()` greift jetzt in allen 9 Ansichten (Dashboard, Fahrten, Fahrtdetail, Batterie, Energy-Report, Steuerung, Telemetry, Fahrtenbuch, Routenplaner); Distanz (km/mi), Temperatur (°C/°F) und Effizienz (kWh/100km, Wh/km, mi/kWh) richten sich nach den Nutzereinstellungen. Ausnahme: Fahrtenbuch-Odometerwerte bleiben aus rechtlichen Gründen (BMF/§31a EStG) immer in km.
- **Griechische Wiki-Seiten vervollständigt** — `EL-First-Login.md` neu erstellt (vollständige Übersetzung inkl. 16-Schritt-Wizard-Tabelle, MFA, QR-SSO-Tipp); `EL-Features.md` um Tarif-Widget-Abschnitt ergänzt; Sidebar und Home aktualisiert.

### Verbessert
- **Dynamische System-Hygiene (heal.sh + host-watch.sh)** — Selbstheilung übernimmt jetzt vollautomatische Betriebspflege: Swappiness wird proportional zur RAM-Größe berechnet und bei jedem Lauf geprüft/korrigiert; Swap-Flush wenn sicher (20%-Puffer); Container-Speicherlimits via `docker update` (Backend 30% RAM, Frontend/Nginx je 5% RAM); stündlich: Docker-Cleanup (dangling Images, Build-Cache > 24 h, anonyme Volumes), Journal-Vacuum (2% Disk), /tmp-Bereinigung (> 7 Tage). Alle Schwellwerte werden zur Laufzeit aus Host-Eigenschaften berechnet — kein hardcodierter Wert.
- **Host-Alerts privat** — Monitoring-Alerts werden per E-Mail versandt statt als öffentliche GitHub-Issues (verhindert Leakage privater Serverdaten).

---

## [v3.1.0] — 2026-05-16

### Neu
- **Vollständiger Onboarding-Wizard** — der In-App-Einstellungs-Assistent wurde von 8 Präferenz-Schritten auf 17 vollständige Setup-Schritte erweitert (Admins erhalten 6 kritische neue Schritte)
- **Tesla OAuth im Wizard** — Button öffnet Tesla-Login in Popup; PostMessage-Listener schließt das Fenster und aktualisiert den Status automatisch
- **Fahrzeug-Sync im Wizard** — Fahrzeuge werden direkt aus dem Assistenten heraus synchronisiert, mit Echtzeit-Feedback
- **Virtual-Key-Schritt** — Status aus `/telemetry/status`, Registrierungs-URL kopierbar + direkt öffnbar, Status-Refresh-Button
- **Fleet-Telemetry-Schritt** — pro Fahrzeug: farbige Status-Badges (live / idle / not_registered / approval_missing / error) + direkter Konfigurieren-Button
- **Strompreis-Schritt** — pro Fahrzeug konfigurierbar, wird beim finalen Confirm gespeichert
- **Legal-Check-Schritt** — scannt automatisch alle 18 Scope×Locale-Kombinationen auf `<<Platzhalter>>`; Link zum Editor bei offenen Punkten
- **i18n vollständig** — alle 6 Sprachen (DE/EN/FR/ES/TR/EL) mit je 63 neuen Schlüsseln für die Wizard-Schritte

### Schritt-Reihenfolge (Admin)
`Sprache → Tesla OAuth → Fahrzeuge → Virtual Key → Fleet Telemetry → Strompreis → Legal → Externe APIs → Monitoring → Design → Farbe → Einheiten → Dashboard → Navigation → Benachrichtigungen → Zusammenfassung`

---

## [v3.0.0] — 2026-05-15

### Major Milestone — Car Usability Management

Tesla Carview wächst mit v3.0 zum vollständigen **Car Usability Management**-System:
weit mehr als ein Datenlogger — eine ganzheitliche Plattform für Fahrzeugnutzung,
Betriebsführung, Kostenmanagement und Reiseplanung.

### Neu in v3.0
- **Plattform-Rebranding** — Tesla Carview wird zum Car Usability Management System; neue Beschreibung in allen Dokumenten und Sprachen
- **Demo-Sandbox** — öffentliche Testumgebung mit echtem UI und synthetischen Fahrzeugdaten; 2-Tage-Testaccount; erreichbar über `demo.teslaview.krische.com`
- **Benutzerverwaltung** — Self-Delete-Guard (eigener Account nicht löschbar), Löschen-Button klar als destruktive Aktion gekennzeichnet
- **Deploy-Pipeline** — Private-Overlay-Dateien werden vor `git pull` zurückgesetzt und danach automatisch wieder eingespielt; kein manueller Eingriff nötig

### Vollständig: alle Features aus v2.0–v2.4
Multi-Tenancy, Routenplaner mit SoC-aware Ladeplanung, Routenvermeidung (Valhalla), Passkey/WebAuthn + QR-SSO für Tesla-Browser, Einstellungs-Wizard, dynamisches Dashboard, Legal-Layer (Imprint/Datenschutz/AGB mit Akzept-Tracking), 6 Sprachen (DE/EN/FR/ES/TR/EL), Monitoring & Selbstheilung, OCM-Ladestation-Overlay, HERE Maps Verkehr, Sleep Monitor, Energy Report, Automationen, Betriebsbuch, Fahrtenbuch (BMF-konform), Kostenabrechnung, Web-Push, Verschlüsselung at rest.

---

## [v2.4.0] — 2026-05-15

### Neu
- **Routenvermeidung** — Routenplaner kann Autobahnen, Mautstraßen und Fähren meiden; Routing über Valhalla public API (OSRM unterstützt das nicht); Einstellung wird persistent im Browser gespeichert; bei Valhalla-Ausfall automatischer Fallback auf OSRM mit Hinweis
- **OpenChargeMap API-Key-Verwaltung** — OCM-Schlüssel direkt in Admin → System eintragen, einsehen (maskiert) und löschen; kein SSH-Zugang nötig; Toast-Hinweis bei fehlendem Key enthält Direkt-Link zu den Einstellungen; Registrierungs-Links direkt in der UI
- **Monitoring & Selbstheilung** — Cron-Job `heal.sh` prüft alle 15 min Container-Status und `/api/health`; bei Ausfall automatischer Neustart; optionaler E-Mail-Alert; Konfiguration (Alert-E-Mail, Selbstheilung an/aus) über Admin → System; Heal- und Security-Logs direkt in der Admin-UI einsehbar

### Verbessert
- **System-Health** — 8 Checks statt 5; OCM- und HERE-Maps-Status mit Live-HTTP-Probe; optionale Services erscheinen als `info`-Eintrag (gedimmt, kein Fehler wenn nicht konfiguriert), mit Direkt-Link „Einrichten →" zum API-Schlüssel-Abschnitt
- **update.sh** — stabiler Deploy-Ablauf: explizit Stop → Prune → Up statt `up --build` allein (verhindert Container-Name-Konflikte bei schnellen Redeploys)

---

## [v2.3.0] — 2026-05-14

### Neu
- **SoC-aware Ladeplanung** — Routenplaner plant intelligente Ladestopps mit Zeitschätzung; Abfahrts-SoC auto-befüllt aus Live-Fahrzeugdaten (Ad-hoc) oder manuell eingebar (geplante Abfahrt); konfigurierbarer Ziel-SoC am Zielort und Ladeziel je Ladestopp
- **Routenplaner-Layout** — linke Spalte scrollbar + sticky, Map bleibt immer sichtbar; Sektionsreihenfolge optimiert (Timing / Laden vor Wegpunkten)
- **Einstellungen kollabierbar** — alle 17 Sektionen der Einstellungsseite per Klick ein-/ausklappbar via SortableSection
- **Demo-Dienstfahrzeug** — Demo-Mandanten erhalten automatisch ein zweites Fahrzeug (category=company, Model 3) mit 15 Tagen Geschäftsreisen für die Abrechungs-Demo
- **Fahrzeugtechnik Demo-Daten** — DEMO-Fahrzeuge liefern plausible Fake-Telemetrie ohne Tesla-API-Aufruf
- **Standort-Heatmaps** — Leaflet-Kacheln laufen jetzt über den Backend-Tile-Proxy (kein CSP-Block mehr)
- **Abschnitte standardmäßig ausgeklappt** — neues localStorage-Profil: alle Sections auf allen Seiten initial expanded

### Verbessert
- **i18n** — neue SoC-Schlüssel (departureSocLabel, minArrivalSocLabel, chargeToLabel, chargeToTip) in allen 6 Sprachen (de/en/fr/es/tr/el)
- **SortableSection** — neues sortable-Prop versteckt Drag-Handle, wenn Sektion nicht umsortierbar ist

---

## [v2.2.0] — 2026-05-14

### Neu
- **QR-SSO-Login für Tesla-Browser** — Tesla-Display-Browser zeigt QR-Code; Nutzer scannt mit Smartphone, authentifiziert per Passkey/Face ID → Session wird automatisch auf den Tesla-Browser übertragen. Kein WebAuthn nötig im Tesla-Browser.
- **Routenplaner** — Kartenansicht korrigiert (Leaflet CSS jetzt statisch importiert), OSRM-Routing (echte Straßenrouten, kostenlos), Ladestation-Overlay via OpenChargeMap, Ankunfts-SoC-Schätzung aus eigenen Fahrtdaten, ABRP nur noch als optionaler Link
- **Einstellungs-Wizard** — 8-stufiger Wizard (Sprache, Design, Farbe, Einheiten, Dashboard-Karten, Navigation, Benachrichtigungen, Zusammenfassung), re-launchbar aus Einstellungen, Draft-Modus bis zur finalen Bestätigung
- **Dynamisches Dashboard** — Karten-Sichtbarkeit und -Reihenfolge aus Benutzerpräferenzen; serverseitig gespeichert (cross-device sync)
- **Präferenzen-API** — `GET/PATCH /api/users/me/preferences` (Partial-Merge), `users.preferences` JSON-Spalte pro Tenant, 800ms Debounce-Sync im Store

### Verbessert
- **Passkey-Login** — `/api/passkey/login-options` akzeptiert jetzt sowohl `tenantSlug` als auch `tenantId`
- **Neue Icons** — `qr-code`, `warning`, `fingerprint` in AppIcon-Bibliothek

---

## [v2.1.0] — 2026-05-14

### Neu
- **GitHub Wiki** — umfangreiches, laienverständliches Wiki mit 16 Seiten (Installation, Netzwerkzugang, Raspberry-Pi-Speicher, Sicherheit, Backup, Troubleshooting u.v.m.) Automatische Synchronisation aus dem Repo bei jedem Push
- **Tesla Model Y Favicon** — Seitenprofilsilhouette als App-Icon in allen Browsern, als PWA-Icon und iOS-Home-Screen-Icon (ersetzt Blitz-Platzhalter)
- **Netzwerk-Anleitung für Laien** (`docs/14-network-access`) — DynDNS, Cloudflare Tunnel, FritzBox-Setup, CG-NAT-Erkennung, VPS-Optionen mit Entscheidungsbaum
- **Raspberry-Pi-Speicher-Anleitung** (`docs/15-raspberry-pi-storage`) — USB-SSD, NVMe M.2 HAT+, PXE-Boot, Samsung-T7-Quirk-Fix, Migrationsleitfaden von SD-Karte
- **InfoTip-Komponente** — globale `<InfoTip text="…" />`-Komponente für Inline-Erläuterungen (ⓘ-Icon mit Hover-Tooltip)
- **Benutzerhandbuch Wiki-Hinweis** — alle 6 Sprachversionen des In-App-Handbuchs verweisen auf das GitHub Wiki
- **Eingeloggt-bleiben-Option** — „Remember me"-Checkbox im Login setzt 90-Tage-Session (statt 7 Tage Standard)

### Verbessert
- **Usability** — umfassende Tooltip-Abdeckung in Fahrtdetail, GrokChat, Fahrtenbuch, Logbuch, Benutzerverwaltung und weiteren Ansichten
- **Login-Seite** — für Tesla-Touchscreen optimiert (größere Eingabefelder, kein QR-Code-Umweg)
- **Favicon** — Ersetzte Lightning-Bolt-Platzhalter durch Tesla Model Y Silhouette

### Entfernt
- **QR-Pair-Login** — Komplettes Entfernen des QR-Code-basierten Geräte-Logins (technisch nicht sinnvoll; Tesla-Browser hat Touchscreen-Tastatur)

---

## [v2.0.0] — 2026-05-12

### Neu
- **Multi-Mandanten-Architektur** — vollständige Datenisolierung, eigene SQLite-DB pro Mandant
- **Einladungslinks** — neuer Mandant nur per Einladungslink (7 Tage, einmalig, mit optionaler Notiz)
- **Mandanten-Pseudonym** — datenschutzkonformer Login-Identifier statt Klarname, Admin-regenerierbar
- **Passwortloses sudo via SSH-Agent** — `pam_ssh_agent_auth` für deploy-sicheres Rechtekonzept
- **AES-256-GCM Encryption at rest** — Tesla-OAuth-Token, TOTP-Secrets, Virtual-Key per AES-GCM verschlüsselt
- **Audit-Log** — Admin-Viewer für sicherheitsrelevante Ereignisse (CSV-Export, DSGVO-konform)
- **Fleet Telemetry Primär** — WebSocket-Streaming als bevorzugte Datenquelle, spart >95 % API-Budget
- **Vollbackup + Restore** — JSON-Export aller Tabellen, sicherheits-aware Restore mit Vor-Backup
- **GitHub Actions CI/CD** — gitleaks, OWASP-Dependency-Check, Auto-Deploy via SSH

### Verbessert
- Poller schaltet bei aktivem Fleet-Telemetry auf 1×/h-Heartbeat
- Automatische Nacht-Wartung (WAL-Checkpoint, VACUUM, Auto-Update)
- Service-Worker + PWA-Auto-Update — kein manueller Browser-Reload mehr

---

## [v1.x] — Frühere Versionen

Die initiale Einzelmandanten-Version enthielt:
- Dashboard, Fahrten, Laden, Batterie, Technik-Telemetrie
- Fahrtenbuch (BMF-konform) inkl. PDF-Export
- Steuerung (Klima, Türen, Laden, Sentry, Navigation)
- Wartungsintervalle + Betriebsbuch
- Push-Benachrichtigungen (Web Push)
- Mehrsprachigkeit (DE/EN/FR/ES/TR/EL)
- aWattar + Tibber-Integration (Dynamischer Tarif)
- Installierbare PWA (iOS, Android, Tesla-Browser)

---

*Versionierung folgt [Semantic Versioning](https://semver.org/lang/de/). Breaking changes → Major, neue Features → Minor, Bugfixes → Patch.*
