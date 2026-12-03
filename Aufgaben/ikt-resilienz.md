# IKT-Resilienz

**Modul:** M182 · **Auftrag:** IKT-Minimalstandard

Grundlage: *IKT-Minimalstandard – Minimalstandard zur Verbesserung der IKT-Resilienz* (BWL 2018, aktuelle Version 2023, heute zuständig: Bundesamt für Cybersicherheit BACS).

---

## Allgemeine Fragen

### 1. Erklären Sie den Begriff IKT-Resilienz.
IKT steht für **Informations- und Kommunikationstechnologie**. **Resilienz** heisst Widerstandsfähigkeit.

IKT-Resilienz ist die Fähigkeit von IT-Systemen und Organisationen, Störungen und Cyberangriffe auszuhalten, den Betrieb möglichst aufrechtzuerhalten und sich nach einem Vorfall schnell wieder zu erholen. Es geht also nicht nur darum, Angriffe zu verhindern, sondern auch darum, sie zu erkennen, richtig zu reagieren und den Normalbetrieb wiederherzustellen.

### 2. Welche fünf Funktionen umfasst der IKT-Minimalstandard?
Der Standard übernimmt die fünf Funktionen aus dem NIST Cybersecurity Framework:

| Funktion | Bedeutung |
|---|---|
| **1. Identifizieren** (Identify) | Wissen, welche Geräte, Systeme und Daten man hat, welche Risiken bestehen und wer verantwortlich ist |
| **2. Schützen** (Protect) | Massnahmen zum Schutz: Zugriffskontrolle, Schulung, Datensicherheit, Wartung, Schutztechnik |
| **3. Detektieren** (Detect) | Angriffe und Auffälligkeiten rechtzeitig erkennen, z. B. durch laufendes Monitoring |
| **4. Reagieren** (Respond) | Auf erkannte Vorfälle reagieren: planen, kommunizieren, analysieren, Schaden begrenzen |
| **5. Wiederherstellen** (Recover) | Systeme nach einem Vorfall wiederherstellen und aus dem Vorfall lernen |

---

## Dokument: Minimalstandard zur Verbesserung der IKT-Resilienz

### IKT-Sicherheitsgrundsätze

### 3. Fassen Sie die Management Summary in eigenen Worten zusammen.
Der IKT-Minimalstandard ist eine **Empfehlung**, mit der Unternehmen ihre IKT-Resilienz verbessern können. Er richtet sich vor allem an Betreiber von **kritischen Infrastrukturen** (z. B. Strom, Wasser, Verkehr), kann aber von jeder Organisation kostenlos genutzt werden.

Der Standard besteht aus drei Teilen:
1. **Grundlagen:** Hintergrundwissen zur IKT-Sicherheit
2. **Framework:** über 100 konkrete Massnahmen, geordnet nach den fünf Funktionen (Identifizieren, Schützen, Detektieren, Reagieren, Wiederherstellen)
3. **Selbstbeurteilung:** ein Excel-Tool, mit dem ein Unternehmen prüfen kann, wie gut es die Massnahmen umsetzt. Das Ergebnis kann auch von externen Prüfern kontrolliert und mit anderen Unternehmen verglichen werden.

### Einführung in den IKT-Minimalstandard

### 4. Wann (in welcher Phase des Projektes) müssen die IKT-Sicherheitsgrundsätze festgelegt werden?
**Ganz am Anfang**, also in der Planungs- bzw. Initialisierungsphase, **bevor** die IKT-Sicherheit operativ umgesetzt wird.

### 5. Begründen Sie weshalb.
Die Grundsätze legen die Regeln, Prozesse, Verantwortlichkeiten und Messgrössen fest. Sie beantworten die Fragen:
- **Was** wird gemacht?
- **Wie** wird es gemacht?
- **Wer** ist verantwortlich?
- **Wie** wird der Erfolg gemessen?

Ohne diese Grundlage kann man die Sicherheit nicht sinnvoll planen und steuern. Massnahmen würden sonst zufällig und unkoordiniert umgesetzt. Ausserdem ist es viel teurer, Sicherheit nachträglich in ein fertiges System einzubauen, als sie von Anfang an mitzuplanen (*Security by Design*).

### Defense-in-Depth

### 6. Erklären Sie den Begriff Defense-in-Depth in eigenen Worten.
Defense-in-Depth heisst **"Verteidigung in der Tiefe"**. Man verlässt sich nicht auf eine einzige Schutzmassnahme, sondern kombiniert **mehrere Schutzschichten** hintereinander, z. B. Firewall, Virenschutz, Zugriffsrechte, Monitoring, Backups und Schulung der Mitarbeitenden.

Wenn ein Angreifer eine Schicht überwindet, stoppt ihn die nächste. So wird ein Angriff schwieriger, wird eher erkannt, und der Schaden bleibt kleiner. Man kann es mit einer Burg vergleichen: Graben, Mauer, Tor und Wachen schützen gemeinsam besser als nur eine hohe Mauer.

### 7. Was bedeuten die Abkürzungen ICS und APT?
- **ICS = Industrial Control Systems:** industrielle Steuerungssysteme, mit denen Anlagen und Prozesse gesteuert und überwacht werden (z. B. Kraftwerke, Wasserversorgung). Dazu gehören Sensoren, Steuerungen, Leitungen und Leitstellen. Oft wird auch der Begriff **SCADA** verwendet.
- **APT = Advanced Persistent Threat:** ein gezielter, gut vorbereiteter Angriff, bei dem sich der Angreifer über lange Zeit unbemerkt in einem System festsetzt.

### 8. Definieren Sie, was mit "lang unentdeckt bleiben" gemeint ist.
Ein Angreifer ist bereits im System, wird aber über Wochen, Monate oder sogar Jahre **nicht bemerkt**. In dieser Zeit kann er sich ausbreiten, Daten sammeln oder einen Angriff vorbereiten.

Bei ICS ist das besonders gefährlich, weil diese Systeme sehr komplex sind, oft alt sind und selten überwacht werden. Schwachstellen und Eindringlinge bleiben deshalb lange verborgen.

### 9. Zählen Sie typische ICS-Angriffsmethoden auf.
- Angriffe über das Internet auf ICS, die online erreichbar sind, um einen dauerhaften Fernzugriff einzurichten
- Fernzugriff mit gestohlenen Zugangsdaten
- Ausnutzen von Schwachstellen in Weboberflächen
- Schadsoftware über infizierte Wechseldatenträger (USB-Sticks, Smartphones)
- Angriffe auf die Büro-IT (Phishing, Drive-by-Infektionen), um von dort über Schnittstellen in die ICS-Umgebung zu gelangen

### 10. Zählen Sie Faktoren auf, die bei der Anwendung eines Defense-in-Depth Konzeptes zu berücksichtigen sind.
- **Kosten**, um alte Systeme (Legacy) auf den aktuellen Sicherheitsstand zu bringen
- Der Trend, ICS immer stärker mit dem **Firmennetzwerk** zu verbinden
- **Fernzugriffe** von Benutzern auf IT- und ICS-Umgebungen
- **Vertrauen in die Lieferkette** (Hersteller, Lieferanten, Dienstleister)
- Moderne Möglichkeiten, ICS-spezifische **Protokolle zu überwachen und zu schützen**
- **Fachwissen** über neue Bedrohungen für ICS aktuell halten

---

## NIST Framework

### 11. Welche Begriffe verbergen sich hinter NIST?
**NIST = National Institute of Standards and Technology**. Das ist eine Behörde des US-Handelsministeriums, die Standards und Richtlinien entwickelt, unter anderem das **NIST Cybersecurity Framework**. Für industrielle Steuerungssysteme gibt es zusätzlich die Richtlinie **NIST SP 800-82**.

### 12. Was ist das Ziel des NIST-Frameworks?
Das NIST-Framework soll Betreibern von kritischen Infrastrukturen und anderen Organisationen helfen, ihre **Widerstandsfähigkeit gegen Cyberrisiken selbstständig zu verbessern**.

Dazu bietet es:
- eine gemeinsame Struktur mit den **fünf Funktionen** (Identifizieren, Schützen, Detektieren, Reagieren, Wiederherstellen)
- einen **risikobasierten** Ansatz, der auf bestehenden Standards und Best Practices aufbaut
- **Technologieneutralität**, damit es für jede Organisation passt
- vier **Implementation Tiers**, mit denen man den eigenen Reifegrad einschätzen kann (von Tier 1 "teilweise" bis Tier 4 "dynamisch/adaptiv")

So kann ein Unternehmen feststellen, wo es heute steht, wo es hin will und welche Massnahmen dafür nötig sind.

---

## Quellen
- Medienmitteilung BWL vom 27.08.2018: https://www.admin.ch/gov/de/start/dokumentation/medienmitteilungen.msg-id-71944.html
- IKT-Minimalstandards (BACS): https://www.bacs.admin.ch/de/ikt-minimalstandards
- IKT-Minimalstandard 2023 (PDF): https://www.bacs.admin.ch/dam/de/sd-web/dJRSfIeFXoTP/ikt-minimalstandard-2023-de.pdf

---

*Dominik Hausammann · 03.12.2026 · IKT-Resilienz*
