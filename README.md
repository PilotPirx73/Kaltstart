# Kaltstart

Ein Panzerduell im Eis für zwei Personen, an einem Bildschirm oder online. Läuft direkt im Browser, ohne Installation.

## Starten

`index.html` im Browser öffnen und „Zu zweit spielen“, „Gegen den Computer“ oder „Online spielen“ wählen.

## Ziel

Fünf Reaktorkerne liegen in bewachten Stationen. Wer zuerst drei davon in der eigenen Basis hat, gewinnt. Kerne lassen sich auch aus der gegnerischen Basis stehlen.

- **Kälte:** Unterwegs kühlt das Fahrzeug aus. Die Basis und heiße Quellen wärmen es wieder auf.
- **Sonar:** Eine Welle läuft regelmäßig über die Karte und zeigt kurz, wo der Gegner ist. Im Schneesturm ist es gestört.
- **Depots:** Zerschossene gelbe Lager geben Vorräte frei.
- **Eispatrouillen:** Rote Kufenfahrzeuge greifen beide Seiten an.
- **Schneestürme:** Weniger Sicht und mehr Kälte, dafür verrät kein Pfeil den Kernträger.

Die Landschaft wird für jede Partie neu erzeugt und ist für beide Seiten gleich aufgebaut.

## Steuerung

| | Orange (links) | Violett (rechts) | Gamepad |
|---|---|---|---|
| Fahren | W A S D | Pfeiltasten | Linker Stick |
| Turm drehen | F / G | Komma / Punkt | Rechter Stick |
| Schießen | Leertaste | Enter | A oder rechter Trigger |
| Mine legen | Q | Rechte Umschalttaste | B |

P: Pause, M: Ton aus.

Online und gegen den Computer gelten Pfeiltasten und W A S D gleichermaßen, geschossen wird mit Leertaste oder Enter.

## Online spielen

Beide brauchen dieselbe Fassung von `index.html`.

1. Person A wählt „Online spielen“ → „Spiel eröffnen“ und schickt den Einladungscode an Person B.
2. Person B wählt „Online spielen“ → „Beitreten“, fügt den Code ein und schickt den Antwortcode zurück.
3. Person A fügt den Antwortcode ein und klickt auf „Verbinden“. Das Spiel startet von selbst.

Die Codes gelten für eine Sitzung und enthalten die Internetadressen beider Seiten, deshalb nur privat verschicken. Die Spieldaten laufen direkt zwischen den Browsern (WebRTC). Beim Aufbau fragt der Browser öffentliche STUN-Server von Google und Cloudflare nach der eigenen Adresse. In manchen Netzen klappt die direkte Verbindung nicht, dann hilft oft ein anderes Netz.

## Technik

Eine einzige HTML-Datei mit Canvas und Web Audio, ohne Abhängigkeiten. Grafik, Karten und Klänge entstehen im Code.

## Inspiration

Kaltstart ist vom Amiga-Klassiker *Firepower* (1987) inspiriert. Es ist ein eigenständiges Spiel mit eigenem Code, eigener Grafik, eigenen Karten und Klängen, enthält kein Material aus dem Original und steht in keiner Verbindung zu dessen Rechteinhabern.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
