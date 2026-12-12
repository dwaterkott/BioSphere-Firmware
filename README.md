# BioSphere – Firmware

Hier gibt es die Anleitungen und Firmware-Updates für die **BioSphere**-Lampe.

## Anleitung

- 📖 [**Ausführliche Anleitung (PDF)**](anleitung/BioSphere-Anleitung.pdf) – alle Funktionen, Status-LED, Fragen & Antworten
- 📄 [Kurzanleitung (PDF)](anleitung/BioSphere-Kurzanleitung.pdf) – Einrichten in fünf Schritten
- 🌿 [Bepflanzung (PDF)](anleitung/BioSphere-Bepflanzung.pdf) – Glas aufbauen und bepflanzen

Tipp: Im Browser die PDF öffnen und „Teilen → In Dateien sichern“ bzw. „Herunterladen“ wählen,
dann hast du sie auch ohne Internet griffbereit.

## Firmware

**Neueste Version:** [Releases → Latest](../../releases/latest) – was neu ist, steht jeweils im Release.

> **Update auf 0.6.0:** Beim ersten Start mit 0.6.0 setzt sich die Lampe einmalig auf den Auslieferungszustand
> zurück. Danach das WLAN über ihr Einrichtungs-WLAN `BioSphere-XXXX` neu einrichten – Passwort von der
> Gerätekarte, die der Lampe beiliegt.

### So spielst du ein Update ein

**Direkt aus der Lampe (empfohlen):** Die Lampe sucht einmal am Tag selbst nach neuer Firmware und zeigt dann
oben einen Hinweis. Unter **Einstellungen → Firmware-Update** auf **Nach Update suchen** und dann
**Jetzt installieren** tippen.

**Von Hand (z. B. ohne Internet an der Lampe):**

1. Unter [Releases](../../releases/latest) die Datei `BioSphere-v<Version>.bin` herunterladen.
2. Im selben Netzwerk wie die Lampe http://biosphere.local/ öffnen
   (klappt das nicht, die IP-Adresse der Lampe aus dem Router nehmen).
3. **Einstellungen → Firmware-Update → Firmware-Datei von Hand einspielen**, die Datei auswählen und das
   Update starten (dafür musst du angemeldet sein).
4. Die Lampe startet neu. Einstellungen, WLAN und Messwerte bleiben erhalten (Ausnahme: das Update auf 0.6.0).

Die Lampe nimmt nur offizielle, signierte BioSphere-Firmware an. Läuft eine neue Firmware nicht einwandfrei,
kehrt sie automatisch zur vorherigen Version zurück.

Prüfsumme der Datei (optional): `SHA256SUMS` im jeweiligen Release.
