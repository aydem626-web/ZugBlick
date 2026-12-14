# Zugblick

Private Partieanalyse mit Stockfish 19, passwortgeschützt.

Die Seite `index.html` ist mit AES-GCM verschlüsselt (Schlüssel aus dem Passwort per PBKDF2, 600 000 Runden) und wird erst im Browser nach Eingabe des Passworts entschlüsselt.

Enthält Stockfish (GPLv3, https://github.com/official-stockfish/Stockfish, Browser-Build: https://github.com/nmrugg/stockfish.js), chess.js (BSD-2), cburnett-Figuren (CC BY-SA 3.0) und Eröffnungsnamen aus lichess chess-openings (CC0).
