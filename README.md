# Sackmeister

Top-down Horde-Survival im Pixel-Stil: Trolle kloppen, Goldsäcke sammeln, gemeinsam überleben.
Solo oder im Coop mit 2–10 Spielern über Raum-Code (PeerJS, kein eigener Server).

**Spielen:** https://eren-schule.github.io/sackmeister/

## Steuerung

| Taste | Aktion |
|---|---|
| WASD / Pfeiltasten | bewegen |
| Leertaste | Klassen-Fähigkeit |
| 1 / 2 / 3 oder Klick | Level-up-Karte wählen |
| R | Karten neu würfeln |
| Esc | Pause |
| M | Ton an/aus |

## Multiplayer

1. Einer klickt **Raum erstellen** und teilt den 5-Buchstaben-Code.
2. Die anderen geben den Code ein und klicken **Beitreten**.
3. Nur der Host kann starten.

## Technik

Eine einzige Datei: `sackmeister.html` (HTML + CSS + JavaScript, Canvas 2D, WebAudio).
Spielstand liegt im `localStorage` des Browsers und lässt sich im Menü unter **Spielstand** exportieren/importieren.
