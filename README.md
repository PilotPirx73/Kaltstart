# Kaltstart

Ein Panzerduell im Eis für zwei Personen, an einem Bildschirm oder online. Läuft direkt im Browser, ohne Installation.

## Starten

`index.html` im Browser öffnen und „Zu zweit spielen“, „Gegen den Computer“ oder „Online spielen“ wählen.

## Ziel

Wer zuerst den eigenen Reaktor startet, gewinnt. Dafür braucht es drei Reaktorkerne in der eigenen Basis und zwei gerettete Techniker. Fünf Kerne liegen in bewachten Stationen und lassen sich auch aus der gegnerischen Basis stehlen.

- **Techniker:** Sie sitzen im Eis fest und machen mit rosa Rauch auf sich aufmerksam. Langsam heranfahren, bis zu drei passen an Bord, dann in die Basis oder zu einem eigenen Außenposten bringen.
- **Außenposten:** Jede Seite beginnt mit zwei, zwei weitere sind neutral. Vier Sekunden allein im Kreis erobern sie samt Geschütz. Eigene Außenposten wärmen und reparieren.
- **Kälte:** Unterwegs kühlt das Fahrzeug aus. Basis, eigene Außenposten und heiße Quellen wärmen es wieder auf.
- **Sonar:** Eine Welle läuft regelmäßig über die Karte und zeigt kurz, wo der Gegner ist. Im Schneesturm ist es gestört.
- **Munition:** Höchstens 20 Schuss. Nachgeladen wird nur an den Munitionsdepots mit gelbem Kreis.
- **Vorratskisten:** Holzkisten mit grünem Plus lassen sich aufschießen und geben Panzerung, Wärme und Minen frei.
- **Gletscherspalten:** Wer hineinfährt, stürzt ab und startet in der Basis neu. Ein Warndreieck blinkt, wenn du auf eine Spalte zufährst.
- **Yeti:** Er ist harmlos und scheu. Wer ihn überfährt oder erschießt, verliert sofort.
- **Eispatrouillen:** Rote Kufenfahrzeuge greifen beide Seiten an.
- **Schneestürme:** Weniger Sicht und mehr Kälte, dafür verrät kein Pfeil den Kernträger.

Landschaft, Stationen, Geschütze, Depots und Patrouillen werden für jede Partie neu und zufällig verteilt. Die Karte ist für beide Seiten gleich aufgebaut.

## Schwierigkeit

Leicht, Mittel oder Schwer, wählbar im Menü für alle Spielarten. Die Stufe bestimmt, wie stark, schnell und weit Geschütze und Patrouillen schießen, wie viele Patrouillen unterwegs sind, wie schnell man auskühlt und wie gut der Computergegner ist. Online gilt die Stufe der Person, die das Spiel eröffnet.

## Steuerung

| | Orange (links) | Violett (rechts) | Gamepad |
|---|---|---|---|
| Fahren | W A S D | Pfeiltasten | Linker Stick |
| Turm drehen | F / G | Komma / Punkt | Rechter Stick |
| Schießen | Leertaste | Enter | A oder rechter Trigger |
| Mine legen | Q | Rechte Umschalttaste | B |

H: Hilfe, P: Pause, M: Ton aus. Im Pausenmenü führt „Spiel beenden“ zurück zum Startmenü. Die Hilfe erklärt mit Bildern alles, was in der Landschaft vorkommt, und hält das Spiel solange an. Sie öffnet sich auch über das Fragezeichen im Spiel.

Online und gegen den Computer gelten Pfeiltasten und W A S D gleichermaßen, geschossen wird mit Leertaste oder Enter.

### Handy und Tablet

Gegen den Computer und online lässt sich das Spiel mit den Fingern steuern, am besten im Querformat:

- **Links ziehen:** fahren
- **Rechts ziehen:** Turm drehen, bis zum äußeren Ring ziehen: schießen
- **Rechts kurz tippen:** ein Schuss
- **Knöpfe:** Mine legen und Pause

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
