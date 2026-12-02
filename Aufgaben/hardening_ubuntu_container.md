# Systemhärtung eines Ubuntu Docker Containers

**Dominik Hausammann** · Modul 182 – Systemsicherheit implementieren · 02.12.2026

In dieser Aufgabe habe ich einen frischen Ubuntu-Container (`ubuntu:22.04`) genommen, mit ein paar typischen Tools und SSH ausgestattet und ihn anschliessend Schritt für Schritt gehärtet. Ziel war, die typischen Härtungsmassnahmen praktisch anzuwenden und zu verstehen, was im Container wirklich greift – und was nicht.

Vorbereitet habe ich den Container so:
```bash
docker run -it --name hardeninglab ubuntu:22.04 /bin/bash
apt update
apt install -y openssh-server net-tools nano iproute2
mkdir -p /run/sshd
/usr/sbin/sshd -D &
```

---

## 1. IST-Zustand (vor der Härtung)

**Offene Ports** (`ss -tuln`):

| Port | Adresse | Dienst |
|---|---|---|
| 22/tcp | 0.0.0.0:22 | SSH (IPv4) |
| 22/tcp | [::]:22 | SSH (IPv6) |

→ Nur SSH ist offen, aber gleich auf IPv4 **und** IPv6.

**Laufende Prozesse** (`ps aux`): im Wesentlichen nur `/bin/bash` und der `sshd`-Listener.

**Benutzerkonten** (`cat /etc/passwd`): Nur `root` hat eine echte Login-Shell (`/bin/bash`). Alle anderen Einträge sind System-Accounts mit `/usr/sbin/nologin`. Es gibt keinen normalen Benutzer.

**Benutzerverzeichnisse** (`ls /home`): leer.

<img width="1778" height="867" alt="image" src="https://github.com/user-attachments/assets/c72c2c3a-3e7c-4d96-8553-e5a86f83a8e0" />


Kurz gesagt: ein ungehärteter Container, bei dem man sich direkt als root per SSH anmelden könnte.

---

## 2. Durchgeführte Härtungsmassnahmen

Für jede Massnahme: *Was habe ich gemacht? Warum ist das sicher? Wie prüfe ich, dass es wirkt?*

### M1 – SSH-Root-Login deaktivieren
- **Was:** In `/etc/ssh/sshd_config` den Wert `PermitRootLogin no` gesetzt.
- **Warum sicher:** `root` ist das mächtigste und überall bekannte Konto. Wer sich nicht mehr direkt als root anmelden kann, muss zuerst einen gültigen Benutzer samt Passwort finden und dann noch dessen Rechte erhöhen – zwei Hürden statt einer.
- **Prüfen:** `grep PermitRootLogin /etc/ssh/sshd_config` → zeigt `PermitRootLogin no`.

### M2 – Starkes Passwort für root
- **Was:** Mit `passwd root` ein starkes Passwort gesetzt.
- **Warum sicher:** Ein langes, komplexes Passwort macht Brute-Force- und Wörterbuch-Angriffe praktisch unbrauchbar.
- **Prüfen:** `passwd -S root` → Status `P` (gültiges Passwort gesetzt).

### M3 – Separaten Benutzer mit sudo-Rechten anlegen
- **Was:** `adduser student`, danach `usermod -aG sudo student` (dazu `sudo` installiert).
- **Warum sicher:** Man arbeitet im Alltag als normaler Benutzer und holt sich root-Rechte nur gezielt über `sudo`. Das begrenzt Schäden und macht nachvollziehbar, wer was tut.
- **Prüfen:** `id student` → `uid=1000(student) ... groups=...,27(sudo)`.

### M4 – Unnötige Pakete entfernen
- **Was:** `apt remove -y wget` (ein reiner SSH-Container braucht kein Download-Tool).
- **Warum sicher:** Weniger installierte Software = kleinere Angriffsfläche. Tools wie `wget` werden von Angreifern gern zum Nachladen von Schadcode missbraucht.
- **Prüfen:** `which wget` → keine Ausgabe mehr.

### M5 – Firewall (UFW) *(im Container nicht möglich)*
- **Was:** `ufw` installiert und `ufw allow ssh` + `ufw enable` versucht.
- **Ergebnis:** Fehlgeschlagen mit `ERROR: problem running ufw-init` und `iptables ... Permission denied (you must be root)`.
- **Erklärung / warum das so ist:** Ein Container teilt sich den Netzwerk-Kernel mit dem Host und hat standardmässig nicht die Rechte (NET_ADMIN), netfilter-/iptables-Regeln zu setzen. Eine Firewall gehört deshalb **nicht in den Container**, sondern auf die Host- bzw. Docker-Ebene – z. B. indem man im `docker run`/Compose nur die wirklich nötigen Ports veröffentlicht, oder über die Firewall des Hosts.
- **Prüfen:** Die Fehlermeldung selbst zeigt, dass UFW im Container nicht greift; `ufw status` bleibt wirkungslos.

<img width="921" height="640" alt="image" src="https://github.com/user-attachments/assets/e93e6dd6-426e-4863-8e62-480800db94b2" />


### M6 – TCP-/UDP-Ports erneut prüfen
- **Was:** Nach den Massnahmen erneut `ss -tuln`.
- **Ergebnis:** Zu diesem Zeitpunkt noch `0.0.0.0:22` **und** `[::]:22` – die IPv6-Reduktion folgt in M7.

### M7 – IPv6 reduzieren
- **Was:** Zuerst der Weg aus dem Auftrag: `net.ipv6.conf.all.disable_ipv6 = 1` in `/etc/sysctl.conf` + `sysctl -p`. Das schlägt im Container fehl (`Read-only file system`, `/proc/sys` ist nicht schreibbar). Als container-taugliche Anpassung habe ich SSH auf IPv4 beschränkt: `AddressFamily inet` in `/etc/ssh/sshd_config` und `sshd` neu gestartet.
- **Warum sicher:** SSH lauschte unnötig auch auf IPv6 (`[::]:22`). Weniger offene Adressen bedeuten weniger Angriffsfläche.
- **Prüfen:** `ss -tuln` → `[::]:22` ist weg, es bleibt nur noch `0.0.0.0:22`.

<img width="1758" height="58" alt="image" src="https://github.com/user-attachments/assets/e5617e30-235c-4285-8d98-6dfed5f57ff9" />

### M8 – Unnötige Software entfernen
- **Was:** `apt remove -y nano net-tools`.
- **Warum sicher:** Ein Editor und alte Netzwerk-Tools werden im Betrieb eines reinen SSH-Containers nicht gebraucht. Weniger Werkzeuge = weniger, was ein Angreifer nach einem Einbruch nutzen könnte.
- **Prüfen:** `which nano` und `which netstat` → keine Ausgabe mehr.

---

## 3. Container speichern

Nach der Härtung habe ich den Zustand als neues Image gesichert:
```bash
exit
docker commit hardeninglab hardened-ubuntu
```
Später lässt sich der gehärtete Container so wieder starten:
```bash
docker run -it hardened-ubuntu /bin/bash
# im Container den SSH-Dienst starten:
/usr/sbin/sshd
```
Prüfen, dass das Image existiert: `docker images` → Eintrag `hardened-ubuntu`.

<img width="743" height="131" alt="image" src="https://github.com/user-attachments/assets/b08aa7d1-e22c-4896-8d25-8750bbaa5d57" />


---

## 4. Bonus: Lynis-Audit (CIS-Check)

Zusätzlich habe ich den gehärteten Container mit **Lynis** gescannt – einem automatisierten Audit-Tool, das ein System u. a. gegen CIS-Benchmark-Empfehlungen prüft:
```bash
apt install -y lynis
lynis audit system
```

Ergebnis:
- **Hardening index: 57 / 100**
- 3 Warnings
- 42 Suggestions

Der Wert ist für einen minimalen Container plausibel: Einige Checks (z. B. Firewall oder Kernel-Parameter) kann Lynis im Container gar nicht sinnvoll bewerten, weil diese Verantwortung auf dem Host liegt. Die Suggestions sind trotzdem ein guter Ausgangspunkt für weitere Härtung.

<img width="554" height="59" alt="image" src="https://github.com/user-attachments/assets/9dcb2097-8750-4578-94f2-03b078df81ee" />


---

## 5. Reflexion

**Welche Dienste waren unnötig offen?**
Im minimalen Container lief ohnehin nur SSH. Unnötig war aber, dass SSH gleichzeitig auf IPv6 (`[::]:22`) lauschte, obwohl das hier gar nicht gebraucht wird. Das habe ich mit `AddressFamily inet` entfernt.

**Welche Konfiguration war besonders sicherheitsrelevant?**
Klar die SSH- und Benutzer-Konfiguration: root-Login per SSH deaktivieren, ein starkes root-Passwort und ein separater Benutzer mit sudo. Damit kann sich niemand mehr direkt als root anmelden – das ist der grösste Hebel gegen typische Angriffe.

**Wie unterscheidet sich ein gehärteter Container von einem „Vanilla"-Image?**
Das Vanilla-Image erlaubt direkten root-Login, hat keinerlei Firewall- oder SSH-Härtung und bringt mehr Pakete mit als nötig. Mein gehärteter Container hat root-Login aus, einen eigenen sudo-Benutzer, weniger installierte Software, SSH nur auf IPv4 und ist dadurch deutlich kleiner in der Angriffsfläche.

**KI-Einsatz: Wo hat sie geholfen, wo lag sie daneben, wo musste ich anpassen?**
An einzelnen Stellen habe ich eine kleine Hilfe genutzt, vor allem um die Befehle und ihren Zweck besser zu verstehen – also warum eine Massnahme sicher ist und wie ich sie prüfe.

---

## 6. Fazit

Die wirksamsten Massnahmen waren hier die SSH-Härtung (kein root-Login, starkes Passwort, eigener sudo-User) und das Verkleinern der Angriffsfläche (weniger Pakete, nur IPv4). Spannend war zu sehen, dass klassische Server-Massnahmen wie UFW oder `sysctl` im Container nicht funktionieren – weil die Grenze der Verantwortung dort auf dem Host liegt. Ein Container ist schon ab Werk relativ schlank, der grösste Gewinn kommt aus Konfiguration und dem Entfernen von Unnötigem.
