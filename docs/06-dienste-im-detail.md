# Dienste im Beispiel: Zuständigkeiten und Prüfung

Die Container teilen sich das interne `vmbr1`-Netz. Ein eigener Container pro Aufgabe macht Zuständigkeiten und Updates übersichtlicher. Die Tabelle enthält **interne** Adressen. Die Beispiele stammen aus einer lesenden Abfrage vom 10. November 2026; sie sind keine Garantie für die Erreichbarkeit oder Sicherheit einer anderen Installation. Die Portzuordnung des Drop-Dienstes (`8080`/`8081`/`8082`) und die Zeile „Drop-Klassen" (`100031`) wurden am 08.12.2026 neu gelesen; ein Ende-zu-Ende-Test über Traefik/Authelia wurde dabei nicht durchgeführt.

| Dienst | LXC / interne IP | Beobachtung im Container | Zweck |
| --- | --- | --- | --- |
| Traefik | `1003` / `192.168.100.3` | HTTP(S)-DNAT des Hosts zeigt auf diesen Container | Reverse Proxy und TLS-Einstieg |
| Authelia | `1004` / `192.168.100.4` | Authelia und separater Onboarding-Dienst laufen | Anmeldung und Zugriffspolitik |
| WireGuard | `100010` / `192.168.100.10` | `wg0` trägt `10.10.0.1/16` | Verschlüsselte Standortverbindungen |
| OpenCode / ai-dev | `100012` / `192.168.100.12` | `opencode` lauscht intern auf TCP `4096` | Entwicklungsumgebung |
| Hermes | `100019` / `192.168.100.19` | Container läuft | Agentendienst |
| Forgejo | `100024` / `192.168.100.24` | `forgejo` lauscht intern auf TCP `3000` | Git-Repositories und Zusammenarbeit |
| Drop | `100029` / `192.168.100.29` | Python-Dienste lauschen intern auf TCP `8080` und `8081` | Datei-/Übergabedienst |
| Drop-Klassen | `100031` / `192.168.100.31` | Python-Dienst lauscht intern auf TCP `8082` | Klassen-Abgabe und Galerie |
| Tiny Pages | `100032` / `192.168.100.32` | nginx lauscht intern auf TCP `80` und `8081` | Kleine Webseiten |
| Proxmox Backup Server | `100252` / `192.168.100.252` | Backup-Dienst lauscht intern auf TCP `8007` | Sicherungen und Wiederherstellung |

**Intern lauschen heißt nicht öffentlich erreichbar.** Ob ein Port von außen zugänglich ist, hängt von Provider-Firewall, Routing, DNAT und den Regeln auf dem Host und im Container ab. Die Tabelle dokumentiert keine pauschale Freigabe dieser Ports. Ein nur an `127.0.0.1` gebundener Dienst ist normalerweise nicht über die Container-IP für andere Container erreichbar; `ss -ltnp` zeigt die jeweilige Bind-Adresse.

## Traefik und Authelia

Traefik nimmt Anfragen entgegen und leitet sie anhand des Hostnamens an den passenden Dienst. Für geschützte Routen fragt die ForwardAuth-Middleware Authelia nach der Berechtigung. Die öffentliche Authelia-Seite selbst muss ohne Redirect-Schleife erreichbar bleiben. Backend-Dienste dürfen nicht über einen zweiten öffentlichen Weg an der Middleware vorbei erreichbar sein.

Ein praktisches Beispiel für eine erste nginx-Seite findest du unter [Traefik und Tiny Pages](05-traefik-tiny-pages.md); den gemessenen Stand der Anmeldung und die Trennung zwischen VPS-Code und öffentlichem Paket unter [Dienste und Authelia](03-dienste-und-authelia.md).

## WireGuard und Standortnetze

Der WireGuard-Container dient als Hub für verschlüsselte Verbindungen. Auf Host und Hub können die Routingentscheidungen unterschiedlich ausfallen. Die [Standort-Anleitung](04-wireguard-standorte.md) zeigt die konkret beobachteten Routen zu Heimnetz und einem weiteren Standort, einschließlich ihrer Grenzen.

## Forgejo

Forgejo stellt Git-Repositories und eine Weboberfläche bereit. Im Beispiel lauschte sein Prozess auf Port `3000` im LXC `100024`. Ein Traefik-Router kann HTTP-Anfragen an diese interne Adresse senden; die tatsächlich eingerichteten Router, SSH-Zugänge und Berechtigungen müssen für jede Anlage gesondert geprüft werden.

Für einen lesenden Basischeck auf dem Proxmox-Host:

```sh
pct status 100024
pct exec 100024 -- ss -ltnp
```

Ein geöffneter Port beweist weder die Anmeldung noch die Repository-Berechtigungen. Für eine eigene Installation dienen die [Forgejo-Dokumentation](https://forgejo.org/docs/latest/) und die Dokumentation der ausgewählten Version als Ausgangspunkt.

## Drop (Teilprojekt onetime-drop)

Der Drop-Dienst ist ein kleines, eigenständiges Python-Programm (Standardbibliothek plus die Bibliothek `cryptography` für AES-256-GCM, keine Datenbank) für **Einmal-Links**: Ein Link, der genau einmal funktioniert und danach verbrennt. In der Beispielanlage läuft er in zwei eigenen Containern, getrennt von Traefik:

| Container | Interner Port | Funktion | Öffentlich? (laut Deploy-Vorlage; am 08.12.2026 nicht erneut gemessen) |
| --- | --- | --- | --- |
| `100029` | `8080` | Einmal-Links hinter Authelia (Secret anzeigen, Secret anfragen, eine geprüfte Aktion) | über den Reverse Proxy, mit Anmeldung |
| `100029` | `8081` | Passwort-geschützte Download-Links **ohne** Anmeldung (das Geheimnis bleibt beim Absender; TTL und Download-Zahl sind begrenzt) | über den Reverse Proxy, ohne Anmeldung |
| `100031` | `8082` | Klassen-Abgabe: Dateien mit Kurzcode hochladen, Galerie mit Kommentaren und Vorschauen | über den Reverse Proxy, Verwaltung hinter Authelia |

Die Ports und Zuordnungen wurden am 08.12.2026 im Container gelesen; ob Traefik die Routen in der eigenen Installation tatsächlich so freigibt, muss dort geprüft werden - ein Ende-zu-Ende-Test über Traefik/Authelia wurde hier nicht durchgeführt.

Die Route auf `8081` hat bewusst keine Anmeldung, weil auch Empfänger ohne Konto einen Download erhalten sollen. Sie ist deshalb nicht über eine leere Portfreigabe geschützt, sondern über Zufallstoken plus Passphrase mit Versuchslimit, TTL und Download-Limit, Rate-Limits pro IP und global sowie ein CrowdSec-Szenario für Bruteforce (`dil-abuse`). Wer das nachbaut, muss diese Gegenmaßnahmen mitübernehmen - sonst entsteht genau der zweite öffentliche Weg an der Middleware vorbei, den die Traefik-Regel oben verbietet.

Innen läuft pro Funktion ein `systemd`-Dienst mit eigenem Benutzer, ohne Root-Rechte und ohne Capabilities, mit Schreibzugriff nur auf sein Datenverzeichnis. Die Bestandteile heißen im Quellcode `onetime_drop.dil` (der Dienst auf `8081`), `onetime_drop.classdrop` (der Dienst auf `8082`) und `onetime_drop` selbst (`8080`); das Installationsskript des öffentlichen Repository deckt nur den `8080`-Dienst ab, die beiden weiteren brauchen die jeweilige Unit und Vorlage. Quellcode, Sicherheitsmodell, Deploy-Vorlagen (systemd-Unit, TOML-Beispiel, Traefik-YAML, CrowdSec-Szenario) und die Tests stehen als eigenes öffentliches Repository: [onetime-drop](https://github.com/WaldemarFech/onetime-drop). Die interne Betreiber-Dokumentation und die Live-Zustände bleiben privat; das öffentliche Repository verwendet Beispielwerte. Für eine eigene Lösung entscheiden insbesondere Zugangskontrolle, Ablaufzeit, Speicherung und Löschung darüber, ob der Dienst zur Aufgabe passt. Teste mit einem eigenen Wegwerfbeispiel, ob Berechtigungen und Ablauf tatsächlich wie gewünscht wirken. Echte geheime Inhalte oder Zugangslinks gehören nicht in die Projektdokumentation.

## OpenCode und Hermes

OpenCode läuft im Beispiel als Dienst in CT `100012`. Die Abfrage zeigte dort einen intern lauschenden Prozess auf Port `4096`; eine erfolgreiche Webanmeldung wurde dabei nicht geprüft. Hermes läuft in CT `100019` als eigener Agentendienst. Seine Installation, Verbindungen und Arbeitsrechte sind an die jeweilige Umgebung gebunden; der laufende Containerstatus allein belegt keine funktionierende Aufgabenausführung. Zugangsdaten und private Agentenspeicher nicht als Beispielmaterial exportieren.

### Hermes in einem eigenen LXC

Im Beispiel l??uft Hermes Agent (NousResearch) als eigener Container statt auf dem PVE-Host. Ein eigener LXC h??lt den Agenten vom Host fern: Der Installer legt einen mehrere Gigabyte gro??en Tool-Bestand an, und der Agent f??hrt Shell-Befehle in seiner Umgebung aus.

Getestet am 15.12.2026 auf Debian 13, unprivilegierter Container, 2 Kerne, 2 GB RAM, 12 GB Disk, interne Adresse im Container-Netz:

```sh
# als root im Container einrichten
apt-get update && apt-get install -y git curl ca-certificates libatomic1
useradd -m -s /bin/bash hermes

# als normaler Benutzer installieren, nicht als root
su - hermes
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

Zwei Punkte, an denen die Installation sonst scheitert:

- **`libatomic1` fehlt** in minimalen Debian-Images. Node bricht dann mit `libatomic.so.1: cannot open shared object file` ab und der Installer endet mit `pm install failed` ??? nachdem er Node, npm, pnpm und Python bereits geladen hat. Das Paket deshalb vorher installieren.
- **`cua-driver`** (Computer-Use) ben??tigt `libX11.so.6`. Auf einem Headless-Server ohne Grafik ist der Treiber ohne Nutzen; der Installer meldet ihn als Warnung, die Installation l??uft weiter. Nur bei Bedarf nachziehen: `apt-get install -y libx11-6`, danach `hermes pm install cua-driver`.

Ergebnis im Test: Kommando unter `~/.local/bin/hermes`, Daten unter `~/.hermes` (rund 3,2 GB). Beim ersten Start wird das Modell gew??hlt (`hermes model`); Zugangsdaten und Schl??ssel geh??ren in die Konfiguration des Dienstbenutzers und nicht in diese Dokumentation.

Der Container braucht keine ??ffentliche Portfreigabe. Soll eine Web-Oberfl??che erreichbar sein, geh??rt sie hinter denselben Reverse Proxy und dieselbe Anmeldung wie die ??brigen Dienste ??? ein offener Port am Agenten ersetzt keine Zugangskontrolle.

## Proxmox Backup Server

Der Backupserver stellt im Beispiel seinen Dienst auf internem Port `8007` im CT `100252` bereit. Ein Backupkonzept sollte mindestens klären: Welche VMs/Container werden gesichert, wo liegt die zweite Kopie, welche Schlüssel werden zum Lesen benötigt und wer darf löschen? Verschlüsselungsschlüssel müssen separat sicher aufbewahrt werden.

Ein **Restore-Test** in einer eigens dafür vorgesehenen Umgebung prüft mehr als ein grüner Backup-Status. Wähle ein eigenes Testziel, stelle keine produktive VM ungefragt zurück und protokolliere, ob Daten und Dienste tatsächlich lesbar bzw. startbar waren. Einzelheiten zur Einrichtung und Wiederherstellung stehen in der [offiziellen PBS-Dokumentation](https://pbs.proxmox.com/docs/).

## Häufige Fehlersuche

1. **Container läuft nicht:** `pct status <ID>` und den Dienststatus im Container prüfen.
2. **Interner Dienst antwortet nicht:** im Container `ss -ltnp` und anschließend vom zugelassenen internen Peer testen.
3. **Traefik zeigt 404:** Routerregel, Hostname und geladenen File-Provider prüfen.
4. **Traefik zeigt 502:** Backend-Adresse, Port, Dienststatus und interne Erreichbarkeit prüfen.
5. **403 oder Anmeldung scheitert:** vorhandene Zugriffsregeln und Logs über den vorgesehenen Administrationsweg prüfen; Sperren nicht umgehen.
6. **Tunnelroute gewählt, aber Ziel antwortet nicht:** Handshake, Peer-Zuordnung, Rückweg und Firewall an beiden Enden untersuchen.

Nie ungefilterte Diagnoseausgaben mit Zugangsdaten, privaten Schlüsseln, öffentlichen WAN-Adressen, echten Kontonamen oder Domainnamen veröffentlichen.
