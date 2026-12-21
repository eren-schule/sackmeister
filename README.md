# Sackmeister

Top-down Horde-Survival im Pixel-Stil: Trolle kloppen, Goldsäcke sammeln, gemeinsam überleben.
Solo oder im Coop mit 2–10 Spielern über Raum-Code (PeerJS, kein eigener Server).

**Spielen:** https://eren-schule.github.io/sackmeister/

## Ablauf

- Alle 2 Minuten ein Miniboss: Trollhäuptling, Sumpfhexe, Steinriese, Blutjäger.
- Minute 10: der Endboss **Sackmeister** mit vier Phasen (Ansturm-Serien, Spiral-Salven, Bodenrisse, Sog, Schatten-Klone, Wut-Modus).
- Seltene Einmal-Karten: Bombenhagel, Trollmagnet, Zeitstopp, Blutrausch, Goldregen, Blitzsturm, Himmelsfeuer, Schutzschild, Erdbeben.

## Steuerung

| Taste | Aktion |
|---|---|
| WASD / Pfeiltasten | bewegen |
| Leertaste | Klassen-Fähigkeit |
| 1 / 2 / 3 oder Klick | Level-up-Karte wählen |
| R | Karten neu würfeln |
| Esc / P oder ⏸-Knopf | Pause (im Multiplayer für das ganze Team) |
| M | Ton an/aus |

## Multiplayer

1. Einer klickt **Raum erstellen** und teilt den 5-Buchstaben-Code.
2. Die anderen geben den Code ein und klicken **Beitreten**.
3. Nur der Host kann starten.

## Speichern

- Im Pausemenü: **💾 Speichern** oder **Speichern & Menü** (Solo und Host). Zusätzlich Autosave alle 30 s.
- Solo: im Startmenü **▶ Run fortsetzen**.
- Multiplayer: Host erstellt einen Raum und klickt in der Lobby **📂 Gespeicherten Run fortsetzen**. Mitspieler treten mit demselben Namen wieder bei und bekommen ihren alten Charakter.
- Unter **💾 Spielstand** lässt sich alles als `.json`-Datei sichern und wieder laden.

## Technik

Eine einzige Datei: `sackmeister.html` (HTML + CSS + JavaScript, Canvas 2D, WebAudio).
Spielstand liegt im `localStorage` des Browsers und lässt sich im Menü unter **Spielstand** exportieren/importieren.
