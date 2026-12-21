# Lügendetektor

Live-Mimik-Analyse im Browser: Die Webcam (oder ein hochgeladenes Video) wird mit MediaPipe Face Landmarker ausgewertet. Nach einer Ruhephase mit wahren Antworten vergleicht die Seite Blinzeln, Blick, Lippen, Brauen, Kopfbewegung und Mikromimik und zeigt ein Urteil von 0 bis 100.

**Seite öffnen:** https://simonclaudesub-netizen.github.io/luegendetektor/

## So funktioniert's

- **Live-Kamera:** Kamera starten, 15 Sekunden Ruhephase mit wahren Sätzen, dann Fragen beantworten (Knopf im Bild oder Leertaste).
- **Video:** Hochladen oder auf dem Handy aufnehmen. Die ersten Sekunden (höchstens 8) sind die Ruhephase, der Rest wird als Antwort ausgewertet. Am Ende kommt das Urteil.

Das Kamerabild bleibt im Browser. Beim Start werden Programm und Gesichtsmodell (etwa 4 MB) von jsDelivr und Google geladen.

## Wichtig

Zum Spaß gedacht. Mimik verrät Lügen nicht zuverlässig, auch echte Polygraphen nicht. Der Wert zeigt nur, wie stark sich das Gesicht gegenüber der Ruhephase verändert.
