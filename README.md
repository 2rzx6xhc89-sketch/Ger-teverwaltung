# Geräteverwaltung für den Garten- und Landschaftsbau

Web-App für Geräte, Maschinen und Fahrzeuge: Wartungs- und Prüffristen, Lagerplätze, Kalender, Schadensmeldungen und QR-Etiketten als PDF. Läuft am Handy und am Rechner, lässt sich auf dem Handy als App installieren und funktioniert nach dem ersten Laden auch offline. Gestaltung und Logo angelehnt an boeger-galabau.de.

Reine statische Seite ohne Server und ohne Build-Schritt.

## Veröffentlichen mit GitHub Pages

1. Dieses Repository auf GitHub anlegen (Branch `main`).
2. **Settings → Pages → Build and deployment → Source: „GitHub Actions“** wählen.
3. Beim nächsten Push (oder unter **Actions → GitHub Pages → Run workflow**) wird die App veröffentlicht, Adresse: `https://<benutzer>.github.io/<repository>/`.
4. Adresse auf dem Handy öffnen und „Zum Startbildschirm hinzufügen“ bzw. „App installieren“ wählen.

Hinweis: Bei privaten Repositories ist GitHub Pages nur mit bezahlten GitHub-Plänen verfügbar, und die Seite ist dann je nach Einstellung trotzdem für alle mit Link erreichbar. Die App enthält keine Zugangssperre. Wer die Adresse kennt, kann die App öffnen, sieht aber nur die Daten, die in seinem eigenen Browser liegen.

## Wie die Daten gespeichert werden

Alle Daten liegen **im Browser des jeweiligen Geräts** (IndexedDB). Es gibt keinen gemeinsamen Server.

- Zwischen Geräten gleichen Sie mit **Einstellungen → Sicherung und Abgleich** ab: Sicherung speichern (JSON), auf dem anderen Gerät „Sicherung einlesen“ (zusammenführen oder ersetzen).
- Browserdaten können verloren gehen (Website-Daten löschen, privater Modus, wenig Speicher). **Regelmäßig Sicherung speichern.**
- Soll später eine gemeinsame Datenbank dahinter, ist nur `local-db.js` zu ersetzen. `app.js` nutzt ausschließlich `collection().doc()`, `doc()`, `get`, `set`, `update`, `delete` und `onSnapshot`.

## QR-Etiketten

- Der QR-Code enthält `<Adresse der App>#<Inventarnummer>`, z. B. `https://…/#M-0001`. Die Handy-Kamera öffnet damit direkt das Gerät, **sofern dieses Handy die Daten hat** (siehe Abgleich oben).
- Die Adresse wird automatisch aus der aktuellen Seite genommen. Wer die App unter einer anderen Adresse betreibt, trägt sie unter Einstellungen ein. **Ändert sich die Adresse, müssen Etiketten neu gedruckt werden.**
- PDF-Formate: A4-Bögen 3×8 (70×37 mm) und 2×5 (105×57 mm), Rollenetiketten 62×29 mm (ein Etikett pro Seite).
- Scannen in der App: Foto eines QR-Codes aufnehmen/auswählen oder Inventarnummer eingeben.
- Erst eine Testseite drucken und mit dem Handy scannen, bevor ein ganzer Satz Etiketten gedruckt wird.

## Lager und Anforderungen (Prototyp)

**Lager** (Ersatzteile, Verbrauchsmaterial, Kleinwerkzeug) mit Artikelnummer, Lieferant, Lagerplatz plus Regal, Bestand, Mindestbestand, Einheit und Bestellmenge.

- **Entnahme per Lagerplatz-QR:** Jeder Lagerplatz hat einen QR-Code (QR-Etiketten → „Lagerplätze“). Scan öffnet die Artikelliste dieses Platzes, Artikel antippen, Menge eintragen. Artikel-Etiketten (z. B. Ersatzteile) gibt es zusätzlich. Mengen dürfen Dezimalstellen haben (z. B. 2,5 Sack).
- **Buchungen** speichern Datum, Menge, Gerät oder Baustelle und Namen. Zugang und Inventur sind ebenfalls möglich.
- **Unter Mindestbestand:** rote Markierung, Zähler im Menü, Hinweis auf der Startseite. Die **Bestell-Liste** gruppiert nach Lieferant und bietet Kopieren, einen fertigen Mail-Entwurf an den Lieferanten (E-Mail-Adressen unter Einstellungen) und „Als bestellt markieren“. Bestellte Artikel melden sich nicht erneut, bis „Zugang buchen“ den Bestand wieder über das Minimum bringt.
- **Anforderungen von der Baustelle:** Baustelle, Tag und Material mit Mengen (oder Freitext für Sonderwünsche) anfordern.
- **Packliste:** pro Tag eine Sammelliste nach Lagerplatz sortiert plus eine Karte je Baustelle zum Abhaken. „Gepackt, Bestand abbuchen“ bucht ab (reicht der Bestand nicht, wird die Fehlmenge markiert), danach „Ausgeliefert“. Kopieren und Drucken sind möglich.
- **Annahmen:** Kleinwerkzeug wird verbraucht (keine Rückgabe-Buchung), Anforderungen gehen ohne Freigabe direkt an den Packer, Baustellen stehen als Liste in den Einstellungen und sind frei ergänzbar.
- **Namen:** Ohne Server gibt es keine Benutzerkonten. Der Name wird einmal pro Gerät abgefragt (Einstellungen) und steht bei jeder Buchung und Anforderung. Das ist keine Absicherung. Mit dem späteren Server ersetzen ihn die Logins.
- **Mail und Push sind noch nicht aktiv.** Beim Unterschreiten legt die App einen Eintrag in `benachrichtigungen` an (`typ: "mindestbestand"`, `gesendet: false`). Der spätere Server verschickt daraus E-Mail und Push und setzt `gesendet` auf `true`.
- **Gemeinsame Daten:** Jedes Gerät hat sein eigenes Lager. Dass die Packliste auf dem Handy des Packers ankommt, geht erst mit dem Server.

Datensammlungen: `geraete`, `lager`, `meldungen`, `fotos`, `einstellungen`, `teile`, `buchungen`, `benachrichtigungen`, `anforderungen`.

## Fristen und E-Mail

Die App verschickt **keine E-Mails**. Überfällige und bald fällige Fristen erscheinen als rote bzw. gelbe Hinweise. Unter Einstellungen steht ein fertiger Fristenbericht zum Kopieren oder zum Öffnen im Mail-Programm. Die Prüfintervalle in den Vorlagen sind Vorschläge; maßgeblich sind Herstellerangaben, UVV und DGUV.

## Dateien

| Datei | Zweck |
| --- | --- |
| `index.html` | Seite und Gestaltung |
| `logo.png` | Logo in der Kopfzeile (durch eine größere Datei mit transparentem Hintergrund ersetzbar, Höhe ab 150 px für scharfe Darstellung) |
| `app.js` | Anwendung |
| `local-db.js` | lokale Datenhaltung, Export/Import |
| `seed.js` | Beispieldaten (Button „Beispieldaten laden“) |
| `sw.js`, `manifest.webmanifest`, `icons/` | Offline-Modus und Installierbarkeit |
| `.github/workflows/pages.yml` | automatische Veröffentlichung |

Nach Änderungen an App-Dateien in `sw.js` die Zeile `VERSION` erhöhen, damit installierte Apps neu laden.

## Externe Bibliotheken

Per CDN geladen und nach dem ersten Besuch zwischengespeichert: `qrcode-generator` 1.4.4, `jsQR` 1.4.0, `jsPDF` 2.5.1 sowie die Schriften Ubuntu und Open Sans (Google Fonts). Ohne Internet beim allerersten Start fehlen QR-Anzeige, Foto-Scan und PDF-Erstellung. Wer die Dateien selbst ausliefern will, legt sie in das Repository und passt die `<script>`-Zeilen in `index.html` an.

## Betriebsstunden und Dashboard

**Betriebsstunden.** Bei Maschinen (und jedem Gerät mit Zählerstand) gibt es auf der Geräteseite die Karte „Betriebsstunden“ mit „Stand erfassen“. Erfasste Stände werden mit Datum und Name protokolliert, ein niedrigerer Stand wird nur als „Korrektur“ akzeptiert. Fristen können nach Datum, nach Betriebsstunden oder nach beidem gelten (es gilt, was zuerst erreicht wird). Beim Abhaken wird der Zählerstand eingetragen und die nächste Wartung berechnet. Die Vorwarnung in Stunden stellt man unter Einstellungen ein. Fristenarten lassen sich dort als „Name | Monate | Stunden“ pflegen.

**Dashboard.** Auf der Startseite oben zwischen „Übersicht“ und „Dashboard“ umschalten (oder `#dashboard`). Es zeigt Kennzahlen, Fristen der nächsten 6 Monate, Geräte nach Status, Betriebsstunden-Verlauf, Wartungen nach Stunden, niedrigsten Lagerbestand, Entnahmen, Schäden und Anforderungen. Jedes Diagramm hat eine Tabellenansicht.

Hinweis: Beispieldaten ergänzen („Beispieldaten laden“) bringt Zählerstände zu den Beispielmaschinen nach.

## Kalender in Google oder Apple übernehmen

Im Fristenkalender oben „Exportieren“: alle Fristen mit Datum als `.ics`-Datei (Google Kalender: Einstellungen › Importieren, Apple Kalender und Outlook: Datei öffnen). Bei einzelnen Fristen gibt es „In Kalender“ mit direktem Google-Link oder `.ics`. Jeder Termin ist ganztägig und erinnert vorab (Vorwarnzeit aus den Einstellungen) und am Tag selbst. Die Datei ist eine Momentaufnahme; ein automatisch aktualisierter Abo-Link braucht den späteren Server.

## Zwei Bereiche

Oben auf jeder Seite wechselt der Umschalter zwischen **Geräte und Fahrzeuge** (Inventar, Fristen, Kalender, Schäden, Dashboard) und **Material und Lager** (Artikel, Mindestbestand, Bestell-Liste, Anforderungen, Packliste, Lager-Auswertungen). Menü, Tabs und Schnellbutton oben rechts passen sich dem Bereich an. Scannen, Etiketten, Lagerplätze und Einstellungen sind in beiden erreichbar. Wer einen QR-Code scannt, landet automatisch im passenden Bereich. Der zuletzt gewählte Bereich wird auf dem Gerät gemerkt.

## Inventar erweitert: Anlagevermögen, Bilder, Reparaturen

- **Anlagevermögen:** Am Gerät (Bearbeiten oder Karte „Anlagevermögen“) lässt sich das Gerät mit Anlagen-Nr., Anschaffungsdatum, Kosten und Nutzungsdauer aufnehmen. Die App rechnet den Restbuchwert linear aus (zur Orientierung, kein Ersatz für die Buchhaltung). Im Inventar gibt es einen Filter und eine Summenzeile, der CSV-Export enthält die Spalten.
- **Bilder:** Zu Geräten und zu Material beliebig viele Fotos (Kamera oder Galerie). Das erste ist das Titelbild und erscheint in den Listen. Die Bilder werden verkleinert im Browser gespeichert und sind in der Sicherung enthalten.
- **Reparaturen und Arbeiten:** Einträge mit Datum und Uhrzeit, Art, Beschreibung, Werkstatt, Kosten und **Ersatzteilen**. Teile aus dem Lager werden beim Speichern automatisch abgebucht (Buchung mit Gerätebezug), andere Teile werden als Text vermerkt. Optional wird eine offene Schadensmeldung miterledigt.
- **QR-Codes sind nicht mehr vorgegeben:** Ein Gerät, Artikel oder Lagerplatz hat erst einen Code, wenn ihm einer zugewiesen wird: neuen Code erzeugen (beim Drucken automatisch), vorgedrucktes Etikett zuordnen oder einen eigenen Code eintragen oder fotografieren. Ältere, schon gedruckte Etiketten mit der Inventarnummer öffnen weiterhin das Gerät.

## Benutzer, Rollen und Ansichten

Unter **Mehr → Benutzer und Rollen** richtet der Administrator die Anmeldung ein (erster Administrator mit PIN). Danach gilt:

- **Rollen** sind frei einstellbar: Rechte (Schäden melden, Geräte pflegen, Reparaturen, Lager, Anfordern, Anlagevermögen und Kosten, QR-Codes, Löschen, Einstellungen, Benutzer) und **Ansichten** (welche Menüpunkte die Rolle sieht). Vorgabe-Rollen: Administrator, Büro, Lager und Material, Mitarbeiter Baustelle, Nur lesen.
- Der Name aus der Anmeldung steht in Verlauf, Buchungen und Reparaturen.
- Es muss immer mindestens ein aktiver Administrator bleiben. Auf dem Anmeldebildschirm lässt sich die Benutzerverwaltung notfalls zurücksetzen (Daten bleiben).

**Wichtig:** Im Prototyp liegen alle Daten im Browser des jeweiligen Geräts. Anmeldung und Rechte steuern deshalb nur, was die App anzeigt und erlaubt, sie sind **kein echter Zugriffsschutz**, und jedes Gerät hat eine eigene Benutzerliste. Gemeinsame Konten, geschützte Daten und der Abgleich zwischen Geräten kommen mit dem Server.

## Fahrzeuge, Zuweisung und Beladung

- Am Gerät gibt es jetzt Anschaffungsdatum, Kaufpreis (nur mit Recht „Anlagevermögen und Kosten“), Außerbetriebnahme (setzt den Status auf „Ausgemustert“) und die Auswahl **„Ist ein Fahrzeug“**.
- Ein Fahrzeug wird einem **Benutzer zugewiesen** (am Fahrzeug oder im Bearbeiten-Dialog). Dafür muss die Benutzerverwaltung eingerichtet sein.
- Auf ein Fahrzeug lassen sich **Inventar** (jedes Stück liegt auf höchstens einem Fahrzeug) und **Material** laden. Material kann dabei aus dem Lager abgebucht werden und beim Entfernen zurückgebucht werden.
- **Mehr → Fahrzeuge und Beladung:** Wer das Recht „Fahrzeuge zuweisen und beladen“ hat (Administrator, Büro), sieht alle Fahrzeuge, kann nach „Wo liegt …?“ suchen und Beladungslisten kopieren. Andere Benutzer sehen unter „Meine Beladung“ nur ihr eigenes Fahrzeug und dürfen es mit dem Recht „Lager bedienen“ selbst be- und entladen. In bereits gespeicherten Rollen müssen die neue Ansicht und das neue Recht einmal angehakt werden.

### Änderungen (Anlagevermögen, Zuweisung)
- Anlagevermögen erscheint nicht mehr in der Inventarliste oder Geräteseite. Es wird nur beim Anlegen/Bearbeiten eines Geräts ausgefüllt (Häkchen „In das Anlagevermögen aufnehmen“).
- Einstellungen → Daten → „Anlagevermögen als Excel“ exportiert alle Anlagegüter mit allen Daten als .xlsx (inkl. Restbuchwert, Reparaturkosten, Summenzeile).
- Jedes Inventar kann einem anderen Inventar zugewiesen werden (nicht nur Fahrzeugen): auf der Geräteseite „Laden“.
