# BioSphere – Firmware

Hier gibt es die Anleitungen und Firmware-Updates für die **BioSphere**-Lampe.

## Anleitung

- 📖 [**Ausführliche Anleitung (PDF)**](anleitung/BioSphere-Anleitung.pdf) – alle Funktionen, Status-LED, Fragen & Antworten
- 📄 [Kurzanleitung (PDF)](anleitung/BioSphere-Kurzanleitung.pdf) – Einrichten in fünf Schritten

Tipp: Im Browser die PDF öffnen und „Teilen → In Dateien sichern“ bzw. „Herunterladen“ wählen,
dann hast du sie auch ohne Internet griffbereit.

## Firmware

**Neueste Version:** [Releases → Latest](../../releases/latest)

### So spielst du ein Update ein

1. Unter [Releases](../../releases/latest) die Datei `BioSphere-v<Version>.bin` herunterladen.
2. Im selben Netzwerk wie die Lampe http://biosphere.local/ öffnen
   (klappt das nicht, die IP-Adresse der Lampe aus dem Router nehmen).
3. Auf der Seite **Einstellungen** zu **Firmware** gehen, die Datei auswählen und das Update starten.
4. Die Lampe startet neu. Einstellungen, WLAN und Messwerte bleiben erhalten.

Läuft die neue Firmware nicht einwandfrei, kehrt die Lampe beim nächsten Neustart
automatisch zur vorherigen Version zurück.

Prüfsumme der Datei (optional): `SHA256SUMS` im jeweiligen Release.
