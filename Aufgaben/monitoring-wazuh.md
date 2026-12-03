# Auftrag Monitoring der Endpunkte mit Wazuh

**Modul:** M182 · **Name:** Dominik Hausammann · **Datum:** 03.12.2026
**Angestrebte Stufe:** B (D1B) – HIDS in Betrieb nehmen, ergänzt mit der Härtung des eigenen Systems

**Setup:** Die Wazuh-Zentrale (Server, Indexer, Dashboard) läuft als Docker-Container (Single-Node) auf meinem Windows-11-Rechner. Der Wazuh-Agent ist direkt auf demselben Rechner installiert. Ich habe mich bewusst für die Überwachung meines eigenen Geräts entschieden (Hauptvariante des Auftrags) und nicht für eine Ubuntu-VM.

---

## 1. Installation von Wazuh

### 1.1 Voraussetzungen
- Docker Desktop (inkl. Docker Compose)
- Git

Der Wazuh-Indexer braucht den Kernel-Wert `vm.max_map_count` von mindestens 262144. Die Anleitung von Wazuh setzt ihn über WSL. Auf meinem Rechner ist WSL nicht installiert, deshalb habe ich den Wert über einen Container geprüft:

```powershell
docker run --rm alpine sysctl vm.max_map_count
# vm.max_map_count = 262144
```
Docker Desktop setzt den Wert bereits richtig, eine Anpassung war nicht nötig.


### 1.2 Wazuh herunterladen
Ich habe das Repository bewusst **nicht** im OneDrive-Ordner abgelegt, weil OneDrive die vielen Dateien und Zertifikate sonst laufend synchronisiert und Docker stören kann.

```powershell
mkdir C:\wazuh
cd C:\wazuh
git clone https://github.com/wazuh/wazuh-docker.git -b v4.14.7
cd wazuh-docker\single-node
```

### 1.3 Zertifikate erstellen
Die Komponenten kommunizieren verschlüsselt. Dafür werden zuerst Zertifikate generiert:
```powershell
docker compose -f generate-indexer-certs.yml run --rm generator
```

### 1.4 Wazuh starten
```powershell
docker compose up -d
docker ps
```
Es laufen 3 Container:

| Container | Aufgabe | Ports |
|---|---|---|
| wazuh.manager | Server, verarbeitet die Daten der Agents | 1514, 1515 (Agents), 55000 (API) |
| wazuh.indexer | Datenbank, speichert die Daten | 9200 |
| wazuh.dashboard | Weboberfläche | 443 |

![Container](screenshots/04_container.png)

### 1.5 Dashboard
Das Dashboard ist unter `https://localhost` erreichbar (Login `admin` / `SecretPassword`). In einer produktiven Umgebung müsste das Standard-Passwort sofort geändert werden.

![Dashboard](screenshots/05_dashboard_login.png)

### 1.6 Agent installieren
Im Dashboard unter **Agents management → Deploy new agent** wird der Installationsbefehl generiert:
- Betriebssystem: Windows (MSI)
- Server address: `127.0.0.1`
- Agent name: `doeme-pc`

Den Befehl habe ich in PowerShell als Administrator ausgeführt und danach den Dienst gestartet:
```powershell
NET START WazuhSvc
```

Der Agent ist verbunden und aktiv (Windows 11 Pro, Wazuh v4.14.7, Status active):

![Agent aktiv](screenshots/07_agent_active.png)

---

## 2. Testen von Wazuh – Was wird gesammelt?

**System Inventory / IT Hygiene:** Hardware (12 Kerne, 15.8 GB RAM, Intel i7), installierte Software, offene Ports und Prozesse.

![Inventory](screenshots/08_inventory.png)

**Configuration Assessment:** Prüft die Konfiguration nach dem CIS Benchmark (CIS Microsoft Windows 11 Enterprise v3.0.0). Score: **24 %** (114 passed, 359 failed).

![SCA vorher](screenshots/09_sca_vorher.png)

**Vulnerability Detection:** Software mit bekannten Schwachstellen (CVE). Bei mir: **1 Medium** (WhatsApp, CVE-2026-23863).

![Vulnerabilities](screenshots/10_vulnerabilities_vorher.png)

**File Integrity Monitoring:** Änderungen an wichtigen Dateien und Registry-Einträgen.

![FIM](screenshots/11_fim.png)

**Threat Hunting:** Alle Sicherheits-Events und Alerts, nach Level sortiert.

![Threat Hunting](screenshots/12_threat_hunting.png)

**MITRE ATT&CK:** Ordnet Alerts den Angriffstaktiken zu (bei mir z. B. Defense Evasion).

![MITRE](screenshots/13_mitre.png)

---

## 3. Härtung des Systems

### 3.1 Configuration Assessment
Ausgangslage: **Score 24 %** (114 passed, 359 failed, 9 not applicable).

Ich habe die Empfehlungen geprüft und die **Passwort- und Kontosperr-Richtlinien** umgesetzt. Diese sind sicher, sinnvoll und gehören zusammen.

**Vorher:**
```powershell
net accounts
```

**Umsetzung** (PowerShell als Administrator):
```powershell
net accounts /uniquepw:24 /minpwage:1 /minpwlen:14 /lockoutthreshold:5 /lockoutduration:15 /lockoutwindow:15
```
![net accounts nachher](screenshots/15_net_accounts_nachher.png)

| Check | Massnahme | Warum sinnvoll |
|---|---|---|
| 26000 | Die letzten 24 Passwörter dürfen nicht wiederverwendet werden | Verhindert das Wechseln zwischen wenigen alten Passwörtern |
| 26002 | Passwort frühestens nach 1 Tag ändern | Verhindert, dass die History umgangen wird |
| 26003 | Mindestlänge 14 Zeichen | Lange Passwörter sind viel schwerer zu knacken |
| 26005 | Sperre dauert 15 Minuten | Bremst Brute-Force-Angriffe stark |
| 26006 | Sperre nach 5 Fehlversuchen | Schutz gegen Passwort-Raten |
| 26007 | Zähler wird nach 15 Minuten zurückgesetzt | Tippfehler führen nicht dauerhaft zur Sperre |

**Bewusst NICHT umgesetzt:**

| Check | Grund |
|---|---|
| 26008 – Microsoft-Konten blockieren | Ich melde mich mit einem Microsoft-Konto an. Mit dieser Einstellung könnte ich mich nicht mehr anmelden. Die Empfehlung ist für Firmen-PCs in einer Domäne gedacht. |
| 26004 – Relax minimum password length limits | Nur nötig für Passwortrichtlinien mit mehr als 14 Zeichen über Gruppenrichtlinien. Für einen privaten PC ohne Domäne bringt es nichts. |

**Ergebnis nach neuem Scan** (`Restart-Service WazuhSvc`):

| | Vorher | Nachher |
|---|---|---|
| Passed | 114 | **120** |
| Failed | 359 | **353** |
| Score | 24 % | **25 %** |

Alle 6 umgesetzten Checks stehen jetzt auf **Passed**. Der Score steigt nur um 1 %, weil der Benchmark 482 Checks umfasst.

![SCA nachher](screenshots/16_sca_nachher.png)

### 3.2 Vulnerability Detection
Wazuh hat eine Schwachstelle gefunden:

| Software | Version | CVE | Schweregrad |
|---|---|---|---|
| WhatsApp | 2.2647.101.0 | CVE-2026-23863 (Attachment Spoofing) | Medium (6.5) |

(siehe Screenshot in Kapitel 2)

**Massnahme:** WhatsApp über den Microsoft Store aktualisiert und den Agent neu gestartet.

**Ergebnis:** Die Schwachstelle wird weiterhin angezeigt. Ich habe nachgeprüft:
```powershell
Get-AppxPackage *WhatsApp* | Select-Object Name, Version
# 5319275A.WhatsAppDesktop 2.2647.101.0
```
Wazuh kennt also die aktuelle Version. Laut Hersteller ist die Lücke ab Version **2.3000.1032164386.258709** behoben. Wazuh vergleicht die Versionsnummern rein numerisch (2.2647 < 2.3000) und meldet die Software deshalb als verwundbar. Die Schwachstelle wurde aber im Mai 2026 veröffentlicht, meine Version stammt vom Ende 2026 mit einem neuen Versionsschema (2.**26**47). Es handelt sich sehr wahrscheinlich um einen **False Positive**.


---

## 4. Fazit

Wazuh hat mich positiv überrascht. Mit Docker war die Installation in wenigen Schritten erledigt, und nach wenigen Minuten hatte ich einen sehr detaillierten Überblick über meinen eigenen Rechner: Hardware, installierte Software, Konfigurationsschwächen und Schwachstellen – alles an einem Ort.

**Was mir gefallen hat:**
- Die Installation mit Docker ist einfach und schnell.
- Configuration Assessment zeigt zu jedem Fehler direkt, wie man ihn behebt.
- Man sieht sofort den Effekt einer Massnahme im Score.

**Was schwierig war:**
- Die Anleitung geht von WSL aus, das auf meinem Rechner nicht installiert ist. Ich musste einen anderen Weg finden, um `vm.max_map_count` zu prüfen.
- Der CIS-Benchmark ist für Firmen-PCs gemacht. Viele Empfehlungen passen nicht zu einem privaten Rechner (z. B. Microsoft-Konten blockieren). Man muss jede Empfehlung selbst beurteilen.
- Wazuh arbeitet mit Scan-Intervallen, Änderungen sind nicht sofort sichtbar.

**Was ich gelernt habe:**
- Ein HIDS liefert sehr viele Informationen, aber man darf ihnen nicht blind vertrauen. Das WhatsApp-Beispiel zeigt, dass ein Tool auch False Positives meldet. Man muss die Funde kritisch prüfen.
- Härtung heisst nicht, alles umzusetzen, was empfohlen wird, sondern das Sinnvolle für die eigene Situation auszuwählen.
- Ein Score von 24 % klingt schlecht, ist aber für einen privaten Rechner gegenüber einem Firmen-Benchmark normal.

**Meine Meinung:** Für ein Unternehmen ist Wazuh ein sehr starkes, kostenloses Werkzeug, um viele Endpunkte zentral zu überwachen und zu härten. Für einen einzelnen privaten Rechner ist es eher zu gross, aber zum Lernen ideal.

---

## Quellen
- Wazuh Docker-Installation: https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html
- CVE-2026-23863: https://nvd.nist.gov/vuln/detail/CVE-2026-23863
- Auftrag: https://gitlab.com/ch-tbz-it/Stud/m182/m182/-/blob/KES/auftraege/monitoring_mit_wazuh.md
