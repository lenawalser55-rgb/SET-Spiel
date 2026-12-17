# Drei im Blick

Ein digitales Kombinationsspiel nach dem Grundprinzip von SET mit eigenem Kartendesign. Die Spielenden suchen drei Karten, deren Merkmale zusammenpassen. Das Spiel trainiert die visuelle Wahrnehmung, das schnelle Erfassen und Kombinieren, die Aufmerksamkeit sowie exekutive Funktionen wie Arbeitsgedächtnis und Impulskontrolle.

## Zielgruppe

Für alle Schulstufen geeignet, vom Kindergarten bis zur Sekundarstufe. Jüngere Kinder können die Spielregeln gemeinsam mit einer Lehrperson entdecken und die Tipp-Funktion nutzen. Das Spiel eignet sich für Einzelarbeit, Partnerarbeit, Kleingruppen und offene Lernangebote.

## Spielanleitung

1. Die HTML-Datei im Browser öffnen (Laptop oder Tablet).
2. Die Anzahl der Spielenden wählen (1–4). Beim Einzelspiel zusätzlich die Spielzeit einstellen.
3. Drei Karten suchen und antippen. Ein Set besteht aus drei Karten, bei denen **jedes Merkmal** (Form, Farbe, Füllung und Anzahl) entweder auf allen Karten gleich oder auf allen Karten verschieden ist.
4. Auf das eigene Punktekonto tippen. Ein richtiges Set wird grün markiert und ergibt einen Punkt. Ein falsches Set wird rot markiert und bleibt ohne Punktabzug liegen.
5. Bei Bedarf auf **Tipp** tippen: Zwei passende Karten werden grün umrandet und ausgewählt. Nur die dritte Karte muss noch gefunden werden.

Die App stellt sicher, dass mindestens ein Set sichtbar ist, solange unter den verbleibenden Karten noch ein Set gebildet werden kann. Beim Einzelspiel endet die Runde spätestens mit Ablauf des Timers. Bei mehreren Spielenden gewinnt, wer am Ende am meisten Sets gefunden hat.

## Inhalte anpassen

Die gesamte App steckt in der Datei `index.html`. Sie kann mit einem Text- oder Code-Editor bearbeitet werden.

- **Farben:** Im JavaScript-Abschnitt `colors` (Farbwerte) und `colorNames` (Bezeichnungen) ändern.
- **Formen und Füllungen:** `shapeNames` bzw. `fillNames` und die Zeichenfunktion `draw()` anpassen.
- **Spielzeit:** Beim Eingabefeld mit der ID `minutes` können Standardwert und Zeitgrenzen angepasst werden; die Prüfung in `start()` muss zu den Zeitgrenzen passen.
- **Texte und Gestaltung:** Beschriftungen im HTML und die Gestaltung im CSS-Abschnitt `<style>` bearbeiten.

Die Set-Prüfung basiert auf vier Merkmalen mit je drei Ausprägungen. Änderungen an der Anzahl der Merkmale oder Ausprägungen erfordern auch Anpassungen an `makeDeck()` und `isSet()`.

## Technische Hinweise

Keine Installation, keine externen Bibliotheken und kein Login. Die Spielstände bestehen nur während der aktuellen Runde im Browser; die App speichert keine personenbezogenen Daten. Lokal funktioniert die HTML-Datei ohne Internet.

Für die Veröffentlichung auf GitHub Pages beide Dateien ins Hauptverzeichnis eines Repositorys hochladen. Unter **Settings → Pages** die Veröffentlichung über **Deploy from a branch** auswählen, zum Beispiel `main` und `/ (root)`. Die veröffentlichte URL kann anschliessend geteilt oder als QR-Code verwendet werden.

## Erstellung

- Pädagogisches Konzept und Anforderungen: [Name ergänzen]
- Technische Umsetzung und Weiterentwicklung: mit KI-Unterstützung durch ChatGPT (OpenAI).

Das Tool ist eine eigenständige, mit KI-Unterstützung entwickelte Unterrichtsanwendung.
