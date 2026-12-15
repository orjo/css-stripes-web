# CSS-Streifen

Zwölf erdfarbene Streifen, gezeichnet nur mit HTML und CSS: Jeder Streifen ist eine
`clip-path`-Fläche, deren Kanten CSS selbst mit `sin()`/`cos()` berechnet. Die Streifen
bleiben einfärbig, verformen sich asymmetrisch und kreuzen sich nie.

Mit einer Audiodatei oder dem Mikrofon reagieren sie auf Musik: Lautstärke, Bass, Mitten
und Höhen steuern Wellen, Asymmetrie und Tempo; Kick und Snare schieben weich an.
JavaScript liest dafür nur das Spektrum (Web Audio) und setzt CSS-Variablen.

Alles steckt in einer einzigen Datei: `index.html`. Einfach im Browser öffnen.

- Das Mikrofon funktioniert nur über `https://` oder `localhost`.
- Audiodateien bleiben im Browser und werden nirgends hochgeladen.
- Eigene Presets werden im Browser (localStorage) gespeichert.
