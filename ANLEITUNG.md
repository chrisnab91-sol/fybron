# Fybron Ride – Fahrrad-App fürs iPhone

Die App zeigt Fahrdaten und Umgebungsdaten auf vier Bildschirmen. Zwischen ihnen wechseln Sie über die Leiste unten oder durch Wischen.

| Bildschirm | Inhalt |
|---|---|
| **Fahrt** | großes Tempo, Fahrzeit, Strecke, Ø/Max-Tempo, Höhe, Anstieg, Steigung, Fahrtrichtung; Start/Pause/Beenden |
| **Karte** | Google Maps als kleines Fenster mit Fahrrad-Route zum Ziel, darunter Tempo, Strecke, Wind; Knopf „Navigation in Google Maps“ |
| **Umgebung** | Wetter am aktuellen Ort, Wind mit Gegen-/Rücken-/Seitenwind passend zur Fahrtrichtung, Regenwahrscheinlichkeit, Sonnenuntergang, UV, Luftqualität, Pollen, Warnhinweise |
| **Verlauf** | gespeicherte Fahrten mit Summen; Einstellungen (Bildschirm wach halten, helles Design, Auto-Pause) |

**Zwei Fahrräder:** Unter *Verlauf › Fahrrad* wählen Sie **Fybron 5** oder **Kathmandu**. Die Wahl steht oben neben „Fahrt“. Jede Fahrt wird mit ihrem Fahrrad gespeichert. Im Verlauf lassen sich die Fahrten nach Fahrrad filtern, auch die Summen. Ältere Fahrten zählen zum Fybron.

Alle Daten bleiben auf dem iPhone. Die App braucht kein Konto und verursacht keine Kosten.

## Was die App nicht kann

- **Keine Bosch-Daten:** Akkustand, Trittfrequenz, Fahrerleistung und Unterstützungsstufe liefert Bosch über die „Live Data Interface“ nur an Bluetooth-Zubehör. Auf dem iPhone kann eine Web-App das nicht empfangen. Das Tempo kommt deshalb vom GPS des iPhones.
- **Kein Ersatz für die Bosch-App „eBike Flow“:** Für Software-Updates, eBike Lock, Diebstahlschutz und die Einstellungen am Display (Kiox 300 am Fybron, beim Kathmandu je nach Ausstattung) brauchen Sie die eBike Flow App weiterhin. Beide Fahrräder lassen sich dort im selben Konto anlegen.

## Installation (einmalig, ca. 10 Minuten)

Eine iPhone-App, die nicht aus dem App Store kommt, braucht eine Internetadresse. Dafür nutzen wir **GitHub Pages**, das ist kostenlos.

1. **Konto anlegen:** Auf https://github.com ein kostenloses Konto erstellen.
2. **Ablage anlegen:** Oben rechts auf **+** und dann **New repository** tippen. Als Name `fybron` eintragen, **Public** wählen und auf **Create repository** tippen.
3. **Dateien hochladen:** Auf der neuen Seite **uploading an existing file** anklicken. Die 7 Dateien aus diesem Ordner hineinziehen: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png` und diese Anleitung. Dann auf **Commit changes** klicken.
4. **Veröffentlichen:** Unter **Settings** auf **Pages** gehen. Bei *Source* „Deploy from a branch“ wählen, als Branch `main` und den Ordner `/ (root)`. Dann auf **Save** klicken. Nach 1–2 Minuten steht dort die Adresse, zum Beispiel `https://IHRNAME.github.io/fybron/`.
5. **Aufs iPhone holen:** Die Adresse in **Safari** öffnen und auf das **Teilen**-Symbol tippen. Dort **„Zum Home-Bildschirm“** wählen und mit **Hinzufügen** bestätigen.
6. **App starten:** Das rote Symbol „Fybron“ öffnen und auf **Start** tippen. Die Frage nach dem Standort mit **Erlauben** beantworten.

Für den Wetterbericht, die Karte und die Navigation braucht das iPhone mobiles Internet.

## Tipps für unterwegs

- **Handyhalter:** Bosch bietet für das Smart System einen eigenen Handyhalter an, den „SmartphoneGrip“. Er sitzt auf der Kiox-Halterung. Jeder Lenker-Handyhalter funktioniert ebenso.
- **Navigation:** Ziel eingeben und auf **Route** tippen. Das kleine Kartenfenster zeigt dann die Fahrrad-Route. Für Sprachansagen auf **Navigation in Google Maps** tippen, dafür muss die Google-Maps-App installiert sein. Zurück zur Fahrrad-App geht es oben links über „◀ Fybron“. Die Fahrt zeichnet währenddessen weiter auf.
- **Akku sparen:** Die Option „Bildschirm wach halten“ verbraucht mehr Strom. Bei langen Touren empfiehlt sich eine Powerbank.
- **Standort ist gesperrt:** In den iPhone-Einstellungen unter *Datenschutz & Sicherheit › Ortungsdienste › Safari-Websites* „Beim Verwenden der App“ einstellen.

## Updates

Geänderte Dateien wieder in die GitHub-Ablage `fybron` hochladen und vorhandene Dateien dabei überschreiben. Das iPhone lädt die neue Version beim nächsten Start der App.
