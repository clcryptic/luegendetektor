# Gesichts-Scanner

Gesichtsanalyse im Browser mit MediaPipe Face Landmarker, mit Webcam, Video oder Foto. Zwei Modi:

- **Lippen lesen:** Du lernst ein paar Wörter an: nach dem Countdown das Wort 2,5 Sekunden lang deutlich mit dem Mund formen, jedes zweimal. Falsch erkannte Wörter lassen sich antippen, dann lernt die Seite dazu. Danach erkennt die Seite, welches dieser Wörter du formst, und zeigt live die Mundform (A, O, U, M/B/P …).
- **Face-Rating 1–10:** Misst Symmetrie und Proportionen (Gesichtsdrittel, Augenabstand, Augenneigung, Kieferbreite, Lippen, Nase, Gesichtsform) und verrechnet sie zu einer Note.

**Seite öffnen:** https://simonclaudesub-netizen.github.io/luegendetektor/ (Modus direkt: `#lippen` oder `#rating`)

Kamerabild und Fotos bleiben im Browser. Beim Start werden Programm und Gesichtsmodell (etwa 4 MB) von jsDelivr und Google geladen. Angelernte Wörter werden nur im eigenen Browser gespeichert.

## Wichtig

- Lippenlesen erkennt nur angelernte Wörter. Wörter, die gleich aussehen (M, B und P zum Beispiel), werden leicht verwechselt.
- Schönheit ist subjektiv. Die Idealwerte stammen aus Kunst-Kanons und Schönheitsforen, nicht aus gesicherter Wissenschaft. Licht, Kamerawinkel und Abstand verändern die Note deutlich. Bitte nur das eigene Gesicht scannen oder das von Leuten, die einverstanden sind.
