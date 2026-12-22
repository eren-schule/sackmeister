# Sackmeister

Top-down Horde-Survival im Pixel-Stil: Trolle kloppen, Goldsäcke sammeln, gemeinsam überleben.
Solo oder im Coop mit 2–10 Spielern über Raum-Code (PeerJS, kein eigener Server).

**Spielen:** https://eren-schule.github.io/sackmeister/

## Ablauf

- Alle 2 Minuten ein Miniboss: Trollhäuptling, Sumpfhexe, Steinriese, Blutjäger.
- Ab Minute 3 Elite-Trolle mit Eigenschaften (schnell, explosiv, Schild, Regeneration, Vampir), ab Minute 6 deutlich stärkere Trolle.
- Minute 10: der Endboss **Sackmeister** mit vier Phasen (Ansturm-Serien, Spiral-Salven, Bodenrisse, Sog, Schatten-Klone, Wut-Modus).
- **Regeneration:** Wer 2,5 Sekunden nicht getroffen wird, heilt von selbst, unter 50 % HP deutlich schneller. Unter 50 % HP heilt man auch im Kampf ein wenig.
- **Evolutionen:** Waffe auf Stufe 5 + passende Passive = Superwaffe (steht auf der Karte).
- **Karten:** Einmal-Perks, verfluchte Karten (starker Bonus, harter Nachteil), Karten bannen oder aufheben.
- **Bewegungs-Karten** (selten, je einmal pro Run): Dash, Blinzelsprung (Teleport mit Explosion), Himmelssprung (über die Horde, Schockwelle bei der Landung), Rückenwind (schneller, solange man nicht stehen bleibt).
- **Synergien:** Eis + Blitz zersplittert, Feuer + Dornen explodiert.
- **Karte:** Wald, Sumpf, Schneeberg und Trollhöhle mit Truhen, Altären, Fässern, Fallen und einem Händler.
- **Ereignisse:** Blutmond, Nebel, fliehender Goldtroll.
- **Modi:** vier Schwierigkeitsgrade, Endlos und tägliche Challenge (für alle derselbe Seed).
- **Langzeit:** 6 Klassen (2 zum Freischalten), Skins, Erfolge, Troll-Lexikon, Werkstatt.

## Steuerung

| Taste | Aktion |
|---|---|
| WASD / Pfeiltasten | bewegen |
| Leertaste | Klassen-Fähigkeit (als Geist: Spuk) |
| Q | Ultimate (lädt durch Kills) |
| 1 / 2 / 3 / 4 oder Klick | Level-up-Karte wählen (4 = gehaltene Karte), beim Händler kaufen |
| R / X / H | Karten neu würfeln / Karte bannen / Karte halten |
| F oder Umschalt / C / V | Dash / Blinzelsprung / Himmelssprung (nur mit der passenden Karte) |
| E | Altar benutzen |
| 5–8 / G | Emotes / Marker setzen |
| Esc / P oder Pause-Knopf | Pause (im Multiplayer für das ganze Team) |
| M | Ton an/aus |

Gamepad: linker Stick, A Fähigkeit, X/RT Ultimate, LB benutzen, RB Dash, LT Blinzelsprung, rechter Stick gedrückt Himmelssprung, Y neu würfeln, B/Start Pause.

## Multiplayer

1. Einer klickt **Raum erstellen** und teilt den 5-Buchstaben-Code.
2. Die anderen geben den Code ein und klicken **Beitreten**.
3. Nur der Host kann starten.

- **Verbindung weg?** Das Spiel verbindet automatisch neu. Der Host hebt den Charakter 3 Minuten auf (auch bei neuem Beitritt mit demselben Namen).
- **Fesselstrahl:** Zwei Spieler nah beieinander verbindet ein Strahl, dessen Wirkung von den Waffen abhängt. Drei Spieler bilden ein Bannfeld. Zwei Ultimates kurz nacheinander am Strahl ergeben eine Fusion.
- **Geister:** Gefallene Spieler spuken weiter, bremsen Trolle und schicken Kristalle ans Team.
- Unter **Optionen** lässt sich eine FPS- und Ping-Anzeige einschalten.

## Speichern

- Im Pausemenü: **💾 Speichern** oder **Speichern & Menü** (Solo und Host). Zusätzlich Autosave alle 30 s.
- Solo: im Startmenü **▶ Run fortsetzen**.
- Multiplayer: Host erstellt einen Raum und klickt in der Lobby **📂 Gespeicherten Run fortsetzen**. Mitspieler treten mit demselben Namen wieder bei und bekommen ihren alten Charakter.
- Unter **💾 Spielstand** lässt sich alles als `.json`-Datei sichern und wieder laden.

## Technik

Eine einzige Datei: `sackmeister.html` (HTML + CSS + JavaScript, Canvas 2D, WebAudio).
Spielstand liegt im `localStorage` des Browsers und lässt sich im Menü unter **Spielstand** exportieren/importieren.
