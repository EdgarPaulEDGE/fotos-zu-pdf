# Fotos zu PDF

Ein kinderleichtes Werkzeug: mehrere Bilder (JPG, PNG …) auswählen und in **eine PDF-Datei** verwandeln. Läuft direkt im Browser, auf Windows und am Handy (Samsung, iPhone).

## So geht's

1. Seite öffnen: **https://edgarpauledge.github.io/fotos-zu-pdf/**
2. Bilder antippen (mehrere auf einmal möglich)
3. Reihenfolge mit ▲ ▼ ändern, Namen eingeben
4. Auf **PDF erstellen** tippen. Fertig.

## Warum es sicher ist

Alles passiert lokal im Browser. Die Bilder werden **nicht** ins Internet hochgeladen. Es gibt keinen Server, keine Anmeldung, keine Kosten.

## Technik (kurz)

- Eine einzige `index.html`, ohne externe Bibliotheken (funktioniert auch offline).
- Jedes Bild wird EXIF-korrekt gedreht, auf ein Canvas gezeichnet, als JPEG kodiert und direkt in ein selbst gebautes PDF eingebettet (`DCTDecode`).
- Gehostet über GitHub Pages.
