# Gemeinsame GitHub-Workflows für Admidio-Plugins

Wiederverwendbare Workflows (`workflow_call`) für Admidio-6-Plugins. Release-Bau, PHP-Prüfung, Code-Prüfung und Sicherheits-Scan stehen nur noch hier, jedes Plugin ruft sie mit einer kurzen Datei auf.

| Workflow | Zweck |
|---|---|
| [`plugin-release.yml`](.github/workflows/plugin-release.yml) | Prüft Tag, `plugin.json`, optional eine PHP-Konstante, README und CHANGELOG auf dieselbe Version, prüft PHP-Syntax und Sprachdateien, baut `<plugin>-X.Y.Z.zip` mit `git archive` und legt das GitHub-Release an. Die SHA-256-Prüfsumme des ZIPs steht im Release-Text und in der Zusammenfassung des Laufs. Versionen mit Bindestrich (`4.0.0-beta.1`) werden Vorabversion. |
| [`plugin-php-check.yml`](.github/workflows/plugin-php-check.yml) | Prüft bei jedem Push die PHP-Syntax mit PHP 8.2 bis 8.6. Veraltete Schreibweisen erscheinen als Warnung. |
| [`plugin-code-check.yml`](.github/workflows/plugin-code-check.yml) | Prüft, ob die Sprachdateien vollständig sind, und mit PHPStan, ob aufgerufene Klassen, Funktionen und Methoden im Admidio-Core existieren. |
| [`plugin-security-scan.yml`](.github/workflows/plugin-security-scan.yml) | Gitleaks, Semgrep (ohne Account), Composer Audit (wenn `composer.lock` da ist) und Psalm Taint-Analyse (wenn `psalm.xml` da ist). |
| [`actionlint.yml`](.github/workflows/actionlint.yml) | Prüft die Workflows dieses Repos selbst. |

## Einbinden

Vorlagen zum Kopieren liegen in [`beispiele/`](beispiele/). Für ein Plugin reichen vier Dateien in `.github/workflows/`:

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags: [ 'v*.*.*' ]
permissions:
  contents: write
jobs:
  release:
    uses: Fritze1974/admidio-plugin-workflows/.github/workflows/plugin-release.yml@v1
    with:
      plugin-name: cashbook
      release-title: 'Kassenbuch für Admidio (cashbook)'
      version-constant: 'src/lib.php:CB_VERSION'
```

```yaml
# .github/workflows/php-check.yml
name: PHP-Check
on:
  push:
    branches: [ '**' ]
permissions:
  contents: read
jobs:
  php-check:
    uses: Fritze1974/admidio-plugin-workflows/.github/workflows/plugin-php-check.yml@v1
```

```yaml
# .github/workflows/code-check.yml
name: Code-Check
on:
  push:
    branches: [ '**' ]
  schedule:
    - cron: '0 4 * * 1'
permissions:
  contents: read
jobs:
  code-check:
    uses: Fritze1974/admidio-plugin-workflows/.github/workflows/plugin-code-check.yml@v1
```

```yaml
# .github/workflows/security-scan.yml
name: Admidio Plugin Security Scan
on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]
  schedule:
    - cron: '0 3 * * 1'
permissions:
  contents: read
  pull-requests: read
jobs:
  security-scan:
    uses: Fritze1974/admidio-plugin-workflows/.github/workflows/plugin-security-scan.yml@v1
```

Die Rechte (`permissions`) muss das aufrufende Repo vergeben. Ein aufgerufener Workflow kann nie mehr Rechte bekommen als der Aufrufer.

## Eingaben

### plugin-release.yml

| Eingabe | Pflicht | Standard | Bedeutung |
|---|---|---|---|
| `plugin-name` | ja | | Ordner- und Dateiname im ZIP, nur `a-z 0-9 _ -` |
| `release-title` | ja | | Titel des Releases, die Version wird angehängt |
| `version-constant` | nein | leer | `Datei:KONSTANTE`, z. B. `src/lib.php:CB_VERSION` |
| `readme-files` | nein | `README.md README.de.md` | README-Dateien, die die Version nennen müssen. Leer = keine Prüfung. |
| `readme-pattern` | nein | `Version {version}` | Erweiterter regulärer Ausdruck, `{version}` wird ersetzt. Kassenbuch: `^\*\*Version {version}\*\*` |
| `changelog-file` | nein | `CHANGELOG.md` | Abschnitt `## X.Y.Z` wird Release-Text. Leer = GitHub erzeugt den Text aus den Commits. |
| `install-note-de`, `install-note-en` | nein | leer | Zusatzzeile unter der Installationsanleitung |
| `php-version` | nein | `8.2` | PHP für `php -l` |

### plugin-php-check.yml

| Eingabe | Standard | Bedeutung |
|---|---|---|
| `php-versions` | `["8.2", "8.3", "8.4", "8.5", "8.6"]` | PHP-Versionen als JSON-Liste. Jede Version ist ein eigener Job und zählt in privaten Repos einzeln auf die Actions-Minuten. |

### plugin-code-check.yml

| Eingabe | Standard | Bedeutung |
|---|---|---|
| `admidio-ref` | `master` | Branch, Tag oder Commit von `Admidio/admidio`, gegen den geprüft wird. Mit `master` fallen Änderungen im Core früh auf. |
| `phpstan-level` | `2` | PHPStan-Stufe. Ab 2 werden auch Methoden von Admidio-Objekten geprüft. |
| `required-languages` | `de de-DE` | Sprachen, die alle Texte aus `languages/en.xml` enthalten müssen |

Globale Variablen wie `$gDb` und die Konstanten `TABLE_PREFIX`, `ADMIDIO_URL` und `ADMIDIO_PATH` setzt Admidio erst zur Laufzeit, sie werden nicht gemeldet. Die Ordner `vendor/` und `libs/` prüft PHPStan nicht. Die PHPStan-Version steht fest im Workflow und wird von Hand angehoben.

### plugin-security-scan.yml

| Eingabe | Standard | Bedeutung |
|---|---|---|
| `php-version` | `8.2` | PHP für Composer und Psalm |
| `semgrep-configs` | `p/security-audit p/owasp-top-ten p/php p/secrets` | Semgrep-Regelsätze |
| `semgrep-blocking` | `false` | `true` = Semgrep-Funde lassen den Lauf scheitern |
| `semgrep-exclude-rules` | leer | Volle IDs von Semgrep-Regeln, die ausgelassen werden, durch Leerzeichen getrennt |
| `gitleaks` | `true` | `false` = Gitleaks auslassen |
| `psalm-config` | `psalm.xml` | Fehlt die Datei, wird Psalm übersprungen |

### Semgrep blockierend schalten

Ohne `semgrep-blocking` zeigt der Scan Funde als Warnung am Code und als Tabelle in der Zusammenfassung des Laufs, bleibt aber grün. So wird er blockierend:

1. Alle Funde durchsehen und echte Fehler beheben.
2. Fehlalarme in der gemeldeten Zeile mit `// nosemgrep: <Regel-ID>` und einer kurzen Begründung kennzeichnen. Passt eine Regel grundsätzlich nicht zum Plugin, sie über `semgrep-exclude-rules` auslassen.
3. Im Plugin `semgrep-blocking: true` setzen.

## Versionen

Plugins rufen den Tag `@v1` auf. Verträgliche Änderungen: neuen Tag `v1.x.y` setzen und `v1` nachziehen:

```bash
git tag v1.1.0 && git tag -f v1 v1.1.0
git push origin v1.1.0 && git push -f origin v1
```

Unverträgliche Änderungen (Eingabe umbenannt oder entfernt) bekommen `v2`, die Plugins stellen dann einzeln um.

Die verwendeten Actions sind auf feste Commits gesetzt, die Version steht als Kommentar dahinter. Dependabot schlägt Updates wöchentlich als Pull Request vor. Bei den Plugins kommen sie erst an, wenn `v1` nachgezogen ist.

## Voraussetzungen

- Das Repo muss **öffentlich** sein. Öffentliche Plugin-Repos und Forks können keine Workflows aus einem privaten Repo aufrufen. Wer es privat halten will, muss unter *Settings → Actions → General → Access* den Zugriff für eigene Repos freigeben, und das gilt dann nur für private Plugin-Repos desselben Kontos.
- Damit `.github/` und `docs/` nicht im Plugin-ZIP landen, braucht jedes Plugin eine `.gitattributes` mit `export-ignore` (siehe Kassenbuch). Fehlt sie, warnt der Release-Workflow.
- Gitleaks ist für persönliche Konten kostenlos. Für Repos einer Organisation braucht es einen `GITLEAKS_LICENSE`-Secret.

## Lizenz

GPL-2.0, wie Admidio.
