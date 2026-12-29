# Aerobic

Trainings-App mit 3 Liedern, je 5 Übungen und 15 Sekunden pro Übung. Nach der 5. Übung startet automatisch das nächste Lied.

## Starten

`index.html` über einen Webserver öffnen, zum Beispiel mit GitHub Pages (Settings → Pages → Branch `main`) oder lokal:

```
python3 -m http.server
```

## Musik

Es gibt drei Wege:

- **Spotify-App verbinden (Premium):** Die Seite steuert die Spotify-App auf dem Gerät. Die Einrichtung mit einer eigenen Client ID steht Schritt für Schritt auf der Startseite. Die Client ID und die Anmeldung bleiben im Browser.
- **Eingebetteter Player:** läuft ohne Einrichtung, spielt auf dem iPhone aber nur eine kurze Vorschau, auch wenn man angemeldet ist.
- **Eigene Datei:** eine Musikdatei vom Gerät wählen. Sie bleibt im Browser auf diesem Gerät und wird nicht hochgeladen.

## Drop einstellen

Auf der Startseite beim Lied „Musik und Drop einstellen“ öffnen, das Lied abspielen und beim Drop auf „Drop jetzt!“ tippen. Danach in Schritten von 0,1 oder 1 Sekunde korrigieren und wählen, welche Übung beim Drop beginnt. Das Training startet das Lied an der passenden Stelle und richtet sich nach der Musik.

## 8er-Takt

Die Figur erreicht jede Pose genau auf dem Schlag. Hinterlegt sind 122, 137 und 145 BPM (Angaben von Tunebat). Die Zählung richtet sich nach dem Drop. Sitzt sie nicht, im Training mit „Tap“ auf der 1 beginnen und im Takt weitertippen: Ab vier Tipps wird die Lage gespeichert, ab 17 Tipps auch das Tempo korrigiert.

## Anpassen

Übungen stehen in `index.html` in der Liste `EX`, Lieder in `SONGS`.
