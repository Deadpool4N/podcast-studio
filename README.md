# Podcast Studio

Podcasts direkt im Browser aufnehmen – mit Gästen, Kamera, Bildschirm teilen und Soundeffekten.

**Live:** https://deadpool4n.github.io/podcast-studio/

## Funktionen

- Aufnahme mit einem Klick (Start, Pause, Stopp) – startet bei allen Gästen gleichzeitig
- Anrufe mit bis zu 4 Personen, Ton in Höchstqualität (Opus 510 kbit/s)
- Kamera an/aus, Mikrofon stumm
- Bildschirm teilen – wahlweise „Im Podcast“ (wird aufgenommen) oder „Nur live“
- Soundboard mit eingebauten und eigenen Sounds
- Pro Aufnahme: Video-Mix (MP4), Audio-Mix (WAV) und eine verlustfreie Studio-Spur (WAV) pro Person
- Einladen per Link, QR-Code oder Raum-Code

## Hinweise

- Die Seite braucht HTTPS (GitHub Pages hat das automatisch).
- Bildschirm teilen geht nur am Computer, nicht auf iPhone/Android.
- Aufnahmen werden nur im Browser des Geräts gespeichert – herunterladen nicht vergessen.
- Für die Verbindung zwischen den Teilnehmern wird der kostenlose PeerJS-Server genutzt. Eigene Server lassen sich oben in `index.html` unter `CONFIG` eintragen.
