# Aerobic

Trainings-App mit 3 Liedern, je 5 Übungen und 15 Sekunden pro Übung. Nach der 5. Übung startet automatisch das nächste Lied.

## Starten

`index.html` über einen Webserver öffnen, zum Beispiel mit GitHub Pages (Settings → Pages → Branch `main`) oder lokal:

```
python3 -m http.server
```

## Musik

Pro Lied gibt es zwei Wege:

- **Spotify:** läuft über den eingebetteten Player. Ohne Anmeldung bei Spotify im selben Browser ist meist nur eine kurze Vorschau zu hören. Manche Handys verlangen, dass man einmal selbst im Player auf Play tippt.
- **Eigene Datei:** eine Musikdatei vom Gerät wählen. Sie bleibt im Browser auf diesem Gerät und wird nicht hochgeladen.

## Drop einstellen

Auf der Startseite beim Lied „Musik und Drop einstellen“ öffnen, das Lied abspielen und beim Drop auf „Drop jetzt!“ tippen. Danach in Schritten von 0,1 oder 1 Sekunde korrigieren und wählen, welche Übung beim Drop beginnt. Das Training startet das Lied an der passenden Stelle und richtet sich nach der Musik.

## 8er-Takt

Die Anzeige zählt von 1 bis 8. Als Startwert sind für alle Lieder 128 BPM eingetragen, das ist nicht gemessen. Mit „Tap“ auf der 1 beginnen und im Takt weitertippen: Ab vier Tipps wird das Tempo gemessen und auf dem Gerät gespeichert.

## Anpassen

Übungen stehen in `index.html` in der Liste `EX`, Lieder in `SONGS`.
