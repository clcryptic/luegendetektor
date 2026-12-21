# Lügendetektor

Live-Mimik-Analyse im Browser: Die Webcam (oder ein hochgeladenes Video) wird mit MediaPipe Face Landmarker ausgewertet. Vor dem Start lernt die Seite ein persönliches Lügen-Profil aus 8 Ja-Fragen (4 wahr, 4 gelogen) und vergleicht danach jede Antwort damit: Antwortzeit, Blinzeln, Blick, Lippen, Brauen, Kopfbewegung, Mikromimik, Stimme (Mikrofon) und Puls (Hautfarbe).

**Seite öffnen:** https://simonclaudesub-netizen.github.io/luegendetektor/

## So funktioniert's

- **Live-Kamera:** Kamera und Mikrofon erlauben, „Profil erstellen“ und alle 8 Fragen laut mit „Ja“ beantworten, auch wenn es gelogen ist. Danach Fragen stellen (Knopf im Bild oder Leertaste) und mit Ja oder Nein antworten.
- **Video:** Hochladen oder auf dem Handy aufnehmen. Die ersten Sekunden (höchstens 8) sind die Ruhephase, der Rest wird als Antwort ausgewertet. Am Ende kommt das Urteil.

Das Kamerabild bleibt im Browser. Beim Start werden Programm und Gesichtsmodell (etwa 4 MB) von jsDelivr und Google geladen.

## Wichtig

Zum Spaß gedacht. Mimik verrät Lügen nicht zuverlässig, auch echte Polygraphen nicht. Der Wert zeigt nur, wie stark sich das Gesicht gegenüber der Ruhephase verändert.
