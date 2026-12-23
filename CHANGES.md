# Greenwoodruff Fork - Änderungsdokumentation

Dieses Dokument beschreibt alle Anpassungen, die im Fork `Greenwoodruff/connector-woocommerce3` gegenüber dem Original-Connector vorgenommen wurden.

**Basis:** JTL WooCommerce Connector Version 2.5.1
**Fork-Version:** 2.5.1.0 (4. Stelle = Fork-Revision)
**Fork erstellt:** Januar 2026
**PHP-Version:** 8.3 (bewusste Abweichung von upstream, das ab 2.4.4 PHP 8.4 verlangt — siehe [PHP 8.3 statt 8.4](#php-83-statt-84-bewusste-abweichung-von-upstream))

> **Versionierungskonvention:** Die Fork-Version ist immer `<upstream-version>.<fork-revision>`.
> Beispiel: JTL bringt 2.5.0 → nach dem Merge wird unsere Version `2.5.0.0`, der erste Fork-Fix danach `2.5.0.01`.
> Geändert wird in: `build-config.yaml` (Zeile 1), `woo-jtl-connector.php` (Plugin-Header), `readme.txt` (`Stable tag`), `README.md` und `CHANGES.md` (jeweils `Fork-Version`).

**WordPress Plugin-Ordner:** `woo-jtl-connector-camplorer` (fest, unabhängig von der Version)

---

## Einmaliger Wechsel vom Original-Plugin zu diesem Fork

Da der Plugin-Ordner von `woo-jtl-connector` auf `woo-jtl-connector-camplorer` wechselt, muss das alte Plugin einmalig ersetzt werden. **Wichtig:** Alle Einstellungen und Sync-Daten bleiben erhalten — solange das alte Plugin nicht über WordPress gelöscht wird.

### ⚠ Was beim Löschen über WordPress verloren geht

- **Deaktivieren:** löscht nur das Connector-Passwort (API-Token) — alles andere bleibt
- **Löschen (über WP-Admin):** löscht alle Einstellungen (`jtlconnector_*`) **und alle Link-Tabellen** (`jtl_connector_link_product`, `jtl_connector_link_order` etc.) — danach weiß JTL Wawi nicht mehr welche Produkte/Bestellungen schon synchronisiert sind → kompletter Neu-Abgleich nötig

### Sichere Vorgehensweise

1. Altes Plugin in WP-Admin **nur deaktivieren** — nicht auf "Löschen" klicken
2. Neuen ZIP (`woo-jtl-connector-camplorer-*.zip`) in WP-Admin hochladen und installieren
3. Neues Plugin aktivieren
4. Connector-Passwort (API-Token) neu eintragen — das ist das einzige was neu gesetzt werden muss
5. Alle anderen Einstellungen, Lieferzeiten und Konfigurationen sind automatisch wieder da

> Das alte (deaktivierte) Plugin kann dauerhaft im Plugins-Ordner stehen bleiben.
> Wer es trotzdem entfernen möchte: Ordner `woo-jtl-connector/` direkt per FTP oder SSH
> aus `wp-content/plugins/` löschen — dann läuft `uninstall.php` nicht und die Daten bleiben erhalten.

---

## ZIP erstellen

```bash
ROOT="<pfad-zum-repo>"
DIST="$ROOT/_dist_tmp/woo-jtl-connector-camplorer"
ZIP="$ROOT/woo-jtl-connector-camplorer-<version>.zip"

# 1. Dist-Ordner aufbauen
rm -rf "$DIST"
mkdir -p "$DIST/config" "$DIST/db" "$DIST/logs" "$DIST/plugins/JtlWooCommerceConnector" "$DIST/tmp"
for f in index.php woo-jtl-connector.php uninstall.php LICENSE CHANGELOG.md readme.txt build-config.yaml composer.json composer.lock; do
    [ -f "$ROOT/$f" ] && cp "$ROOT/$f" "$DIST/$f"
done
for f in config.json features.json.example .htaccess; do
    [ -f "$ROOT/config/$f" ] && cp "$ROOT/config/$f" "$DIST/config/$f"
done
[ -f "$ROOT/db/.htaccess" ]   && cp "$ROOT/db/.htaccess"   "$DIST/db/.htaccess"
[ -f "$ROOT/logs/.htaccess" ] && cp "$ROOT/logs/.htaccess" "$DIST/logs/.htaccess"
cp -r "$ROOT/includes" "$DIST/includes"
cp -r "$ROOT/src"      "$DIST/src"
# Seit 2.4.4 liegen die mitgelieferten Mini-Plugins unter plugins/JtlWooCommerceConnector/ (vorher plugins/jtl/).
# "/." kopiert den Inhalt - sonst entsteht ein verschachteltes plugins/JtlWooCommerceConnector/JtlWooCommerceConnector/.
cp -r "$ROOT/plugins/JtlWooCommerceConnector/." "$DIST/plugins/JtlWooCommerceConnector/"

# 2. Production-Dependencies installieren (kein dev-Ballast)
# composer.json legt die Plattform auf PHP 8.3.0 fest, composer.lock ist seit 2.4.4 eingecheckt.
# NICHT --ignore-platform-reqs verwenden: das würde auch die PHP-Version ignorieren und könnte
# Pakete installieren, die PHP 8.4 brauchen (=> Fatal Error auf dem 8.3-Server).
# Ignoriert werden nur PHP-Erweiterungen, die lokal fehlen (fileinfo, sqlite3, zip) - der Server hat sie.
cd "$DIST" && composer install --no-dev --no-interaction --prefer-dist --ignore-platform-req='ext-*'

# 2b. Kontrolle: Symfony muss 7.x sein (8.x braucht PHP 8.4)
grep -A1 '"name": "symfony/\(event-dispatcher\|finder\)"' "$DIST/vendor/composer/installed.json" | grep version

# 3. ZIP erstellen (woo-jtl-connector-camplorer/ als Top-Level-Ordner, Forward-Slashes fuer Linux)
powershell.exe -NoProfile -Command "
  Add-Type -AssemblyName System.IO.Compression
  Add-Type -AssemblyName System.IO.Compression.FileSystem
  \$src = '$ROOT/_dist_tmp'.Replace('/', '\')
  if (Test-Path '$ZIP') { Remove-Item -Force '$ZIP' }
  \$archive = [System.IO.Compression.ZipFile]::Open('$ZIP', [System.IO.Compression.ZipArchiveMode]::Create)
  Get-ChildItem -Path \$src -Recurse -File | ForEach-Object {
      \$rel = \$_.FullName.Substring(\$src.Length + 1).Replace('\', '/')
      [System.IO.Compression.ZipFileExtensions]::CreateEntryFromFile(\$archive, \$_.FullName, \$rel) | Out-Null
  }
  \$archive.Dispose()
"
```

> **Wichtig:** ZIP immer vom `_dist_tmp`-Ordner (Elternordner von `woo-jtl-connector-camplorer`) erstellen,
> damit WordPress beim Installieren `woo-jtl-connector-camplorer/` als Plugin-Ordner erkennt.

---

## Update-Strategie bei einer neuen JTL-Upstream-Version

```bash
git fetch upstream --tags
git switch -c merge/upstream-<version>
git merge --no-ff --no-commit <version>     # Tag des Upstream-Releases, z. B. 2.4.4
```

> **Tipp:** Vorab lässt sich ohne Änderung am Arbeitsverzeichnis prüfen, welche Dateien in Konflikt geraten:
> `git merge-tree --write-tree --name-only master <version>`

Git löst Merge-Konflikte automatisch; betroffene Dateien mit Konflikten anzeigen:

```bash
git diff --name-only --diff-filter=U
```

Alle Fork-Änderungen sind im Code mit Markern gekennzeichnet:
- Neue Blöcke: `// FORK ADDITION (PR #N):` … `// END FORK ADDITION`
- Fixes an bestehenden Zeilen: `// FORK FIX (PR #N):` … `// END FORK FIX`
- Entfernter Code (PR #1): kein Marker möglich — laut Tabelle unten und CHANGES.md manuell prüfen

Nach dem Merge alle Marker-Blöcke prüfen:

```bash
git diff upstream/master..HEAD -- src/Controllers/Product/ProductDeliveryTimeController.php
git diff upstream/master..HEAD -- src/Utilities/SqlTraits/CustomerOrderTrait.php
```

**Pflicht-Check: Marker-Anzahl je Datei vor und nach dem Merge vergleichen.** Weicht eine Zahl ab,
ist beim Merge Fork-Code verloren gegangen (so passiert beim 2.4.2-Merge, siehe Fork-Revision 2.4.2.02):

```bash
BASE=$(git merge-base master <version>)
for f in $(git diff --name-only $BASE master); do
  a=$(git show master:$f 2>/dev/null | grep -c "FORK "); b=$(grep -c "FORK " $f 2>/dev/null)
  echo "$f  master=$a  jetzt=$b"
done
```

**Pflicht-Check: PHP 8.3.** Upstream verlangt seit 2.4.4 PHP 8.4, der Fork bleibt auf 8.3
(siehe [PHP 8.3 statt 8.4](#php-83-statt-84-bewusste-abweichung-von-upstream)). Nach jedem Merge:

1. `Requires PHP: 8.3` in `woo-jtl-connector.php` und `readme.txt` (upstream überschreibt das ggf. ohne Konflikt!).
2. `composer.json`: `"php": ">=8.3"` und `config.platform.php: "8.3.0"`.
3. `composer.lock`: kein Paket darf PHP 8.4+ verlangen. Hat upstream die Lock-Datei geändert, nur die
   betroffenen Pakete gezielt neu auflösen (kein volles `composer update`, sonst ändern sich auch
   `jtl/connector` & Co.):
   ```bash
   composer update <paket1> <paket2> --with-all-dependencies --no-install --ignore-platform-req='ext-*'
   ```
   Prüfen, welche Pakete PHP 8.4+ verlangen:
   ```bash
   python -c "import json;d=json.load(open('composer.lock'));[print(p['name'],p['version'],p['require']['php']) for s in ('packages','packages-dev') for p in d[s] if any(v in p.get('require',{}).get('php','') for v in ('8.4','8.5'))]"
   ```
4. CI-Workflows (`.github/workflows/*.yaml`): PHP-Version / Docker-Image auf 8.3.
5. Tests mit PHP-8.4-spezifischen Erwartungen (z. B. `round()`-Ergebnisse) versionsabhängig machen.

### Checkliste der zu prüfenden Dateien nach einem Upstream-Merge

| Datei | PR | Marker im Code |
|---|---|---|
| `src/Controllers/ProductController.php` | #1, #9 | ⚠ #1: kein Marker (Code entfernt); #9: `FORK FIX (PR #9)` |
| `src/Integrations/Plugins/PerfectWooCommerceBrands/PerfectWooCommerceBrands.php` | #2 | `FORK ADDITION (PR #2)` |
| `src/Utilities/SupportedPlugins.php` | #2 | `FORK ADDITION (PR #2)` |
| `woo-jtl-connector.php` | #3 | `FORK ADDITION (PR #3)` |
| `src/Controllers/Product/ProductManufacturerController.php` | #4 | `FORK ADDITION (PR #4)` |
| `src/Utilities/Config.php` | #5, #8 | `FORK ADDITION` |
| `includes/JtlConnectorAdmin.php` | #5, #8 | `FORK ADDITION` |
| `src/Controllers/Product/ProductDeliveryTimeController.php` | #5, #8, #10, #11, #12 | `FORK ADDITION` |
| `src/Controllers/ManufacturerController.php` | #6 | `FORK ADDITION (PR #6)` |
| `src/Utilities/SqlTraits/CustomerOrderTrait.php` | #7 | `FORK FIX (PR #7)` |
| `src/Controllers/ProductStockLevelController.php` | Bestandsabgleich-Fix, #11 | `FORK ADDITION` |
| `src/Controllers/Order/CustomerOrderItemController.php` | #13 | ⚠ kein Marker — Block mit `get_formatted_meta_data()` muss erhalten bleiben |
| `composer.json`, `composer.lock` | PHP 8.3 | kein Marker möglich (JSON) — siehe Pflicht-Check PHP 8.3 |
| `.github/workflows/ci.yaml` | PHP 8.3, Fork-CI | `FORK FIX` (setup-php statt privatem JTL-Image) + PHP-Version 8.3 |
| `.github/workflows/plugin-check.yaml`, `build-and-deploy.yaml` | PHP 8.3 | kein Marker — PHP-Version 8.3 statt 8.4 |
| `tests/src/Controllers/Order/CustomerOrderItemTest.php` | PHP 8.3 | `FORK FIX (PHP 8.3)` |

**PR #1 (ACF) manuell prüfen:** In `src/Controllers/ProductController.php` darf kein Aufruf von `ProductAdvancedCustomFieldsController` stehen (weder im Pull- noch im Push-Abschnitt).

---

## Merge-Historie

### Upstream 2.4.5 (November 2026)

Merge des Upstream-Tags `2.4.5` in den Fork über den Integrationsbranch `merge/upstream-2.4.5`.
Fork-Version **2.4.5.0**. Reines Sicherheitsupdate, **dringend**: Die Lücken stecken in allen
früheren Fork-Versionen, auch in der live laufenden 2.4.2.04 und der nie ausgerollten 2.4.4.01.

#### Was upstream mitbringt

- **Sicherheit (CVE-2026-78193):** SQL-Injection **ohne Anmeldung** in den Endpunkten für Primärschlüssel-Zuordnung
  und Checksummen (`ChecksumLoader.php`, `PrimaryKeyMapper.php`, `PrimaryKeyMappingTrait.php`).
- **Sicherheit:** beliebiger Datei-Upload **ohne Anmeldung** über `image.push`. `ImageController` schreibt jetzt
  nur noch echte Bilddateien (jpg/jpeg/jpe, png, gif, bmp, webp, tif/tiff, ico, avif). Der Inhalt wird per
  `getimagesize()` geprüft und muss zur Dateiendung passen. **Folge für camplorer:** Ist ein Bild in der Wawi
  mit falscher Endung hinterlegt (z. B. eine PNG als `.jpg`), wird es abgelehnt. Das bisherige Bild bleibt
  dann erhalten, und im Connector-Log steht `Rejected image push for foreign key …`.
- Neue Sicherheitstests unter `tests/src/Security/`.

Keine Änderungen an `composer.json`, `composer.lock` oder CI. Der neue Code nutzt nichts, was PHP 8.4 voraussetzt
(typisierte Klassenkonstanten gibt es seit 8.3, `getimagesize()` gehört zum PHP-Kern).

#### Konflikte und Auflösung

Nur die drei Versionsdateien, wie bei 2.4.4. Keine der von 2.4.5 geänderten Dateien enthält Fork-Code, die
Marker-Anzahl ist je Datei unverändert.

| Datei | Konflikt | Auflösung |
|---|---|---|
| `build-config.yaml` | Version | `2.4.5.0` |
| `readme.txt` | `Stable tag` | `2.4.5.0` (`Requires PHP` blieb ohne Konflikt auf **8.3**) |
| `woo-jtl-connector.php` | Version / `Requires PHP` | `2.4.5.0` / **8.3** |

#### Prüfung

- PHPUnit: **227 Tests grün** (lokal PHP 8.5 mit `-d extension=sqlite3`).
- phpcs: keine Befunde außer den bekannten CRLF-Artefakten der Windows-Arbeitskopie.
- phpstan: `[OK] No errors`. **Lokal** stürzt `composer run phpstan` mit dem PHP-Standardlimit von 128M ab
  (`reached configured PHP memory limit`); mit `--memory-limit=-1` läuft es durch. Die CI ruft phpstan
  bereits mit `--memory-limit=2G` auf.
- **GitHub-CI:** Der erste Lauf (`44040051743`) scheiterte nur am WordPress Plugin Check. Dessen neueste Version
  hat eine neue Regel `plugin_header_tested_up_to_not_allowed`: `Tested up to` darf nur noch in `readme.txt`
  stehen. Die Zeile wurde aus dem Plugin-Header von `woo-jtl-connector.php` entfernt. WordPress liest den Wert
  ohnehin nur aus der readme, und `WC tested up to` bleibt im Header, weil WooCommerce ihn von dort liest.
  Upstream hat das bis 2.5.0 noch nicht angepasst, beim nächsten Merge kann die Zeile also wieder als Konflikt
  auftauchen. Danach war die CI komplett grün (Lauf `44040774328`, u. a. **PHPUnit unter PHP 8.3**).
- Der ZIP `woo-jtl-connector-camplorer-2.4.5.0.zip` entstand vor dieser Header-Korrektur. Funktional macht das
  keinen Unterschied.

### Upstream 2.5.0 (November 2026)

Merge des Upstream-Tags `2.5.0` auf Basis von 2.4.5.0 über den Integrationsbranch `merge/upstream-2.5.0`.
Fork-Version **2.5.0.0**. Großes Update: neuer Connector-Core und neue Hauptversionen der Bibliotheken.

#### Was upstream mitbringt

- **Sicherheit (CO-3671):** Connector-Core `jtl/connector` **6.0.1** (vorher `dev-master` 5.x). Jede Anfrage wird
  authentifiziert, bevor die Methode aufgelöst wird. Die Anmeldung ließ sich vorher mit einem **leeren
  `jtlauth`-Parameter umgehen**. Fehlerantworten enthalten keine Stacktraces, Exception-Details oder Serverpfade mehr.
- **Sicherheit (CO-3667):** SQL-Injection beim Zahlungsabgleich von Statusänderungen (`StatusChangeController`).
- **Sicherheit (CO-3668):** gespeichertes XSS über Beschreibungen von Produkten, Kategorien und Herstellern. Der
  Connector schaltet den WordPress-HTML-Filter (kses) beim Speichern nicht mehr ab (`ProductController`,
  `CategoryController`, `ManufacturerController`, `PerfectWooCommerceBrands`). Variantenbeschreibungen laufen
  durch `wp_kses_post()`. **Folge:** `<iframe>`, `<script>`, `<style>` usw. werden aus Beschreibungen aus der Wawi
  entfernt. Für Kategorie- und Herstellerbeschreibungen gilt der strengere Begriffsfilter, der nur Inline-Tags wie
  `strong`, `em` und `a` zulässt. **Bei camplorer geprüft (17.11.2026), ohne Auswirkung:** Produktbeschreibungen
  enthalten kein `iframe`/`script`/`style`, YouTube-Videos stehen als einfache URL im Text (oEmbed), und die
  Kategorie- und Markenbeschreibungen sind leer oder reiner Text.
- **CO-3661:** Das Datenbank-Update läuft nur noch nach einem Plugin-Update statt bei jedem Admin-Aufruf
  (`version_compare` gegen `build-config.yaml`; funktioniert auch mit vierstelligen Fork-Versionen).
- **CO-3660:** USt-IdNr. und Anrede von Bestellungen mit HPOS und Germanized Pro.
- Leere Datei im Bildarchiv bricht den Bild-Push nicht mehr ab.
- Bibliotheken: PHP-DI 7, Monolog 3, Symfony 7.4, Doctrine DBAL 4, `psr/log` 3. Eigene Erweiterungen mit
  `@Inject`-Annotationen müssten auf `#[Inject]` umgestellt werden. Im Fork-Code gibt es keine.

#### Konflikte und Auflösung

Probelauf mit `git merge-tree`: 8 Konflikte. Die Marker-Anzahl ist je Datei unverändert. Die automatisch
zusammengeführten Fork-Dateien `includes/JtlConnectorAdmin.php`, `ManufacturerController.php` und
`PerfectWooCommerceBrands.php` enthalten upstream nur den Versions-Check bzw. das Entfernen der kses-Abschaltung,
keine Fork-Zeilen.

| Datei | Konflikt | Auflösung |
|---|---|---|
| `src/Controllers/ProductController.php` | Upstream entfernt `remove_filter(…kses…)`, Fork hat den ACF-Aufruf entfernt (PR #1) | **beides weg**: kein Abschalten von kses, kein `ProductAdvancedCustomFieldsController` |
| `composer.json` | `php` / `jtl/connector` | `"php": ">=8.3"`, `"jtl/connector": "^6.0.1"` (`psr/log: ^3.0` ohne Konflikt übernommen) |
| `composer.lock` | komplett | Upstream-Lock übernommen, dann nur die zwei Pakete mit PHP ≥ 8.4 gezielt neu aufgelöst: `doctrine/instantiator` 2.1.0 → **2.0.0**, `symfony/string` v8.0.15 → **v7.4.22**. `platform-overrides` = 8.3.0. Alle anderen Versionen sind identisch mit upstream. |
| `.github/workflows/ci.yaml` | PHPUnit-Matrix (upstream `8.4`, `8.5`) | Fork: nur `8.3` |
| `.github/copilot-instructions.md` | Beschreibung, CI, Workflow-Tabelle | Fork-Fassung behalten |
| `build-config.yaml`, `readme.txt` | Version | `2.5.0.0` |
| `woo-jtl-connector.php` | Version / `Requires PHP` | `2.5.0.0` / **8.3**; `Tested up to` entfernt (siehe 2.4.5) |

Wichtige Versionen im Lock: `jtl/connector` 6.0.1 (verlangt PHP ≥ 8.3), `php-di/php-di` 7.1.1, `monolog/monolog` 3.12.1,
`doctrine/dbal` 4.5.0, `symfony/event-dispatcher` v7.4.17, `symfony/finder` v7.4.23, `symfony/yaml` v6.4.50.

#### Prüfung

- PHPUnit: **280 Tests grün** (lokal PHP 8.5).
- phpcs: keine Befunde außer CRLF-Artefakten. phpstan: `[OK] No errors`.
- **GitHub-CI komplett grün** (Lauf `44041426933`): status-check (phpcs + phpstan), **PHPUnit unter PHP 8.3**,
  WordPress Plugin Check, actionlint, shellcheck.
- ZIP `woo-jtl-connector-camplorer-2.5.0.0.zip`: Im `vendor/` verlangt kein Paket PHP ≥ 8.4.
- **Nicht getestet:** ein echter Abgleich mit der Wawi gegen den neuen Core 6. Die Unit-Tests decken den
  Request-Ablauf (Anmeldung, Session, RPC) nicht vollständig ab. Den ersten Abgleich nach dem Einspielen deshalb
  beobachten (Connector-Log, Wawi-Abgleichsprotokoll).

### Upstream 2.5.1 (Dezember 2026)

Merge des Upstream-Tags `2.5.1` auf Basis von 2.5.0.0 über den Branch `merge/upstream-2.5.1`.
Fork-Version **2.5.1.0**. Reines Sicherheitsupdate.

- **Sicherheit (CVE-2026-149603):** `symfony/http-foundation` 7.4.23 → **7.4.27**, neu dazu `symfony/polyfill-php83` 1.44.1.
- Kein geänderter Connector-Code. Konflikte nur in `build-config.yaml`, `readme.txt` und `woo-jtl-connector.php`
  (Version `2.5.1.0`, `Requires PHP` bleibt **8.3**, `Tested up to: 7.2` nur in der readme).
- Upstream bringt jetzt eine eigene `AGENTS.md` mit, `CLAUDE.md` verweist darauf.

#### Prüfung

- PHPUnit: **280 Tests grün** unter PHP 8.5.3 und 8.4.29 (Live-Version). phpstan `[OK]`, phpcs ohne Befund (ohne CRLF-Regel).
- `composer audit`: keine bekannten Lücken. Kein Paket verlangt PHP ≥ 8.4. Marker-Anzahl je Datei unverändert.
- ZIP gegen 2.5.0.0 verglichen: nur `http-foundation`, `polyfill-php83`, Composer-Verzeichnis und Versionsdateien weichen ab.
- PHP 8.3 prüft die GitHub-CI. **Nicht getestet:** ein echter Abgleich mit der Wawi gegen Core 6.

### Fork-Revision 2.4.4.01 (Oktober 2026)

**Fork-CI auf GitHub lauffähig gemacht.** Keine funktionale Änderung am Plugin.

#### Problem

Die CI auf GitHub war für den Fork seit mindestens Juli 2026 bei jedem Push rot, ohne dass Code geprüft wurde:

- Der Job `status-check` (phpcs + phpstan) läuft upstream im **privaten** Docker-Image
  `ghcr.io/jtl-software/connector-utils-ci-docker/php/cli`. Der Fork darf es nicht laden
  (`Error response from daemon: denied`), der Job bricht schon bei „Initialize containers" ab.
- PHPUnit und der WordPress Plugin Check hängen per `needs:` von diesem Job ab und wurden deshalb übersprungen.
- Selbst mit funktionierendem Image wäre der Job rot geblieben: Im Fork-Code standen
  17 phpcs- und 7 phpstan-Befunde (siehe Prüfung beim 2.4.4-Merge).

Folge: Ein Regress wie beim 2.4.2-Merge (siehe Fork-Revision 2.4.2.02) wäre nicht aufgefallen. Und es gab
keinen einzigen Testlauf unter PHP 8.3 — lokal ist nur PHP 8.5 installiert.

#### Lösung

- **`.github/workflows/ci.yaml`** (`FORK FIX`): `status-check` nutzt statt des privaten Images die
  öffentliche Action `shivammathur/setup-php` (PHP 8.3, Erweiterungen fileinfo/sqlite3/zip) — wie der
  PHPUnit-Job es upstream schon tut. Der PHPUnit-Job bekommt dieselben Erweiterungen explizit
  (die Session-Tests aus 2.4.3 brauchen sqlite3).
- **phpcs** (17 automatisch behebbare Befunde, per `phpcbf`): Ausrichtung von `=` in
  `Config.php`, `ProductDeliveryTimeController.php`, `ProductController.php`; native Typen für die
  Konstanten `ON_REQUEST_SUPPLIER_DELIVERY_TIME` / `ON_REQUEST_SORT_VALUE` (`private const int`, ab PHP 8.3).
  Dazu eine zu lange Kommentarzeile in `CustomerOrderTrait.php` (PR #7) umbrochen.
- **phpstan** (7 Befunde):
  - `ManufacturerController.php` (PR #6): Die Prüfung `$newTerm instanceof \WP_Term` war wirkungslos —
    `wp_insert_term()` liefert nie ein `WP_Term`, sondern ein ID-Array oder `WP_Error`. Der Hersteller
    wurde also schon bisher immer per Slug nachgeladen; jetzt steht das auch so im Code.
  - `ProductStockLevelController.php` (Bestandsabgleich-Fix) und `ProductDeliveryTimeController.php`
    (PR #11, `aggregateMasterDeliveryTime()`): Post-Meta-Werte (`mixed`) werden nicht mehr blind
    gecastet, sondern geprüft (`is_numeric()` / `is_string()`). Für alle real vorkommenden Werte ist das
    Ergebnis identisch (leer → `0` bzw. `''`).
- **WordPress Plugin Check** (lief auf dem Fork zum ersten Mal, 18 Fehler, alle in den Fork-Einstellungen
  für Lieferzeiten in `includes/JtlConnectorAdmin.php`, PR #5/#8/#10/#12):
  - Textdomain als Konstante `JTLWCC_TEXT_DOMAIN` statt als Literal `'woo-jtl-connector'` → auf das Literal
    umgestellt (wie upstream).
  - Übersetzbare Texte waren per `.` / `PHP_EOL` zusammengesetzt → jetzt je ein einzelnes String-Literal
    (über mehrere Zeilen, wie upstream). Die Texte werden als HTML ausgegeben, wo Zeilenumbrüche zusammenfallen —
    die Anzeige im Admin bleibt gleich.
  - `readme.txt`: Titel heißt jetzt wie im Plugin-Header `JTL-Connector for WooCommerce [Camplorer]`
    (Warnung `mismatched_plugin_name`).
- Fork-Version auf **2.4.4.01** angehoben (in `build-config.yaml`, `woo-jtl-connector.php`, `readme.txt`, `README.md`, `CHANGES.md`).

#### Prüfung

- Lokal: phpcs ohne Befunde, phpstan `[OK] No errors`, PHPUnit 178 Tests grün.
- **GitHub-CI komplett grün** (Lauf `38415384017` auf `ci/fork-ci-reparieren`): status-check (phpcs + phpstan),
  **PHPUnit unter PHP 8.3** (damit ist auch die Rundungs-Erwartung `7.79` für PHP 8.3 bestätigt),
  WordPress Plugin Check, actionlint, shellcheck.
- Einziger verbleibender Plugin-Check-Hinweis: Warnung `unexpected_markdown_file` für `CHANGES.md` im
  Repo-Root. Unkritisch — der Check prüft das Repo, ins ZIP kommt `CHANGES.md` nicht.
- Lokal meldet `composer run phpcs:wp` zusätzlich 7 Fehler „Hook names … should start with the plugin prefix"
  (`woocommerce_settings_jtlconnector`) und 6 Warnungen in `Db.php`. Beides ist unveränderter Upstream-Code und
  wird vom Plugin Check auf GitHub nicht beanstandet.
- **Fallstrick:** Der Plugin Check vergleicht `Stable tag` (`readme.txt`) mit `Version` (Plugin-Header) und
  schlägt bei Abweichung fehl. Versionsnummern immer in **einem** Commit in allen fünf Dateien ändern.

### Upstream 2.4.4 (Oktober 2026)

Merge des Upstream-Tags `2.4.4` (enthält auch 2.4.3) in den Fork über den Integrationsbranch `merge/upstream-2.4.4`.
Fork-Version **2.4.4.0**.

#### Was upstream mitbringt

**2.4.3 (August 2026)**
- **Sicherheit (CO-3586/CO-3583):** neuer Connector-Core, Session-Tokens werden mit SHA-256 gehasht.
- **Sicherheit (CO-3614):** Schutz gegen Wiederverwendung (Replay) von Sessions — neuer
  `src/Session/AuthenticatedSqliteSessionHandler.php`, eingebunden in `includes/JtlConnector.php`;
  Sessions liegen unter `<plugin>/var/` (Plugin-Ordner muss beschreibbar sein, ist er bereits wegen `logs/`/`db/`).
  Außerdem verweigert `CustomerController` beim Kunden-Push Änderungen an privilegierten WP-Konten
  (alles mit mehr Rechten als ein normaler Kunde: Admin, Shop-Manager, Redakteur, Autor …) und lässt über
  Kundengruppen keine solchen Rollen mehr zuweisen. **Folge für camplorer:** Ist ein Mitarbeiter-Konto
  (z. B. Admin) in der Wawi als Kunde geführt, werden Wawi-Änderungen an diesem Konto übersprungen —
  im Connector-Log als `Rejected customer push targeting a protected (privileged) user account` sichtbar.
- CO-3161 unterschiedliche Kundensprachen, CO-3308 SEO-URL bleibt beim Update erhalten,
  CO-3262/CO-3095 neue WPML-Plugin-Namen, CO-3283 Übersetzungen beim Produkt-Löschen entfernen.
- WordPress-Plugin-Check-Fixes (u. a. `$loader` → `$jtlwcc_loader`, `is_plugin_active()` statt
  `active_plugins`-Filter, `load_plugin_textdomain` entfernt — hatte nie gewirkt, da nur `.po`-Dateien
  mit abweichendem Namen `jtlconnector-*.po` vorhanden sind).

**2.4.4 (Oktober 2026)**
- **CO-3606:** German Market — Garantie-Label (EU-GARAN) wird in den Shop übertragen
  (`ProductGermanMarketFieldsController`, `ProductAttrController`). **Für camplorer relevant**, da
  German Market 4.1 aktiv ist.
- **CO-3605:** Germanized — Garantiedauer (EU-GARAN, ab Germanized 4.1). Bei camplorer nicht aktiv.
- **CO-3573:** GPSR-EU-Adresse wird gelöscht, wenn in der Wawi die verantwortliche Person entfernt wird.

**Struktur / Build**
- Mini-Plugins umgezogen: `plugins/jtl/…` → `plugins/JtlWooCommerceConnector/Plugins/…`
  (ZIP-Anleitung oben angepasst).
- `composer.lock` ist jetzt eingecheckt (vorher in `.gitignore`); `.claude/`, `var/`, `.phpunit.cache/` sind jetzt ignoriert.
- CI umgebaut: `check.yaml` → `ci.yaml`, neu `plugin-check.yaml` (WordPress Plugin Check);
  `auto-draft-pr.yaml`, `lint-actions.yaml`, `lint-scripts.yaml` entfernt. Neues Composer-Script `phpcs:wp`.

#### Konflikte und Auflösung

Probelauf vorab mit `git merge-tree` — nur **3 Konflikte**, alle Fork-Marker haben den Automerge überlebt
(Marker-Anzahl je Datei vorher/nachher identisch; Fork-Dateien ohne Upstream-Änderung byte-gleich mit `master`).

| Datei | Konflikt | Auflösung |
|---|---|---|
| `build-config.yaml` | Version | `2.4.4.0` |
| `readme.txt` | `Stable tag` | `2.4.4.0`; zusätzlich `Requires PHP` (ohne Konflikt auf 8.4 gesetzt) zurück auf **8.3** |
| `woo-jtl-connector.php` | Version / `Requires PHP` | `2.4.4.0` / **8.3** |
| `woo-jtl-connector.php` | Autoloader | Fork-Struktur (PR #3: `elseif` + Hinweis bei fehlendem `vendor/`) behalten, aber Upstream-Variablenname `$jtlwcc_loader` übernommen. Ohne diese Anpassung wäre `$jtlwcc_loader` in den Folgezeilen undefiniert gewesen. |

`includes/JtlConnectorAdmin.php` und `src/Controllers/ProductController.php` wurden von beiden Seiten
geändert und automatisch zusammengeführt; die Upstream-Änderungen betreffen dort nur phpcs-Kommentare /
WP-Plugin-Check-Anpassungen, keine Fork-Zeilen.

#### Fork-Abweichungen in diesem Merge (PHP 8.3)

Siehe [PHP 8.3 statt 8.4](#php-83-statt-84-bewusste-abweichung-von-upstream).

#### Prüfung

- PHPUnit: **178 Tests grün** (lokal PHP 8.5 mit `-d extension=sqlite3`; die neuen Session-Tests brauchen sqlite3).
- phpcs / phpstan: keine neuen Befunde durch den Merge. Bestehende Befunde (phpcs: 17 in
  `Config.php`, `ProductDeliveryTimeController.php`, `ProductController.php`, `CustomerOrderTrait.php`;
  phpstan: 7 „Cannot cast mixed" / instanceof in Fork-Dateien) stammen aus Fork-Code und waren
  bereits auf `master` vorhanden. **Behoben in Fork-Revision 2.4.4.01.**
- Hinweis lokal (Windows, `core.autocrlf=true`): phpcs meldet `End of line character is invalid`
  für CRLF-Arbeitskopien — reines Arbeitskopie-Artefakt, im Repo liegen LF-Zeilenenden.

> Das bekannte Problem aus 2.4.2 (`symfony/yaml: ^6.4` in `composer.json`, aber `v3.4.47` im Lock)
> ist **erledigt**: die eingecheckte `composer.lock` enthält `symfony/yaml v6.4.47`. Der frühere
> Workaround beim ZIP-Build (Constraint im Dist-Ordner auf `^3.4` setzen) entfällt.

### PHP 8.3 statt 8.4 (bewusste Abweichung von upstream)

**Hintergrund:** Upstream 2.4.4 setzt PHP 8.4 voraus (Commit `a92d68b`). camplorer.de läuft auf
PHP 8.3.35; entschieden wurde am 13.10.2026, auf 8.3 zu bleiben.

**Warum das geht:** Der Connector-Quellcode selbst nutzt keine PHP-8.4-Syntax. Die 8.4-Pflicht kam
nur über die Lock-Datei: drei Pakete wurden in Versionen festgeschrieben, die PHP 8.4 verlangen.

**Warum es nötig ist:** Mit der Upstream-Lock-Datei würden `symfony/event-dispatcher` und
`symfony/finder` v8 installiert — auf PHP 8.3 ein Fatal Error beim Laden des Plugins. Die alte
ZIP-Anleitung nutzte `--ignore-platform-reqs` und hätte das nicht verhindert.

**Änderungen gegenüber upstream:**

| Datei | Upstream 2.4.4 | Fork |
|---|---|---|
| `composer.json` `require.php` | `>=8.4` | `>=8.3` |
| `composer.json` `config.platform.php` | `8.4.0` | `8.3.0` |
| `composer.lock` `doctrine/instantiator` | 2.1.0 | 2.0.0 |
| `composer.lock` `symfony/event-dispatcher` | v8.0.15 | v7.4.17 |
| `composer.lock` `symfony/finder` | v8.0.14 | v7.4.20 |
| `woo-jtl-connector.php` / `readme.txt` `Requires PHP` | 8.4 | 8.3 |
| CI (`ci.yaml`, `plugin-check.yaml`, `build-and-deploy.yaml`) | PHP 8.4 | PHP 8.3 |
| `tests/…/CustomerOrderItemTest.php` | erwartet `7.78` | `7.78` ab PHP 8.4, `7.79` unter 8.3 |

Alle übrigen Pakete in `composer.lock` (inkl. `jtl/connector`) sind identisch mit upstream. Erzeugt mit:

```bash
composer update doctrine/instantiator symfony/event-dispatcher symfony/finder \
  --with-all-dependencies --no-install --ignore-platform-req='ext-*'
```

**Zum Test:** PHP 8.4 hat `round()` neu implementiert. Für den Datensatz (4.1234 / 4.4444) liefert
8.3 `7.79`, 8.4 `7.78` (siehe Upstream-Commit `eb546e6`). Das ist ein Rundungs-Grenzfall der Testdaten,
keine Funktionsänderung für den Shop.

**Später auf PHP 8.4 umsteigen:** Server umstellen, dann die Tabelle oben rückgängig machen
(Upstream-Stand von `composer.json`/`composer.lock`/CI/Test übernehmen) und neues ZIP bauen.

### Fork-Revision 2.4.2.04 (Juli 2026)

**Korrektur zu PR #13:** Der in 2.4.2.03 ausgelieferte erste Fix (Positionsname aus `$product->get_name()` der Variante) hat sich im Praxistest als wirkungslos erwiesen — `WC_Product_Variation::get_name()` liefert nur den rohen `post_title`, WooCommerce hängt die Attribute dort nicht automatisch an. Die Variationsangabe wird jetzt stattdessen aus den am Bestellzeitpunkt an der Auftragsposition gespeicherten Metadaten gelesen (`WC_Order_Item_Product::get_formatted_meta_data()`) — dieselbe Quelle, die auch die Bestell-Mail für die „Farbe: ..."-Zeile nutzt. Details siehe [PR #13](#pr-13-variationsfarbe-auf-auftragsposition-wiederherstellen).

- Fork-Version auf **2.4.2.04** angehoben (in `build-config.yaml`, `woo-jtl-connector.php`, `readme.txt`, `README.md`, `CHANGES.md`).

### Fork-Revision 2.4.2.03 (Juli 2026)

- **PR #13:** Bei Variationsartikeln fehlte auf der importierten Auftragsposition der gewählte Variationswert (z. B. Farbe) — der Packer sah auf dem Lieferschein nur den Namen des Vaterartikels. Ursache und Fix siehe [PR #13](#pr-13-variationsfarbe-auf-auftragsposition-wiederherstellen).
- Fork-Version auf **2.4.2.03** angehoben (in `build-config.yaml`, `woo-jtl-connector.php`, `readme.txt`, `README.md`, `CHANGES.md`).

### Fork-Revision 2.4.2.02 (Juli 2026)

**Hotfix:** Behebt einen fatalen Fehler beim Produkt-Push von variablen Artikeln.

#### Problem

Der Onlineshop-Abgleich brach bei variablen Produkten (Varianten) ab mit:

```
Call to undefined method ProductDeliveryTimeController::aggregateMasterDeliveryTime()
```

**Ursache:** Der Upstream-2.4.2-Merge hat `src/Controllers/Product/ProductDeliveryTimeController.php`
auf die Upstream-Version zurückgesetzt und dabei **alle PR-#11-Ergänzungen in dieser einen Datei**
verworfen (`aggregateMasterDeliveryTime()`, `assignDeliveryTimeTerm()`, die Sortier-Metas). PR #12
wurde anschließend auf dieser zurückgesetzten Datei aufgebaut, ohne dass das Fehlen auffiel — die
PR-#11-Aufrufe in `ProductController.php` und `ProductStockLevelController.php` blieben jedoch
bestehen. Ergebnis: aufgerufene Methode existierte nicht mehr → Fatal Error bei jedem Varianten-Push.

**Zweiter, stiller Defekt:** Derselbe Reset entfernte auch das Persistieren von
`_jtl_next_available_inflow_date` und `_jtl_available_from` in `pushData()`. Der Bestandsabgleich
(`ProductStockLevelController`) liest diese Metas weiterhin — sie waren also immer leer, wodurch
zulaufbasierte Lieferzeiten beim reinen Bestandsabgleich fälschlich auf „auf Anfrage" zurückfielen.

#### Lösung

- Die verworfene PR-#11-Infrastruktur in die aktuelle (PR-#12-)Datei zurückgeführt und mit der
  `shouldShowOnRequest()`-Verbesserung aus PR #12 zusammengeführt (letztere ist eine Obermenge der
  ursprünglichen 999-Prüfung und bleibt erhalten):
  - `aggregateMasterDeliveryTime()` und `assignDeliveryTimeTerm()` wiederhergestellt,
  - Sortier-Metas `_jtl_delivery_time_days` / `_jtl_delivery_time_string` (inkl. `$sortDays` je Zweig,
    Konstante `ON_REQUEST_SORT_VALUE`),
  - Persistenz von `_jtl_next_available_inflow_date` / `_jtl_available_from` wiederhergestellt.
- **Lehre:** Der in dieser Datei dokumentierte Post-Merge-Check
  (`git diff upstream/master..HEAD -- src/Controllers/Product/ProductDeliveryTimeController.php`)
  hätte den Regress erkannt und wurde beim 2.4.2-Merge nicht ausgeführt.
- Fork-Version auf **2.4.2.02** angehoben (in `build-config.yaml`, `woo-jtl-connector.php`,
  `readme.txt`, `README.md`, `CHANGES.md`).

### Fork-Revision 2.4.2.01 (Juli 2026)

Erste funktionale Fork-Revision auf Basis des 2.4.2-Merges.

- **PR #12:** Ist im JTL für einen (nicht auf Lager befindlichen) Artikel **keine Lieferzeit** hinterlegt, zeigt der Shop jetzt den konfigurierten Text **"auf Anfrage"** statt einer „0-Tage"-Lieferzeit — analog zum 999-Sentinel aus PR #10.
- Fork-Version auf **2.4.2.01** angehoben (in `build-config.yaml`, `woo-jtl-connector.php`, `readme.txt`, `README.md`, `CHANGES.md`).

### Upstream 2.4.2 (Juli 2026)

Merge von `upstream/master` (Tag `2.4.2`) in den Fork über den Integrationsbranch `merge/upstream-2.4.2`.

- **47 Upstream-Commits** übernommen: Security-Updates (SQL-Injection-Fixes CO-2305/CO-3478, neuer `AuthorizationTest`), WPML-Verbesserungen, CI-Migration von GitLab auf GitHub Actions.
- Nur **2 echte Konflikte** (`woo-jtl-connector.php`, `build-config.yaml`), beide aufgelöst; alle Fork-Marker haben den Automerge überlebt.
- Fork-Version auf **2.4.2.0** angehoben (in `build-config.yaml`, `woo-jtl-connector.php`, `readme.txt`, `README.md`).

> **⚠ Bekanntes Upstream-Problem in 2.4.2:** `composer.json` fordert `symfony/yaml: ^6.4`,
> aber `composer.lock` und das laufende `vendor/` nutzen `v3.4.47`. Ein `composer install --no-dev`
> bricht deshalb ab. Bewusst **nicht** gefixt, um nicht von upstream abzuweichen — beim ZIP-Build
> im Dist-Ordner temporär auf `^3.4` setzen (siehe Abschnitt „ZIP erstellen").

---

## Übersicht der Änderungen

| PR | Änderung | Commit |
|----|----------|--------|
| #1 | ACF-Synchronisation deaktiviert | `0f493e3` |
| #2 | Perfect WooCommerce Brands immer aktiv | `e26e96c` |
| #3 | Vendor/Autoload Fehlerbehandlung | `6594bfd` |
| #4 | PWB-Brand Sync Fix (Manufacturer Lookup) | `9a3ca54` |
| #5 | Individuelle Lieferzeit für Lagerware | `bd099bc` |
| #6 | Manufacturer Push TypeError-Fix | `593dd17` |
| #7 | Bestellungs-Sync Zeitzonenfehler Fix | `bbfb6e6` |
| #8 | "Erscheint am" als Lieferzeit in WooCommerce | `1a9012c` |
| #9 | Fix: Produkt-Status "geplant" wenn "Erscheint am" gesetzt | aktuell |
| #10 | Lieferzeit 999 → "auf Anfrage" | aktuell |
| #11 | Varianten: Hauptprodukt = kürzeste Lieferzeit + Bestandsabgleich-Fix | aktuell |
| #12 | Keine JTL-Lieferzeit → "auf Anfrage" | aktuell |
| #13 | Variationsfarbe auf Auftragsposition wiederherstellen | aktuell |
| – | PHP 8.3 statt 8.4 (Composer, CI, Test) — siehe [Abschnitt](#php-83-statt-84-bewusste-abweichung-von-upstream) | Merge 2.4.4 |

---

## PR #1: ACF-Synchronisation deaktiviert

**Commit:** `0f493e33c5cc86984724998a55a35dca7b13e036`
**Zweck:** Die ACF (Advanced Custom Fields) Synchronisation wurde deaktiviert, da sie nicht benötigt wird.

> **⚠ Kein Code-Marker möglich:** Da Code entfernt wurde, gibt es keinen `FORK ADDITION`-Block im Quellcode.
> Nach einem Upstream-Merge prüfen mit:
> ```bash
> grep -n "ProductAdvancedCustomFields" src/Controllers/ProductController.php
> ```
> Das Ergebnis muss **leer** sein.

### Betroffene Datei
- `src/Controllers/ProductController.php`

### Änderungen im Detail

**Entfernter Import:**
```php
// ENTFERNT:
use JtlWooCommerceConnector\Controllers\Product\ProductAdvancedCustomFieldsController;
```

**Entfernter Code beim Pull (ca. Zeile 255):**
```php
// ENTFERNT:
if (SupportedPlugins::isActive(SupportedPlugins::PLUGIN_ADVANCED_CUSTOM_FIELDS)) {
    (new ProductAdvancedCustomFieldsController($this->db, $this->util))->pullData($productModel, $product);
}
```

**Entfernter Code beim Push (ca. Zeile 407):**
```php
// ENTFERNT:
if (SupportedPlugins::isActive(SupportedPlugins::PLUGIN_ADVANCED_CUSTOM_FIELDS)) {
    (new ProductAdvancedCustomFieldsController($this->db, $this->util))->pushData($model);
}
```

---

## PR #2: Perfect WooCommerce Brands immer aktiv

**Commit:** `e26e96c1a0e93dfc2ae27fdec7442d9e3fbaada9`
**Zweck:** Das Plugin geht nun davon aus, dass Perfect WooCommerce Brands immer installiert ist. Dadurch ist die `pwb-brand` Taxonomy immer verfügbar.

### Betroffene Dateien
1. `src/Integrations/Plugins/PerfectWooCommerceBrands/PerfectWooCommerceBrands.php`
2. `src/Utilities/SupportedPlugins.php`

### Änderungen im Detail

**PerfectWooCommerceBrands.php - Zeile 32:**
```php
// VORHER:
public function canBeUsed(): bool
{
    return SupportedPlugins::isPerfectWooCommerceBrandsActive();
}

// NACHHER:
public function canBeUsed(): bool
{
    return true;
}
```

**SupportedPlugins.php - Zeile 218:**
```php
// VORHER:
public static function isPerfectWooCommerceBrandsActive(): bool
{
    return (
        self::isActive(self::PLUGIN_PERFECT_WOO_BRANDS) ||
        self::isActive(self::PLUGIN_PERFECT_BRANDS_FOR_WOOCOMMERCE) ||
        self::isActive(self::PLUGIN_PERFECT_BRANDS_WOOCOMMERCE)
    );
}

// NACHHER:
public static function isPerfectWooCommerceBrandsActive(): bool
{
    return true;
}
```

---

## PR #3: Vendor/Autoload Fehlerbehandlung

**Commit:** `6594bfd2416e0d8b95e1d04f91d55214b2be5974`
**Zweck:** Verhindert einen Fatal Error, wenn das Plugin direkt von GitHub installiert wird und die `vendor/autoload.php` fehlt. Stattdessen wird eine hilfreiche Admin-Notice angezeigt.

### Betroffene Datei
- `woo-jtl-connector.php`

### Änderungen im Detail

**Am Anfang der Datei (nach den Includes):**
```php
// NEU HINZUGEFÜGT:
$jtlwcc_autoload_missing = false;
```

**Beim Laden des Autoloaders:**
```php
// VORHER:
} else {
    $loader = require(JTLWCC_CONNECTOR_DIR . '/vendor/autoload.php');
    ...
}

// NACHHER:
} elseif (file_exists(JTLWCC_CONNECTOR_DIR . '/vendor/autoload.php')) {
    $loader = require(JTLWCC_CONNECTOR_DIR . '/vendor/autoload.php');
    $loader->add('', JTLWCC_CONNECTOR_DIR . '/plugins');
    if (is_dir(JTLWCC_EXT_CONNECTOR_PLUGIN_DIR)) {
        $loader->add('', JTLWCC_EXT_CONNECTOR_PLUGIN_DIR);
    }
} else {
    $jtlwcc_autoload_missing = true;
}
```

**Nach dem try-catch Block:**
```php
// NEU HINZUGEFÜGT:
if ($jtlwcc_autoload_missing) {
    add_action('admin_notices', 'jtlwcc_vendor_missing_notice');
    return;
}

/**
 * Show admin notice when vendor/autoload.php is missing.
 *
 * @return void
 */
function jtlwcc_vendor_missing_notice(): void
{
    echo '<div class="error"><h3>JTL-Connector</h3>';
    echo '<p><strong>Fehler:</strong> Die Datei <code>vendor/autoload.php</code> fehlt.</p>';
    echo '<p>Wenn Sie das Plugin direkt von GitHub installiert haben, müssen Sie zuerst ';
    echo '<code>composer install</code> im Plugin-Verzeichnis ausführen.</p>';
    echo '<p>Alternativ können Sie die offizielle Version von ';
    echo '<a href="https://www.jtl-software.de" target="_blank">JTL-Software</a> herunterladen.</p>';
    echo '</div>';
}
```

---

## PR #4: PWB-Brand Sync Fix (Manufacturer Lookup)

**Commit:** `9a3ca5495d4d82565b54137e4437494a61c36c16`
**Zweck:** Behebt ein Problem, bei dem der Hersteller nicht synchronisiert wurde, obwohl er bereits in der Link-Tabelle vorhanden war. Die Endpoint-ID wird nun aus der `jtl_connector_link_manufacturer` Tabelle nachgeschlagen.

### Betroffene Datei
- `src/Controllers/Product/ProductManufacturerController.php`

### Änderungen im Detail

**In der `pushData()` Methode (nach Zeile 23):**
```php
// NEU HINZUGEFÜGT - nach Abrufen der manufacturerId:
// If endpoint ID is empty, try to look it up from the link table using host ID
if ($manufacturerId === '') {
    $hostId = $product->getManufacturerId()->getHost();
    if ($hostId > 0) {
        $manufacturerId = $this->getManufacturerEndpointId($hostId);
    }
}
```

**Neue private Methode hinzugefügt:**
```php
/**
 * Look up the manufacturer endpoint ID from the link table using the host ID.
 *
 * @param int $hostId
 * @return string
 */
private function getManufacturerEndpointId(int $hostId): string
{
    global $wpdb;
    $tableName = $wpdb->prefix . 'jtl_connector_link_manufacturer';

    $endpointId = $this->db->queryOne(
        "SELECT endpoint_id FROM {$tableName} WHERE host_id = {$hostId}"
    );

    return $endpointId !== null ? (string)$endpointId : '';
}
```

---

## PR #5: Individuelle Lieferzeit für Lagerware

**Commit:** `bd099bcc414acd3d8c9dd80cb9f1337c8e47619b`
**Zweck:** Fügt eine neue Option hinzu, mit der eine individuelle Lieferzeit für Produkte mit Lagerbestand (stock > 0) definiert werden kann, z.B. "im Camplorer Lager" oder "sofort lieferbar".

### Betroffene Dateien
1. `src/Utilities/Config.php`
2. `includes/JtlConnectorAdmin.php`
3. `src/Controllers/Product/ProductDeliveryTimeController.php`

### Änderungen im Detail

**Config.php - Neue Konstante (Zeile 44):**
```php
// NEU HINZUGEFÜGT:
OPTIONS_IN_STOCK_DELIVERY_TIME = 'jtlconnector_in_stock_delivery_time',
```

**Config.php - Default-Wert (Zeile 66):**
```php
// NEU HINZUGEFÜGT:
Config::OPTIONS_IN_STOCK_DELIVERY_TIME => '',
```

**Config.php - Typ-Definition (Zeile 109):**
```php
// NEU HINZUGEFÜGT:
Config::OPTIONS_IN_STOCK_DELIVERY_TIME => 'string',
```

**JtlConnectorAdmin.php - Neues Eingabefeld (nach Zeile 1315):**
```php
// NEU HINZUGEFÜGT:
//Add in-stock delivery time textinput field
$fields[] = [
    'title'     => __('Delivery time for in-stock products', JTLWCC_TEXT_DOMAIN),
    'type'      => 'jtl_text_input',
    'id'        => Config::OPTIONS_IN_STOCK_DELIVERY_TIME,
    'value'     => Config::get(Config::OPTIONS_IN_STOCK_DELIVERY_TIME),
    'helpBlock' => __(
        "Define a custom delivery time text for products that are in stock (stock > 0)." . PHP_EOL .
        "Example: 'im Camplorer Lager' or 'sofort lieferbar'." . PHP_EOL .
        "Leave empty to use the calculated delivery time.",
        JTLWCC_TEXT_DOMAIN
    ),
];
```

**ProductDeliveryTimeController.php - Logik für individuelle Lieferzeit:**
```php
// NEU HINZUGEFÜGT (nach Zeile 32):
//Check if product is in stock and custom in-stock delivery time is configured
/** @var string $inStockDeliveryTime */
$inStockDeliveryTime = Config::get(Config::OPTIONS_IN_STOCK_DELIVERY_TIME, '');
$useInStockDeliveryTime = $product->getStockLevel() > 0 && !empty(\trim($inStockDeliveryTime));

// GEÄNDERT (Zeile 66) - Offset nur anwenden wenn NICHT in-stock:
if ($offset !== 0 && !$useInStockDeliveryTime) {
    // ... bestehender Code
}

// GEÄNDERT (Zeile 76) - Zero-Check nur wenn NICHT in-stock:
if (
    $time === 0
    && Config::get(Config::OPTIONS_DISABLED_ZERO_DELIVERY_TIME)
    && Config::get(Config::OPTIONS_USE_DELIVERYTIME_CALC) === 'delivery_time_calc'
    && !$useInStockDeliveryTime
) {
    return;
}

// GEÄNDERT (Zeile 91) - Lieferzeit-String Erstellung:
//Build Term string - use custom in-stock delivery time if configured and product is in stock
if ($useInStockDeliveryTime) {
    $deliveryTimeString = \trim($inStockDeliveryTime);
} else {
    $deliveryTimeString = \trim(
        \sprintf(
            '%s %s %s',
            $prefixDeliveryTime,
            $time,
            $suffixDeliveryTime
        )
    );
}

// GEÄNDERT (Zeile 103) - delivery_status nur wenn NICHT in-stock:
if (
    !$useInStockDeliveryTime
    && (Config::get(Config::OPTIONS_USE_DELIVERYTIME_CALC) === 'delivery_status')
    // ... rest der Bedingung
) {
```

---

## PR #6: Manufacturer Push TypeError-Fix

**Commit:** `593dd17`
**Zweck:** Behebt einen Fehler, bei dem der Push eines Herstellers fehlschlug, wenn ein Drittanbieter-Plugin-Hook einen `TypeError` auslöste. Die Exception wird nun abgefangen und geloggt, statt den gesamten Sync-Vorgang abzubrechen.

### Betroffene Datei
- `src/Controllers/ProductManufacturerController.php` (oder verwandte Datei)

### Ursache
Drittanbieter-Plugins können WordPress-Hooks abfeuern, die unerwartete Datentypen zurückliefern. Das führte zu einem `TypeError`, der den gesamten Push-Prozess unterbrach.

### Lösung
`TypeError`-Exceptions werden nun im Manufacturer-Push-Vorgang abgefangen und als Warnung geloggt, statt den Sync abzubrechen.

---

## PR #7: Bestellungs-Sync Zeitzonenfehler Fix

**Commit:** aktuell (März 2026)
**Zweck:** Behebt einen Fehler, durch den neue Bestellungen erst nach 1 Stunde (Winterzeit) bzw. 2 Stunden (Sommerzeit) von JTL-Wawi synchronisiert wurden.

### Betroffene Datei
- `src/Utilities/SqlTraits/CustomerOrderTrait.php`

### Ursache
WordPress speichert `post_date` in der **lokalen Zeitzone** des Servers (z.B. MEZ = UTC+1, MESZ = UTC+2), während MySQL `NOW()` in **UTC** zurückgibt. Die SQL-Abfrage verglich diese beiden unterschiedlichen Zeitzonen:

```sql
-- PROBLEM: post_date ist lokale Zeit, NOW() ist UTC
AND p.post_date < DATE_SUB(NOW(), INTERVAL 60 SECOND)
```

Dadurch erschienen neue Bestellungen für MySQL bis zu 2 Stunden "in der Zukunft" und wurden erst nach Ablauf dieser Differenz als abrufbar erkannt.

### Änderung im Detail

**Datei:** `src/Utilities/SqlTraits/CustomerOrderTrait.php`, Zeile 38

```php
// VORHER:
$dateColumn = $hposEnabled ? 'date_created_gmt' : 'post_date';

// NACHHER:
$dateColumn = $hposEnabled ? 'date_created_gmt' : 'post_date_gmt';
```

`post_date_gmt` enthält die Bestellzeit in UTC — damit vergleichen beide Seiten der SQL-Bedingung UTC-Zeiten, unabhängig von Sommer- oder Winterzeit.

### Hinweis bei neuer Connector-Version
Bei einem Update auf eine neue Hersteller-Version muss diese Zeile erneut angepasst werden. Die Stelle ist leicht zu finden:
```bash
grep -n "post_date" src/Utilities/SqlTraits/CustomerOrderTrait.php
```

---

## Wiederherstellung der Änderungen

Falls der Fork verloren geht, können die Änderungen wie folgt wiederhergestellt werden:

### Schritt 1: Original-Connector klonen
```bash
git clone https://github.com/jtl-software/connector-woocommerce3.git
cd connector-woocommerce3
```

### Schritt 2: Änderungen manuell anwenden
Die oben dokumentierten Code-Änderungen können manuell in die entsprechenden Dateien eingefügt werden.

### Zusammenfassung der zu ändernden Dateien:
1. `src/Controllers/ProductController.php` - ACF-Aufrufe entfernen
2. `src/Integrations/Plugins/PerfectWooCommerceBrands/PerfectWooCommerceBrands.php` - `return true;`
3. `src/Utilities/SupportedPlugins.php` - `isPerfectWooCommerceBrandsActive()` auf `return true;`
4. `woo-jtl-connector.php` - Autoload-Fehlerbehandlung hinzufügen
5. `src/Controllers/Product/ProductManufacturerController.php` - Manufacturer-Lookup Methode + TypeError-Fix
6. `src/Utilities/Config.php` - Neue Option hinzufügen
7. `includes/JtlConnectorAdmin.php` - Admin-Eingabefeld hinzufügen
8. `src/Controllers/Product/ProductDeliveryTimeController.php` - In-Stock-Lieferzeit-Logik
9. `src/Utilities/SqlTraits/CustomerOrderTrait.php` - `post_date` → `post_date_gmt` (Zeile 38)
10. `src/Utilities/Config.php` - Neue Optionen für "Erscheint am"
11. `includes/JtlConnectorAdmin.php` - Admin-Felder für "Erscheint am"
12. `src/Controllers/Product/ProductDeliveryTimeController.php` - "Erscheint am"-Logik
13. `src/Controllers/ProductController.php` - FORK FIX (PR #9): post_status-Fix für "Erscheint am"

---

## PR #8: "Erscheint am" (Lageroptionen) als Lieferzeit in WooCommerce

**Commit:** aktuell
**Zweck:** Ermöglicht es, das JTL-Feld "Erscheint am" aus den Lageroptionen als datumbasierte Lieferzeit in WooCommerce anzuzeigen (z.B. "Lieferbar ab 15.07.2025"), wenn ein Artikel nicht auf Lager ist.

### Hintergrund

In JTL Wawi kann im Tab "Lageroptionen" eines Artikels ein "Erscheint am"-Datum gesetzt werden. Dieses Datum (`availableFrom` im Connector-Modell) wird bisher nur für das WordPress-Veröffentlichungsdatum (`post_date`) genutzt. Bei nicht-vorrätigen Artikeln soll es stattdessen als lesbarer Lieferzeittext erscheinen.

Bisher: Lieferzeit bei Lager=0 → Anzahl Tage (aus Lieferantenbestellung oder Tage-bis-Versand)
Neu: Optional → "Lieferbar ab 15.07.2025" direkt aus dem JTL-Feld

### Betroffene Dateien
1. `src/Utilities/Config.php`
2. `includes/JtlConnectorAdmin.php`
3. `src/Controllers/Product/ProductDeliveryTimeController.php`

### Änderungen im Detail

**Config.php – Neue Konstanten (nach `OPTIONS_IN_STOCK_DELIVERY_TIME`):**
```php
// FORK ADDITION: "Erscheint am" from JTL stock options as delivery time string
OPTIONS_CONSIDER_ERSCHEINT_AM_DATE = 'jtlconnector_consider_erscheint_am_date',
OPTIONS_ERSCHEINT_AM_PREFIX        = 'jtlconnector_erscheint_am_prefix',
// END FORK ADDITION
```

**Config.php – Default-Werte (in `JTLWCC_CONFIG_DEFAULTS`):**
```php
// FORK ADDITION:
Config::OPTIONS_CONSIDER_ERSCHEINT_AM_DATE => false,
Config::OPTIONS_ERSCHEINT_AM_PREFIX        => 'Lieferbar ab',
// END FORK ADDITION
```

**Config.php – Typen (in `JTLWCC_CONFIG`):**
```php
// FORK ADDITION:
Config::OPTIONS_CONSIDER_ERSCHEINT_AM_DATE => 'bool',
Config::OPTIONS_ERSCHEINT_AM_PREFIX        => 'string',
// END FORK ADDITION
```

**JtlConnectorAdmin.php – Neue Admin-Felder (nach dem `OPTIONS_CONSIDER_SUPPLIER_INFLOW_DATE`-Block, vor `sectionend`):**
```php
// FORK ADDITION: "Erscheint am" from JTL stock options as delivery time string
$fields[] = [
    'title'     => __('Consider "Erscheint am" date as delivery time', JTLWCC_TEXT_DOMAIN),
    'type'      => 'active_true_false_radio',
    'desc'      => ...
    'id'        => Config::OPTIONS_CONSIDER_ERSCHEINT_AM_DATE,
    ...
];

$fields[] = [
    'title'     => __('Prefix for "Erscheint am" delivery time', JTLWCC_TEXT_DOMAIN),
    'type'      => 'jtl_text_input',
    'id'        => Config::OPTIONS_ERSCHEINT_AM_PREFIX,
    ...
];
// END FORK ADDITION
```

**ProductDeliveryTimeController.php – Neue Logik in `pushData()` (vor dem `get_term_by`-Aufruf):**
```php
// FORK ADDITION: "Erscheint am" from JTL stock options as delivery time string
// Overrides $deliveryTimeString when stock is 0 and availableFrom lies in the future.
// Priority: lower than in-stock time, higher than day-count string.
// Re-apply this block after upstream merges in pushData().
if (
    !$useInStockDeliveryTime
    && Config::get(Config::OPTIONS_CONSIDER_ERSCHEINT_AM_DATE, false)
    && $product->getStockLevel() <= 0
    && !\is_null($product->getAvailableFrom())
) {
    $erscheintAm = new \DateTime($product->getAvailableFrom()->format('Y-m-d'));
    $today       = new \DateTime((new \DateTime())->format('Y-m-d'));
    if ($erscheintAm->getTimestamp() > $today->getTimestamp()) {
        /** @var string $erscheintAmPrefix */
        $erscheintAmPrefix  = Config::get(Config::OPTIONS_ERSCHEINT_AM_PREFIX, 'Lieferbar ab');
        $deliveryTimeString = \trim($erscheintAmPrefix . ' ' . $erscheintAm->format('d.m.Y'));
    }
}
// END FORK ADDITION
```

### Priorität der Lieferzeitbestimmung (nach dem Change)

1. Artikel auf Lager (stock > 0) + Custom In-Stock-Text konfiguriert → Custom-Text
2. Artikel auf Lager → normale Tage-Berechnung
3. Artikel **nicht** auf Lager + "Erscheint am" in Zukunft + Option aktiv → **"Lieferbar ab TT.MM.YYYY"**
4. Artikel nicht auf Lager + Lieferantenzugang bekannt → Tage-Berechnung aus Lieferantenbestellung
5. Sonst → Standardberechnung (Tage-bis-Versand)

### Nach einem JTL-Upstream-Update
Alle Fork-Blöcke sind mit `// FORK ADDITION:` und `// END FORK ADDITION` markiert. Nach einem Merge:
```bash
git diff upstream/master..HEAD -- src/Controllers/Product/ProductDeliveryTimeController.php
```
zeigt genau die Blöcke, die ggf. neu angewendet werden müssen.

---

## PR #9: Fix – Produkt wird auf "geplant" gesetzt wenn "Erscheint am" gesetzt ist

**Commit:** aktuell
**Zweck:** Behebt einen Fehler, durch den Produkte in WooCommerce auf den Status "geplant" (scheduled) gesetzt wurden, sobald das JTL-Feld "Erscheint am" einen Wert enthielt — selbst wenn die Option "Erscheint am" nur als Lieferzeit-Bezeichnung genutzt wird.

### Ursache

Im Upstream-Code wird `post_status` auf `'future'` gesetzt, sobald `getAvailableFrom()` nicht `null` ist:

```php
// UPSTREAM (fehlerhaft bei aktivem OPTIONS_CONSIDER_ERSCHEINT_AM_DATE):
'post_status' => \is_null($model->getAvailableFrom())
    ? ($model->getIsActive() ? 'publish' : 'draft')
    : 'future',
```

WordPress interpretiert `'future'` als "geplant" und blendet das Produkt aus dem Shop aus. Wenn "Erscheint am" aber nur als Lieferzeit-Text dient (Option `OPTIONS_CONSIDER_ERSCHEINT_AM_DATE` aktiv), soll das Produkt weiterhin publiziert und bestellbar sein.

### Betroffene Datei
- `src/Controllers/ProductController.php`

### Änderung im Detail

```php
// FORK FIX (PR #9): When "Erscheint am" is used only as a delivery time label
// (OPTIONS_CONSIDER_ERSCHEINT_AM_DATE active), never set post_status to 'future' —
// the product must remain published and orderable.
'post_status' => (!\is_null($model->getAvailableFrom())
    && $model->getAvailableFrom() > new DateTime()
    && !Config::get(Config::OPTIONS_CONSIDER_ERSCHEINT_AM_DATE, false))
    ? 'future'
    : ($model->getIsActive() ? 'publish' : 'draft'),
// END FORK FIX
```

### Verhalten nach dem Fix

| `OPTIONS_CONSIDER_ERSCHEINT_AM_DATE` | `availableFrom` | `post_status` |
|---|---|---|
| aktiv | beliebig | `publish` / `draft` (je nach `isActive`) |
| inaktiv | in der Zukunft | `future` (WordPress-Standard) |
| inaktiv | `null` oder vergangen | `publish` / `draft` |

### Nach einem JTL-Upstream-Update

Die geänderte Zeile ist mit `// FORK FIX (PR #9)` markiert. Nach einem Merge prüfen:
```bash
git diff upstream/master..HEAD -- src/Controllers/ProductController.php
```

---

## PR #10: Lieferzeit "auf Anfrage" bei JTL-Lieferzeit 999

**Commit:** aktuell
**Zweck:** Wenn die Lieferanten-Lieferzeit in JTL auf **999 Tage** gesetzt ist, wird im Shop nicht "ca. 999 Werktage" o. ä. berechnet, sondern ein konfigurierbarer Text (Standard: **"auf Anfrage"**) angezeigt. 999 ist in JTL ein üblicher Platzhalterwert für "Lieferzeit unbestimmt / auf Anfrage".

### Hintergrund

`Product::calculateHandlingTime()` addiert die Lieferanten-Lieferzeit (`supplierDeliveryTime`) nur dann, wenn der Bestand ≤ 0 ist. Bei einem Wert von 999 ergäbe das eine sinnlose Tageszahl. Geprüft wird daher direkt der JTL-Quellwert `getSupplierDeliveryTime()` (nicht das bereits verrechnete `$time`), damit Offset- oder Zulauf-Berechnungen die 999 nicht verfälschen.

Der Wert 999 ist bewusst **fest verdrahtet** (JTL-Konvention); nur der Anzeigetext ist konfigurierbar.

### Betroffene Dateien
- `src/Utilities/Config.php` — zwei neue Optionen
- `includes/JtlConnectorAdmin.php` — zwei Admin-Felder (Schalter + Text)
- `src/Controllers/Product/ProductDeliveryTimeController.php` — Logik

Greift automatisch auch beim reinen Bestandsabgleich, da `ProductStockLevelController` denselben `ProductDeliveryTimeController::pushData()` aufruft.

### Neue Optionen (Config.php)

```php
// FORK ADDITION: JTL supplier delivery time 999 => "auf Anfrage"
OPTIONS_ON_REQUEST_DELIVERY_TIME      = 'jtlconnector_on_request_delivery_time',       // bool,   Default: true
OPTIONS_ON_REQUEST_DELIVERY_TIME_TEXT = 'jtlconnector_on_request_delivery_time_text',  // string, Default: 'auf Anfrage'
// END FORK ADDITION
```

### Logik (ProductDeliveryTimeController.php)

```php
private const ON_REQUEST_SUPPLIER_DELIVERY_TIME = 999;

// ... beim Bau des Lieferzeit-Strings (nach dem In-Stock-Zweig):
} elseif (
    !$inflowDateApplied
    && Config::get(Config::OPTIONS_ON_REQUEST_DELIVERY_TIME, true)
    && $product->getStockLevel() <= 0
    && $product->getSupplierDeliveryTime() === self::ON_REQUEST_SUPPLIER_DELIVERY_TIME
) {
    $onRequestText      = Config::get(Config::OPTIONS_ON_REQUEST_DELIVERY_TIME_TEXT, 'auf Anfrage');
    $deliveryTimeString = \trim($onRequestText);
}
```

### Priorität der Lieferzeitbestimmung (nach diesem Change)

1. Artikel auf Lager (stock > 0) + Custom In-Stock-Text konfiguriert → Custom-Text
2. Artikel auf Lager → normale Tage-Berechnung
3. Nicht auf Lager + "Erscheint am" in Zukunft + Option aktiv → "Lieferbar ab TT.MM.YYYY"
4. Nicht auf Lager + Lieferantenzugang bekannt + Option aktiv → Tage-Berechnung aus Lieferantenbestellung
5. **Nicht auf Lager + Lieferanten-Lieferzeit = 999 + Option aktiv → "auf Anfrage"**
6. Sonst → Standardberechnung (Tage-bis-Versand)

> "Erscheint am" (3) und ein konkreter Lieferantenzugang (4) haben Vorrang vor "auf Anfrage" — ein konkretes Datum bzw. ein realer Tagewert ist aussagekräftiger. Der Zulauf-Vorrang wird über das Flag `$inflowDateApplied` sichergestellt.

### Nach einem JTL-Upstream-Update

Alle Blöcke sind mit `// FORK ADDITION:` markiert. Nach einem Merge prüfen:
```bash
git diff upstream/master..HEAD -- src/Controllers/Product/ProductDeliveryTimeController.php src/Utilities/Config.php includes/JtlConnectorAdmin.php
```

---

## PR #11: Varianten – Hauptprodukt zeigt kürzeste Lieferzeit + Bestandsabgleich-Fix

**Commit:** aktuell
**Zweck:** Korrigiert die Lieferzeit-Anzeige bei variablen Produkten (Varianten) im Zusammenspiel mit der "auf Anfrage"-Logik (PR #10).

### Problem

Beispiel: Variante A = 999 (auf Anfrage, nicht auf Lager), Variante B = 999 mit Zulaufdatum in ~9 Tagen.
1. Das **Hauptprodukt** (vor der Variantenauswahl) zeigte seinen eigenen Master-Wert (999 → "auf Anfrage") statt einer Varianten-Lieferzeit.
2. Variante **B kippte zurück auf "auf Anfrage"**: Beim reinen Bestandsabgleich wird das Produkt nur aus Post-Meta rekonstruiert — das Zulaufdatum fehlte dort, also griff der 999-Sentinel.

### Lösung

**1. Hauptprodukt = kürzeste Varianten-Lieferzeit:**
- `pushData()` speichert je Produkt `_jtl_delivery_time_days` (sortierbar: in-Lager `0`, "auf Anfrage" `99999`, sonst Tageszahl) und `_jtl_delivery_time_string`.
- Neue Methode `aggregateMasterDeliveryTime()` ermittelt aus den Varianten-Metas die kürzeste Lieferzeit und setzt sie aufs Hauptprodukt.
- **Wichtig:** Der naheliegende Finish-Hook `Util::syncMasterProducts()` ist toter Code — sein Zähler `TO_SYNC_COUNT` wird nie erhöht, daher läuft er nie. Die Aggregation wird deshalb direkt in den Push-Pfaden ausgelöst: in `ProductController` beim Master-Push **und nach jedem Varianten-Push** (sowie beim Bestandsabgleich). So enthält das Hauptprodukt nach dem letzten Varianten-Push den korrekten kürzesten Wert.
- Die Term-Zuweisung wurde nach `assignDeliveryTimeTerm()` ausgelagert (von `pushData()` und der Aggregation gemeinsam genutzt).

**2. Bestandsabgleich behält das Zulaufdatum:**
- `pushData()` persistiert zusätzlich `_jtl_next_available_inflow_date` und `_jtl_available_from`.
- `ProductStockLevelController` (Bestandsabgleich) stellt beide Daten auf dem rekonstruierten Produkt wieder her → gleiche Lieferzeit wie beim vollen Sync, und aggregiert betroffene Hauptprodukte erneut.

### Betroffene Dateien
- `src/Controllers/Product/ProductDeliveryTimeController.php` — Sort-Meta, `assignDeliveryTimeTerm()`, `aggregateMasterDeliveryTime()`, Datums-Persistenz
- `src/Controllers/ProductController.php` — Aggregations-Aufruf beim Master- und Varianten-Push
- `src/Controllers/ProductStockLevelController.php` — Zulauf-/Erscheint-am-Datum wiederherstellen + Eltern-Aggregation

### Priorität pro Variante (unverändert zu PR #10, Reihenfolge)
1. auf Lager + In-Stock-Text → Custom-Text (sort 0)
2. "Erscheint am" in Zukunft → Datum
3. Zulaufdatum bekannt → Tage-Berechnung aus Zulauf
4. Lieferanten-Lieferzeit = 999 → "auf Anfrage" (sort 99999)
5. sonst → Standardberechnung

Das Hauptprodukt übernimmt anschließend die Variante mit dem kleinsten Sort-Wert.

### Grenze
Das Hauptprodukt aggregiert beim **vollen** Produkt-Sync. Ändert sich die kürzeste Variante nur durch einen reinen Bestandsabgleich, aktualisiert sich der Eltern-Wert erst beim nächsten vollen Sync (die Variante selbst bleibt korrekt).

### Nach einem JTL-Upstream-Update
```bash
git diff upstream/master..HEAD -- src/Controllers/Product/ProductDeliveryTimeController.php src/Utilities/Util.php src/Controllers/ProductStockLevelController.php
```

---

## PR #12: Keine JTL-Lieferzeit → "auf Anfrage"

**Commit:** aktuell
**Zweck:** Ist im JTL für einen Artikel **keine Lieferzeit** hinterlegt (Bearbeitungszeit 0 **und** Lieferanten-Lieferzeit 0), zeigte der Shop bisher eine sinnlose „0-Tage"-Lieferzeit (z. B. „Lieferzeit 0 Werktage"). Jetzt wird — analog zum 999-Sentinel aus PR #10 — der konfigurierte Text **"auf Anfrage"** ausgegeben, sofern der Artikel **nicht auf Lager** ist.

### Hintergrund

`Product::calculateHandlingTime()` liefert bei fehlender Lieferzeit `0`. Der 999-Zweig aus PR #10 griff hier nicht (`getSupplierDeliveryTime() !== 999`), also landete der Code im Standard-Zweig und baute den String `"<Präfix> 0 <Suffix>"`. PR #12 behandelt „keine Lieferzeit" (berechnete Zeit `0`, out of stock) als weiteren „auf Anfrage"-Auslöser.

### Umsetzung

Die „auf Anfrage"-Entscheidung wurde in die testbare Methode `shouldShowOnRequest()` ausgelagert. Sie greift bei **out of stock**, wenn entweder der 999-Sentinel gesetzt ist **oder** die berechnete Handling-Zeit `0` ist. Ein konkretes Zulaufdatum (`$inflowDateApplied`) hat weiterhin Vorrang.

```php
protected function shouldShowOnRequest(
    ProductModel $product,
    int $handlingTime,
    bool $inflowDateApplied
): bool {
    return !$inflowDateApplied
        && (bool)Config::get(Config::OPTIONS_ON_REQUEST_DELIVERY_TIME, true)
        && $product->getStockLevel() <= 0
        && (
            $product->getSupplierDeliveryTime() === self::ON_REQUEST_SUPPLIER_DELIVERY_TIME
            || $handlingTime === 0
        );
}
```

Zusätzlich wird der „Zero-Delivery-Time ausblenden"-Early-Return (`OPTIONS_DISABLED_ZERO_DELIVERY_TIME`) übersprungen, wenn „auf Anfrage" angezeigt werden soll (`&& !$showOnRequest`), damit die Anzeige nicht vorher geleert wird.

### Betroffene Dateien
- `src/Controllers/Product/ProductDeliveryTimeController.php` — Logik (`shouldShowOnRequest()`, Early-Return-Guard, Term-Zweig)
- `tests/src/Controllers/Product/ProductDeliveryTimeTest.php` — neuer PHPUnit-Test (6 Fälle)

Nutzt dieselben Optionen wie PR #10 (`OPTIONS_ON_REQUEST_DELIVERY_TIME` / `_TEXT`) — kein neues Admin-Feld nötig.

### Verhalten
- Nicht auf Lager, keine Lieferzeit im JTL → **"auf Anfrage"**
- Nicht auf Lager, 999-Sentinel → "auf Anfrage" (wie PR #10)
- Nicht auf Lager, echte Lieferzeit (> 0) → normale Tage-Berechnung (unverändert)
- Auf Lager → unverändert (Feature ist out-of-stock-only)
- Zulaufdatum bekannt → Vorrang vor "auf Anfrage"
- Option deaktiviert → nie "auf Anfrage"

### Nach einem JTL-Upstream-Update
```bash
git diff upstream/master..HEAD -- src/Controllers/Product/ProductDeliveryTimeController.php
```

---

## PR #13: Variationsfarbe auf Auftragsposition wiederherstellen

**Commit:** aktuell
**Zweck:** Bei Variationsartikeln (z. B. ein Zelt in mehreren Farben) stand auf der importierten Auftragsposition nur der Name des Vaterartikels, ohne den gewählten Variationswert. Auf dem Lieferschein sah der Packer dann z. B. nur „TentBox Lite" statt „TentBox Lite Forest green (Grün)" und wusste nicht, welche Variante zu packen ist. Das Verhalten war zudem uneinheitlich — bei manchen Varianten desselben Vaterartikels kam die Farbe mit, bei anderen nicht.

### Hintergrund

`CustomerOrderItemController::pullProductOrderItems()` baute den Positionsnamen ursprünglich per `\wc_get_formatted_variation($product, true)` zusammen. Diese Funktion liest `$variation->get_attributes()` — also die Attribut-Postmeta der Variante — **live zum Zeitpunkt des Imports** neu aus und liefert `''`, sobald diese Metadaten für eine einzelne Variante fehlen oder inkonsistent sind, unabhängig davon, ob andere Varianten desselben Vaterartikels intakte Metadaten haben.

### Erster Ansatz (verworfen — hat in der Praxis nicht funktioniert)

Erster Versuch: Positionsname aus `$product->get_name()` der Variante setzen, in der Annahme, WooCommerce hänge die Attribute automatisch an den Variations-Namen an. **Das stimmt nicht:** `WC_Product_Variation` überschreibt `get_name()` nicht — die Methode liefert nur den rohen `post_title` der Variante, der die Farbe nur enthält, wenn er beim Anlegen der Variante manuell entsprechend betitelt wurde. In der Praxis war das nicht zuverlässig der Fall, wodurch der Fix wirkungslos blieb.

### Finale Umsetzung

Die tatsächlich gewählten Attributwerte werden **nicht** aus der (möglicherweise seither veränderten) Variante neu ermittelt, sondern aus den **an der Auftragsposition selbst zum Bestellzeitpunkt gespeicherten Metadaten** gelesen (`WC_Order_Item_Product::get_formatted_meta_data()`) — exakt dieselbe Quelle, aus der WooCommerce die „Farbe: Forest green (Grün)"-Zeile in Bestell-Mail und Admin-Übersicht erzeugt. Diese Metadaten werden einmalig beim Checkout aus dem Warenkorb geschrieben und bleiben danach unverändert, unabhängig davon, ob sich die Live-Variante (Attribute, Terms, Postmeta) später ändert:

```php
if ($product instanceof \WC_Product_Variation) {
    $attributeParts = [];
    foreach ($item->get_formatted_meta_data() as $meta) {
        $attributeParts[] = \wp_strip_all_tags((string)$meta->display_key)
            . ': ' . \wp_strip_all_tags((string)$meta->display_value);
    }

    if (!empty($attributeParts)) {
        $orderItem->setName(\html_entity_decode(
            \trim($item->get_name()) . ' ' . \implode(', ', $attributeParts)
        ));
    }
}
```

`get_formatted_meta_data()` überspringt (mit den Standardargumenten) Attribute, die bereits Teil von `$item->get_name()` sind — dadurch kommt es zu keiner Dopplung, falls der Positionsname zum Bestellzeitpunkt die Farbe schon enthielt.

Die `Config::OPTIONS_VARIATION_NAME_FORMAT`-Option selbst bleibt unverändert bestehen (wird an anderer Stelle für den JTL-Produktnamen weiterhin genutzt).

### Betroffene Datei
- `src/Controllers/Order/CustomerOrderItemController.php` — `pullProductOrderItems()`

### Verhalten
- Auftragsposition eines Variationsartikels zeigt jetzt den zum Bestellzeitpunkt gewählten Variationswert (z. B. Farbe) — unabhängig vom späteren Zustand der WooCommerce-Variante.
- Kein neues Admin-Feld nötig.

### Nach einem JTL-Upstream-Update
```bash
git diff upstream/master..HEAD -- src/Controllers/Order/CustomerOrderItemController.php
```

---

## Kontakt

Bei Fragen zu diesen Änderungen kann die Git-Historie des Forks konsultiert werden:
```bash
git log --oneline
```

Jeder Commit enthält eine ausführliche Beschreibung der vorgenommen Änderungen.
