# Klassenheft, Version 17.9.3

Kurzanleitung zum Installieren, Übertragen und Verteilen. Stand 28.08.2026.

Wie du selbst etwas änderst, ohne Daten zu verlieren, steht in `Bastelanleitung.md` daneben.

## Was in diesem Ordner liegt

| Datei | Wofür |
|---|---|
| `index.html` | die App selbst, der gesamte Programmcode steckt in dieser einen Datei |
| `manifest.webmanifest` | sagt dem Gerät, wie die App am Homescreen heißen und aussehen soll |
| `sw.js` | sorgt dafür, dass die App auch ohne Internet startet |
| `icon-192.png`, `icon-512.png`, `icon-180.png` | das Symbol am Homescreen |
| `Klassenheft_Uebertragung.command` | Doppelklick am Mac, startet die Übertragung im WLAN |
| `Klassenheft_Uebertragung.bat` | dasselbe unter Windows |
| `uebertragung.py`, `uebertragung.js` | das eigentliche Übertragungsprogramm, einmal für Python, einmal für Node |
| `Bastelanleitung.md` | wie du Gewichtung, Beurteilungen, Farben und Notenschlüssel selbst änderst |

Die Dateien gehören zusammen und müssen im selben Ordner bleiben.

## Schnell ausprobieren

`index.html` doppelklicken. Die App läuft sofort im Browser, alle Daten bleiben lokal. Für einen ersten Test reicht das.

## Als richtige App mit Symbol am Homescreen

Damit ein Gerät die App wie eine installierte App behandelt, muss sie über eine Web-Adresse erreichbar sein. Das ist der einzige Weg, den iPhone, iPad und Android dafür anbieten. Die Daten bleiben trotzdem ausschließlich auf dem Gerät.

1. Den ganzen Ordner auf eine Webadresse legen, zum Beispiel GitHub Pages.
2. Die Adresse am Gerät im Browser öffnen.
3. **iPhone und iPad:** Teilen-Symbol, dann *Zum Home-Bildschirm*.
   **Android:** Menü, dann *App installieren*.
   **Mac, Windows:** in Chrome oder Edge das Installationssymbol rechts in der Adresszeile.
4. Ab jetzt startet die App mit einem Klick, ohne Adresszeile und ohne Browserrahmen.

## Schnell benoten: die ganze Klasse in einem Durchgang

Der kürzeste Weg im Alltag führt über die Klassenliste, nicht über die einzelne Schüler:in.

1. Klasse und Fach öffnen.
2. Unten auf **Ganze Klasse bewerten**.
3. Oben einmal die Beurteilungsart wählen, zum Beispiel Schularbeit.
4. Dann je Zeile **ein einziger Tipp** auf die Note. Sie wird sofort gespeichert.

Ein zweiter Tipp in derselben Zeile bessert aus, es entsteht kein doppelter Eintrag. Das Kreuz rechts entfernt den gerade gemachten Eintrag wieder. Unten steht mit, wie viele Einträge du in diesem Durchgang gesetzt hast.

**Alle auf einmal.** War die Stunde gut oder die Schularbeit schlecht, tippst du oben bei *Alle auf einmal* eine Note oder Stufe an. Sie wird auf **alle Zeilen gesetzt, die noch leer sind**; was du schon eingetragen hast, bleibt. Danach tippst du nur noch die Ausnahmen einzeln. Ein Tipp daneben kann dabei nie etwas überschreiben.

Die Gewichtung gilt für den ganzen Durchgang und steht oben, änderbar mit einem Tipp auf *ändern*. Die App merkt sich die zuletzt gewählte Beurteilungsart.

**Punkte statt Noten.** Bei Schularbeiten und allen Beurteilungen mit Notenschlüssel gibt es oben das Feld **Punkte gesamt**. Trägst du dort zum Beispiel 40 ein, wechselt jede Zeile auf ein Punktefeld. Du tippst nur noch die erreichten Punkte ein, die App rechnet die Note aus dem Leistungsniveau der jeweiligen Person und merkt sich die Grundlage, also etwa "33 von 40 Punkten, 82,5 %". Lässt du das Feld leer, bleibt es bei den Notenfeldern zum Antippen.

**Wer gefehlt hat** bekommt das graue Feld ganz rechts in seiner Zeile.

Für eine einzelne Note gibt es weiterhin den Weg über die Schüler:in. Diese Maske ist jetzt schlanker: Beurteilungsart, die fünf Notenfelder, Speichern. Der Rechner für Punkte und Prozent sowie die Gewichtung stehen darunter und stören den kurzen Weg nicht mehr.

## Fotos am Handy

**Foto aufnehmen** in der Schüleransicht öffnet am Handy die rückwärtige Kamera, **Foto aufnehmen** beim Porträt die vordere, **aus Mediathek** die Fotoauswahl.

Nach der Aufnahme fragt die App, wozu das Foto gehört. **Der Text ist frei** — schreib hinein, was es wirklich ist: *Schularbeit Bruchrechnung*, *Test vom 14.11.*, *Mitschrift*, *Hausübung Seite 42*. Darunter liegen Vorschläge zum Antippen: die Beurteilungsarten dieses Fachs sowie *Schülerarbeit*, *Mitschrift* und *Tafelbild*. Ein Tipp füllt das Feld, ändern kannst du es danach trotzdem.

Ohne Text speichert die App nicht. Ein Foto, von dem in zwei Monaten niemand mehr weiß, wozu es gehört, ist keine Dokumentation.

Jedes Bild wird **vor dem Speichern verkleinert**, und zwar auf eine Zielgröße statt auf eine feste Qualität: die App probiert so lange, bis die Datei klein genug ist. Unter *Einstellungen*, **Fotos und Speicher**, wählst du die Stufe.

| Stufe | Kantenlänge | ungefähr | Wofür |
|---|---|---|---|
| Klein | 640 | 35 kB | Zeichnungen, Hefteinträge |
| Mittel | 1000 | 75 kB | Vorgabe, passt für das meiste |
| Genau | 1500 | 170 kB | eng beschriebene Schularbeiten |

Ein Porträtfoto wird immer auf 200 mal 200 quadratisch aus der Mitte gebracht. Das Original bleibt in deiner Fotos-App unberührt, die App legt nur die verkleinerte Fassung ab.

### Fotos im Ausdruck

Fotos hängen am Ende des Ausdrucks an, auf einer eigenen Seite, zwei Bilder je Zeile mit Beschriftung und Datum:

| Blatt | Welche Fotos |
|---|---|
| Elternsprechtag-Blatt | alle Fotos dieser Person, über alle Fächer |
| Klassenblatt | alle Fotos der Klasse in diesem Fach |
| Blatt zu einer Schularbeit | die Fotos vom Tag dieser Arbeit |

### Wie viel Platz ist da

Seit Version 17.7 liegen die Bilder **in einem eigenen Speicher**, getrennt von den Noten. Das ist der wichtige Teil: Geht dort der Platz aus, kannst du trotzdem weiter Noten eintragen.

Unter *Einstellungen*, **Fotos und Speicher**, stehen beide Zahlen getrennt. Der Speicher für Noten und Texte fasst etwa **5 MB**; ein ganzes Schuljahr für mehrere Klassen bleibt weit darunter. Der Bilderspeicher ist um ein Vielfaches größer.

Fotos aus früheren Fassungen werden beim ersten Start von selbst umgelagert. Du musst nichts tun. **Die Sicherung enthält die Fotos weiterhin.**

Wird es doch einmal zu eng, sagt die App beim Speichern klar, dass der Eintrag **nicht** übernommen wurde, und stellt den letzten gespeicherten Stand wieder her. Was du auf dem Bildschirm siehst, ist damit immer das, was wirklich gespeichert ist.

## Wer braucht Aufmerksamkeit

In der Klassenliste sind Schüler:innen mit schwacher Mitarbeit oder schlechten Ergebnissen **farblich abgehoben**, mit einem Balken links und dem Grund im Klartext daneben. Ganz oben steht, wie viele es sind und wer.

Es gilt als auffällig, wer eines davon hat:

| Grund | Schwelle |
|---|---|
| Schwacher Notenschnitt | ab 4,0 |
| Nicht genügend | ab zwei; ein einzelnes genügt, wenn der Schnitt schon über 3,0 liegt |
| Schwache Mitarbeit | mindestens 60 % der Einstufungen auf den beiden untersten Stufen, ab vier Einträgen |
| Nicht mitgeschrieben | ab zwei Mal |

Die Schwellen sind bewusst so gesetzt, dass in einer üblichen Klasse eine Handvoll Namen markiert ist und nicht die halbe Liste. Eine Markierung, die fast jeden trifft, sagt nichts mehr.

Warum mehrere Gründe: Ein schwacher Schnitt und fehlende Mitarbeit sind verschiedene Gespräche. Wer nur den Schnitt sieht, übersieht das Kind, das die Schularbeiten schafft, aber im Unterricht nicht mehr mitgeht.

Die Schwellen stehen im Code ganz oben bei `AUFFALL_SCHNITT`, `AUFFALL_MITARBEIT` und `AUFFALL_MIN_STUFEN` und lassen sich ändern, siehe Bastelanleitung.

### Und wer verlässlich mitarbeitet

Seit 17.7 gibt es das Gegenstück. Wer bei mindestens vier Einstufungen zu 70 % in den obersten Stufen liegt, hat eine **leicht grüne** Zeile. Auffällige Zeilen sind **rötlich**. Der Grund steht in beiden Fällen als Text daneben, weil Rot und Grün nicht jeder auseinanderhält.

Rot schlägt Grün: Wer Aufmerksamkeit braucht, wird nicht gleichzeitig gelobt.

### Die Besten je Beurteilungsart

Neben dem Namen steht eine **Krone**, wenn diese Person in einer Beurteilungsart die beste der Klasse ist. Unter der Liste steht, wer das je Art ist, mit dem Schnitt daneben. Die Bestenliste steht auch auf dem Klassenblatt im Ausdruck.

Zwei Regeln halten das ehrlich: Es braucht **mindestens drei Eintragungen** in dieser Art, und sind alle gleich gut, wird niemand ausgezeichnet. Gleichstand an der Spitze ist erlaubt, dann tragen alle die Krone.

## Die Klassenliste ist alphabetisch

Beim Anlegen und bei jedem weiteren Namen wird sofort einsortiert. Unter *Einstellungen*, **Klassenliste**, wählst du zwischen *Alphabetisch* (nach dem Namen, wie er dasteht), *Nach Nachname* (nach dem letzten Wort) und *Wie eingegeben*.

Die Noten hängen an der Person, nicht an der Position in der Liste. Umsortieren kostet also nichts.

## Welche Schularbeit ist das?

**Beim Eintragen wählst du die Nummer:** 1., 2., 3., 4. In Klammern steht, wie viele Einträge es dort schon gibt.

Das ist wichtiger, als es aussieht. Vorher hat die App nach dem **Datum** gruppiert, und das geht in zwei Fällen schief:

- Du trägst die 1. und die 2. Schularbeit am selben Nachmittag nach — dann wären beide **eine einzige** Arbeit gewesen.
- Jemand schreibt eine Woche später nach — dann wäre das eine **eigene** Arbeit gewesen.

Mit der Nummer stimmt beides: gleicher Tag, verschiedene Nummern bleiben getrennt; verschiedene Tage, gleiche Nummer gehören zusammen. Als Termin gilt dann der Tag, an dem die meisten geschrieben haben, der Nachschreibtermin wird trotzdem festgehalten.

Bei Schularbeiten aus früheren Fassungen trägt die App die Nummern **einmalig aus der Reihenfolge der Termine** nach. Danach ändert ein Ausbessern des Datums nichts mehr an der Zuordnung.

## Auswertung einer Schularbeit

Gleich oben in der Fachstatistik steht **jede Arbeit als Kachel**: Nummer, Schnitt, Datum, Thema, wie viele geschrieben haben und wie viele Nicht genügend. Ein Tipp führt zur vollen Auswertung.

Nach dem **Ganze Klasse bewerten** führt ein Knopf direkt dorthin — du siehst also sofort, wie die Schularbeit ausgefallen ist.

Die Auswertung zeigt:

- den **Klassendurchschnitt** dieser Arbeit, groß und in Worten
- **wie viele 1er, 2er, 3er, 4er und 5er** es gab, als Balken mit Prozent und als Notenspiegel ausgeschrieben
- den Vergleich zur vorigen Arbeit und das Mittel aller
- beste und schwächste Note
- alle Namen mit ihrer Note, nach Note sortiert
- wer nicht mitgeschrieben hat

## Am Ende des Schuljahres

In der Fachstatistik ganz unten: **Schularbeit: alle auf einem Blatt**. Ein Ausdruck mit dem Vergleichsdiagramm über alle Termine und darunter je Arbeit ein eigener Block mit Notenspiegel, Prozenten, Schnitt und dem Satz, ob sie besser oder schlechter ausgefallen ist als die vorige.

Stell dafür oben auf **Ganzes Jahr**, sonst siehst du nur die Arbeiten des gewählten Semesters.

## Schularbeiten vergleichen

Schularbeiten haben in der Praxis das größte Gewicht, also ist die naheliegende Frage: **Ist die erste besser ausgefallen als die zweite?**

Unter *Statistik*, Fach auswählen, steht der Bereich **Schularbeit im Vergleich**, sobald es mindestens zwei Termine gibt. Er zeigt:

- ein **Säulendiagramm** der Notenschnitte über die Termine, mit einer Linie bei 4,0 als Grenze zum Nicht genügend
- eine **Tabelle** mit Termin, Thema, Schnitt, wie viele geschrieben haben, wie viele Nicht genügend, und in Worten, ob die Arbeit besser oder schlechter ausgefallen ist als die vorige
- je Termin eine **kleine Verteilungsgrafik** mit den Zahlen darunter ausgeschrieben

Darunter steht ein Satz wie: *Am besten ausgefallen ist die 1. mit 2,2, am schwächsten die 2. mit 3,8, Unterschied 1,6 Notenstufen.*

Das gilt nicht nur für Schularbeiten. Jede benotete Beurteilungsart mit mindestens zwei Terminen bekommt einen eigenen Vergleich, also auch Diktate, Tests oder eine selbst angelegte Beurteilung.

### Woran die App erkennt, was zusammengehört

Am **Datum**. Alle Schularbeiten mit demselben Datum sind eine Arbeit. Wer über *Ganze Klasse bewerten* eingetragen wird, bekommt ohnehin denselben Tag. Ein Nachschreibtermin an einem anderen Tag zählt als eigene Arbeit — das ist beabsichtigt, denn es ist eine eigene Arbeit.

Stimmt ein Datum nicht, lässt es sich in der Schüleransicht antippen und ausbessern.

### Jede Schularbeit für sich

Tipp in der Vergleichstabelle auf eine Zeile. Dann bekommst du diese eine Arbeit allein:

- Schnitt groß, dazu wie viele geschrieben haben, wie viele gefehlt haben, wie viele Nicht genügend
- der Vergleich zur vorigen und das Mittel aller Arbeiten
- die Verteilung als Grafik und als **Notenspiegel**
- beste und schwächste Note
- **alle Noten, nach Note sortiert**, mit der Grundlage daneben, und darunter wer nicht mitgeschrieben hat
- ein Knopf **Diese Schularbeit drucken** — ein eigenes Blatt für die Konferenz oder die Fachgruppe

## Notenspiegel

Überall dort, wo Noten ausgewertet werden, steht der Notenspiegel ausgeschrieben:

| Note | Beurteilung | Anzahl | Anteil |
|---|---|---|---|
| 1 | Sehr gut | 1 | 5,9 % |
| 2 | Gut | 6 | 35,3 % |
| 3 | Befriedigend | 6 | 35,3 % |
| 4 | Genügend | 3 | 17,6 % |
| 5 | Nicht genügend | 1 | 5,9 % |

Er steht in der Fachstatistik für das ganze Fach, bei jeder einzelnen Arbeit, auf dem Klassenblatt, auf dem Blatt je Arbeit und in der Word-Sicherung.

## Die Schüleransicht

Auf dem Elternsprechtag-Blatt steht neben dem Notenschnitt der **Klassenschnitt zum Vergleich**. Erst im Vergleich sagt ein Schnitt etwas. Die frühere Anzeige „Anzahl der Noten" ist entfallen.

Ganz oben steht die **allgemeine Leistungstendenz**: der Notenschnitt groß, daneben die Note in Worten und ein Pfeil, wohin sich die Leistung bewegt. Der Pfeil erscheint ab vier Noten, darunter wäre er Zufall und die App sagt das auch.

Liegt der Schnitt genau dazwischen, steht das auch so da: *zwischen Befriedigend und Genügend*. Ein „eher Genügend" bei 3,5 würde eine Entscheidung behaupten, die die Zahl nicht hergibt.

Darunter der **Schnitt je Beurteilungsart** — Schularbeit 3,5, Test 2,5 und so fort. Die frühere Anzeige „Anzahl der Noten" ist entfallen, sie hat nichts gesagt.

Dann gleich die Knöpfe: **Leistung eintragen**, Notiz, Foto, Elternsprechtag-Blatt. Sie stehen jetzt oben, nicht mehr ganz unten, damit der häufigste Handgriff ohne Scrollen erreichbar ist.

### Namen ausbessern

Ein Tippfehler im Namen fällt oft erst Wochen später auf. Tippe in der Schüleransicht auf den Namen oder auf **ändern** daneben. Die Noten hängen nicht am Namen, sondern an der Person, das Umbenennen kostet also nichts.

### Datum ausbessern

Der Tag der Schularbeit ist selten der Tag, an dem du sie korrigierst und einträgst. Klapp die Einträge auf, tipp auf das **unterstrichene Datum** und trag den richtigen Tag ein, im Format TT.MM. Die App prüft die Eingabe und lehnt einen 32. Jänner ab.

### Ausblick

Das ist der Teil für das Gespräch mit dem Kind. Drei Zeilen, mehr nicht:

```
AUSBLICK BIS ZUM SEMESTERENDE

So weiter wie bisher              Ø 3,0
Befriedigend · bleibt wie jetzt

Wenn die Mitarbeit besser wird    Ø 2,5
zwischen Gut und Befriedigend · 0,45 besser als so weiter

Wenn die Mitarbeit nachlässt      Ø 3,5
zwischen Befriedigend und Genügend · 0,45 schlechter als so weiter

Angenommen, es kommen bis dahin noch etwa 1× Schularbeit,
3× Mitarbeit dazu.
```

**Woher die Hochrechnung kommt.** Die App sieht auf den Kalender: Ist das Semester zur Hälfte um und liegen vier Mitarbeitseintragungen vor, kommen etwa vier dazu. Die künftigen Eintragungen bekommen in der ersten Zeile den bisherigen Schnitt dieser Person, in der zweiten die beste und in der dritten die schlechteste Stufe.

**Hat jemand noch gar keine Mitarbeitseintragung**, nimmt die App als Anzahl das, was in dieser Klasse üblich ist. Genau der Fall, über den man mit einem Kind spricht, das sich bisher nie gemeldet hat. Steht auch in der Klasse noch nichts, entfallen die beiden unteren Zeilen und die App sagt, warum.

**Darunter der Satz, um den es eigentlich geht:**

> Die Mitarbeit kostet dich gerade 0,5 Notenstufen.
> Ohne sie stünde jetzt Ø 2,5 da statt Ø 3,0.

Steht die Mitarbeit gut, heißt es umgekehrt *bringt dir gerade*. Das ist die eine Zahl, die ein Kind versteht.

**Es wird dabei nichts verändert und nichts gespeichert.** Ist der Zeitraum abgeschlossen, entfällt der Ausblick, denn dann ist die Note vergeben.

### Thema einer Leistung

In jeder Eingabemaske gibt es ein freiwilliges Feld **Thema**: Bruchrechnung, Gleichungen, Seite 42. Es steht danach beim Eintrag, auf dem Elternsprechtag-Blatt und in der Word-Sicherung. Leer lassen ist der Normalfall, dann steht dort wie bisher nur die Beurteilungsart.

In der Sammelerfassung gilt das Thema für die ganze Runde. Du kannst es auch nachtragen, wenn schon die halbe Klasse eingetragen ist — die bereits gesetzten Zeilen ziehen mit.

## Leistungsniveaus: nur in den Hauptgegenständen

Die Unterscheidung **Standard AHS** und **Standard** gibt es nur in **Deutsch, Mathematik und Englisch**. In den theoretischen Nebengegenständen (Geografie, Geschichte, Biologie, Physik, …) und in den praktischen (Musik, Bildnerische Erziehung, Werken, Bewegung und Sport) gibt es sie nicht — dort gilt **ein** Schlüssel für alle.

Die App schlägt das beim Anlegen selbst vor: Fächer mit Deutsch, Mathematik oder Englisch im Namen bekommen Niveaus, die Nebenfach-Vorlagen nicht. Ändern kannst du es jederzeit unter *Einstellungen*, **Fächer**, Fach auswählen, Schalter **Leistungsniveaus**.

Ist es ausgeschaltet:

- die Niveau-Auswahl verschwindet aus der Schüleransicht
- die Schlüsseltabelle hat nur **eine** Spalte, überschrieben mit *Notenschlüssel*
- auf den Blättern steht kein Niveau mehr
- alle bekommen für denselben Prozentwert **dieselbe** Note

Das war vorher anders: Die App hat das Niveau in jedem Fach angesetzt. In Geografie bekamen damit zwei Kinder für dieselbe Prozentzahl zwei verschiedene Noten, je nachdem, was in Deutsch eingestellt war.

## Jemanden umstufen

Stellst du in der Schüleransicht das **Leistungsniveau** um, gilt ab dann ein anderer Notenschlüssel. Die App leitet deshalb jede Note, die aus Punkten oder Prozent entstanden ist, **neu ab**: 66 Prozent sind bei Standard eine 1 und bei Standard AHS eine 3.

Vorher fragt sie und zeigt jede einzelne Änderung mit Grundlage, alter und neuer Note. Sagst du Nein, bleibt alles, wie es war. Das Umstufen gilt für die ganze Klasse, also für alle Fächer.

**Hast du eine Note direkt angetippt**, gibt es keine Prozentzahl, aus der sich etwas ableiten ließe. Dafür kommt eine zweite Frage: Die App nimmt dann an, die Leistung habe an der **unteren Grenze der Note** gelegen. Eine 1 bei Standard heißt „mindestens 64 %", und das ist bei Standard AHS eine 3. Die Annahme steht danach im Klartext beim Eintrag und lässt sich durch Zurückstufen wieder rückgängig machen.

Der saubere Weg bleibt, Schularbeiten über **Punkte** einzutragen. Dann braucht es keine Annahme.

**Unberührt bleibt, was dein Urteil ist:** Mitarbeit, Hausübung, Kompetenz-Check und jede Note, die du direkt angetippt hast. Die Mitarbeit hängt nicht am Leistungsniveau; wer jede Stunde mitarbeitet, arbeitet nicht schlechter mit, weil er umgestuft wurde.

Dasselbe passiert, wenn du die Leistungsniveaus in einem Fach **abschaltest** oder eine Klasse von **1. Klasse auf 2. bis 4. Klasse** stellst.

## Semester abschließen

Am Ende eines Semesters trägst du die Note ein, die du vergibst. Ab dann steht dieses Semester fest, und das ganze Jahr wird aus dieser Note und dem zweiten Semester gerechnet statt aus allen einzelnen Leistungen.

**Für die ganze Klasse:** in der Klassenliste unten der Knopf *1. Semester abschließen*. Dort steht je Kind der Rechenwert und fünf Kacheln; die vorgeschlagene ist dünn umrandet. *Alle Vorschläge übernehmen* setzt in einem Zug alles, was noch offen ist.

**Einzeln:** in der Schüleransicht unter dem Notenschnitt.

Ob beide Semester gleich zählen oder das zweite doppelt, stellst du unter *Einstellungen*, **Jahresnote**, ein.

Stellst du die Ansicht auf *Ganzes Jahr*, heißt der Knopf *Jahresnote festlegen*. **Aufheben geht jederzeit**, es wird nichts gelöscht.

## Eigener Notenschlüssel

*Einstellungen*, **Fächer**, Fach auswählen, **Notenschlüssel**, Abschnitt **Eigener Notenschlüssel**, Knopf **selbst festlegen**.

Dort stehen vier Zahlen: ab wie viel Prozent es eine 1, eine 2, eine 3 und eine 4 gibt. Alles darunter ist eine 5. Führt das Fach Leistungsniveaus, gibt es die vier Zahlen zweimal, einmal je Niveau.

Jede Zahl muss kleiner sein als die darüber und zwischen 1 und 100 liegen. Solange das nicht stimmt, steht es in Rot darunter, und das Fach rechnet weiter mit dem bisherigen Schlüssel — es entsteht also nie ein halbfertiger Schlüssel, mit dem benotet wird.

**Bereits eingetragene Noten ändern sich dadurch nicht.** Der neue Schlüssel gilt für alles, was du ab dann über Prozent oder Punkte eingibst. Eine alte Note, die nach dem neuen Schlüssel anders ausfallen soll, trägst du neu ein.

Das ist der Unterschied zum **Wechsel des Leistungsniveaus**: Dort werden die Noten neu abgeleitet, weil dieselbe Leistung mit einem anderen Maßstab gemessen wird. Hier änderst du den Maßstab selbst, mitten im Jahr, und die Noten davor sind nach dem Maßstab vergeben worden, der damals galt.

Mit **Wieder die Vorgabe verwenden** kommst du zum voreingestellten Schlüssel zurück.

## Welcher Notenschlüssel gilt

*Einstellungen*, **Fächer**, Fach auswählen, **Notenschlüssel**. Dort steht der Schlüssel als Tabelle zum Nachlesen, Note für Note, mit **beiden Leistungsniveaus nebeneinander**:

| Note | | Standard AHS | Standard |
|---|---|---|---|
| 1 | Sehr gut | 90 bis 100 % | 64 bis 100 % |
| 2 | Gut | 77 bis 89 % | 51 bis 63 % |
| 3 | Befriedigend | 64 bis 76 % | 37 bis 50 % |
| 4 | Genügend | 51 bis 63 % | 25 bis 36 % |
| 5 | Nicht genügend | unter 51 % | unter 25 % |

Das gilt für Schularbeit, Grammatik-Wiederholung und Rechtschreib-Überprüfung, in **jedem** Fach gleich, also auch in Mathematik.

Ist im Fach ein **Diktat** eingeschaltet, steht darunter zusätzlich die Tabelle nach Fehleranzahl:

| Note | | Standard AHS | Standard |
|---|---|---|---|
| 1 | Sehr gut | 0 bis 1 | 0 bis 5 |
| 2 | Gut | 2 bis 3 | 6 bis 7 |
| 3 | Befriedigend | 4 bis 5 | 8 bis 9 |
| 4 | Genügend | 6 bis 7 | 10 bis 11 |
| 5 | Nicht genügend | ab 8 | ab 12 |

Bezugsgröße ist ein geübtes Diktat mit etwa 45 bis 65 Wörtern.

Die App zeigt nur die Tabellen, die im geöffneten Fach auch zum Tragen kommen — in Mathematik also keine Diktattabelle. Ist gerade keine Kategorie mit Schlüssel eingeschaltet, sagt sie das, statt eine leere Tabelle zu zeigen.

In der **1. Klasse** gibt es nur eine Spalte, dort sind die Leistungsniveaus noch nicht getrennt. Der Schlüssel entspricht dem von Standard AHS, mit einem größeren Bereich beim Genügend (25 bis 63 %).

Die Tabellen sind reine Auskunft. Gerechnet wird damit, sobald du beim Eintragen Prozent, Punkte oder Fehler eingibst. Eine Note direkt antippen kannst du immer, dann greift kein Schlüssel.

## Krank oder nicht gemacht

Das ist in der App **nicht dasselbe**, und zwar in **jeder** Kategorie.

In jeder Eingabemaske steht unter den Stufen beziehungsweise neben den Notenkacheln ein eigenes, gestricheltes Feld:

> **– entschuldigt, zählt nicht**

Was damit eingetragen wird, ist festgehalten, aber **fließt in keine Rechnung ein**: nicht in den Notenschnitt, nicht in den Bonus, nicht in den Klassenschnitt einer Schularbeit, nicht in den Notenspiegel. Es steht im Verlauf, auf dem Elternsprechtag-Blatt und in der Sicherung, damit nachvollziehbar bleibt, warum an dieser Stelle nichts steht.

Die **unterste Stufe** — *nicht gemacht*, *keine Mitarbeit* — ist dagegen eine Bewertung und wirkt auch so.

| Situation | Eintrag | Wirkung auf die Note |
|---|---|---|
| Hausübung nicht gemacht | unterste Stufe *nicht gemacht* | verschlechtert (als Bonus oder als Anteil, je nach Einstellung) |
| Hausübung wegen Krankheit nicht gemacht | **entschuldigt, zählt nicht** | **keine** |
| Schularbeit nicht mitgeschrieben | **entschuldigt, zählt nicht** | **keine**, der Schnitt bleibt unverändert |
| Kompetenz-Check versäumt | **entschuldigt, zählt nicht** | **keine** |

Bei Schularbeiten, Diktaten und Überprüfungen heißt der Eintrag *nicht mitgeschrieben, keine Note*, sonst *entschuldigt, zählt nicht*. Gemeint ist beides Mal dasselbe.

**In der Sammelerfassung** steht dafür in jeder Zeile rechts das graue Feld mit dem Strich — auch bei Hausübung und Mitarbeit. Ein Tipp darauf ersetzt eine bereits gesetzte Stufe.

Häuft sich das Fehlen, weist die Klassenliste darauf hin (*„3× entschuldigt gefehlt"*). Das ist eine Erinnerung, kein Vorwurf: versäumte Leistungsfeststellungen wollen nachgeholt werden.

## Was benotet wird und was nicht

Hausübung und Mitarbeit sind in der App **keine Noten**. Sie werden in Stufen festgehalten:

| Kategorie | Stufen | Zeichen |
|---|---|---|
| Mitarbeit | sehr gute Mitarbeit · gute Mitarbeit · wenig Mitarbeit · keine Mitarbeit | ++ + ~ − |
| Hausübung | sehr gut gemacht · gut gemacht · gemacht · nicht gemacht | ++ + ~ − |
| Kompetenz-Check und alle anderen | wie die Hausübung, umbenennbar | ++ + ~ − |

**Alle Kategorien ohne Note haben dieselben vier Stufen und dieselben vier Zeichen.** Das ist Absicht: Die Felder liegen dann immer an derselben Stelle, egal welche Beurteilungsart offen ist, und du musst beim Eintragen nicht mehr hinsehen. Die vier Felder sind zusätzlich farblich abgestuft, von Grün über Oliv und Bernstein zu Rot.

Diese Einträge erscheinen im Verlauf, in der Statistik unter *Nur vermerkt, ohne Note*, auf dem Elternsprechtag-Blatt und in der Wochensicherung. Ein Tipp genügt, gespeichert wird sofort.

Weil es diese Einstufungen gibt, sind die früheren Knöpfe *Positiv* und *Negativ* entfallen. Die Notiz bleibt für alles, was in Worte gehört.

### Wo du das einstellst

*Einstellungen*, **Fächer**, Fach auswählen, **Beurteilungsarten**, Abschnitt **Benotet oder nur vermerkt**. Dort stehen **alle** Beurteilungsarten, auch die, die in diesem Fach gerade nicht verwendet werden. Die sind abgeblendet und tragen den Vermerk *aus* mit einem Knopf *einschalten* daneben.

Das ist wichtig zu wissen, weil der **Kompetenz-Check** nur in der Vorlage *Allgemein* von Haus aus dabei ist. In Mathematik, in allen drei Deutsch-Varianten und in den Nebenfach-Vorlagen musst du ihn erst einschalten, dann erscheinen seine Chips.

### Jede Kategorie darf ohne Note laufen

Das gilt nicht nur für Hausübung und Mitarbeit. **Jede** Kategorie lässt sich auf *ohne Note* stellen, auch der Kompetenz-Check, die Schularbeit, das Diktat oder eine selbst angelegte Beurteilung.

Beim **Kompetenz-Check** ist das besonders praktisch: Als Note bekommst du die Checkliste der Kompetenzen und daraus eine Ziffer. Auf *ohne Note* gestellt, bekommst du stattdessen vier Stufen zum Antippen — sehr gut gemacht, gut gemacht, gemacht, nicht gemacht — und ein Tipp genügt. Umschalten kannst du jederzeit, die bereits eingetragenen Daten bleiben in beiden Richtungen erhalten.

### Die Stufen selbst benennen

Die Vorgabetexte passen nicht überall. Deshalb steht in den Fach-Einstellungen unter jeder Kategorie ohne Note der Knopf **benennen**.

Dort tippst du jede Stufe selbst ein, von der besten zur schwächsten, und kannst mit **+ Stufe** und **− Stufe** zwischen zwei und fünf Stufen wählen. Für den Kompetenz-Check zum Beispiel: *vollständig erreicht · überwiegend erreicht · teilweise erreicht · noch nicht erreicht*.

Drei Dinge, die du wissen solltest:

- **Die Benennung gilt je Fach getrennt.** Deutsch in der 3A und Deutsch in der 4C können unterschiedliche Texte haben.
- **Umbenennen kostet keine Daten.** Die Einträge hängen an der Position der Stufe, nicht am Text. Ein bereits eingetragener Vermerk heißt danach einfach anders.
- **Ein leeres Feld holt die Vorgabe** für diese eine Stufe zurück, **Vorgabe zurückholen** stellt alle Texte wieder her.

Die Kurzzeichen passen sich der Anzahl an: bei zwei Stufen + −, bei drei + ~ −, bei vier ++ + ~ −, bei fünf ++ + ~ − −−. Ebenso die Farbabstufung.

### Du entscheidest, was in die Note einfließt

Unter *Einstellungen*, **Fächer**, Fach auswählen, **Beurteilungsarten**, Abschnitt **Benotet oder nur vermerkt** steht bei jeder Kategorie zuerst *Note* oder *ohne Note*. Bei *ohne Note* wählst du darunter die **Wirkung auf den Notenschnitt**, drei Möglichkeiten:

| Wirkung | Was passiert |
|---|---|
| **keine** | Die Einträge werden nur vermerkt und bleiben aus der Rechnung heraus. |
| **Bonus** | Die Einstufungen werden zusammengezählt und verschieben den Notenschnitt, insgesamt aber höchstens um die Obergrenze, die du darunter einstellst. |
| **eigener Anteil** | Die Kategorie bekommt feste Werte auf der Notenskala und einen eigenen Gewichtungsregler, zählt also wie eine Note. |

**Vorgabe ist bei der Mitarbeit *Bonus*, bei der Hausübung *keine*.**

### Wie der Bonus für die Mitarbeit rechnet

Der Grundgedanke: Wer mehr mitarbeitet, soll etwas davon haben. Die Mitarbeit darf aber nie über der Schularbeit stehen.

Deshalb zählt die App die Einstufungen zusammen, statt sie zu mitteln:

| Mitarbeit | Bonus je Eintrag |
|---|---|
| sehr gute Mitarbeit | −0,15 (verbessert) |
| gute Mitarbeit | −0,05 (verbessert ein wenig) |
| wenig Mitarbeit | +0,05 (verschlechtert ein wenig) |
| keine Mitarbeit | +0,15 (verschlechtert) |

Drei gute Mitarbeiten sind also besser als eine, sechs besser als drei. Nach oben ist trotzdem Schluss: Die Summe wird auf die Obergrenze gekappt, Vorgabe **0,5 Notenstufen**, einstellbar über den Regler *Bonus höchstens* zwischen 0,25 und 1,0.

Ein Beispiel: Zwei Schularbeiten mit Dreier ergeben den Schnitt 3,0. Mit dreimal sehr guter Mitarbeit werden daraus 2,55, mit sechsmal 2,50 und keinen Deut besser. Eine gekippte Note ist also möglich, ein Sprung vom Dreier auf den Einser nicht.

**Ohne Noten gibt es überhaupt keinen Schnitt und damit auch keinen Bonus.** Wer nur Mitarbeitseinträge hat und noch keine Schularbeit, hat weiterhin keinen Notenschnitt, egal wie fleißig. Das war vorher anders und ist der wichtigste Unterschied zur Einstellung *eigener Anteil*: Die trägt, solange sonst nichts eingetragen ist, allein den ganzen Anteil, und dann bestimmt eine einzige Mitarbeit die Note. Wenn du das nicht möchtest, nimm Bonus.

### Wo der Bonus sichtbar ist

- In der Schüleransicht steht unter dem Notenschnitt, wie er zustande kommt, zum Beispiel `2,7 − 0,45 Bonus`, und neben der Mitarbeit ein Merkzeichen `Bonus −0,45`.
- Im Notenverlauf sind es zwei Linien: lange Striche für den Schnitt der Noten, kurze Striche für den Wert mit Bonus, darunter ein Satz, der beide benennt.
- Auf dem Elternsprechtag-Blatt und in der Word-Sicherung steht derselbe Satz ausgeschrieben, samt Hinweis, wenn die Obergrenze erreicht wurde.

Auf *eigener Anteil* gestellt, bekommen die Stufen stattdessen feste Werte auf der Notenskala:

- Mitarbeit: sehr gute = 1, gute = 2, wenig = 3, keine = 5
- Hausübung: sehr gut gemacht = 1, gut gemacht = 2, gemacht = 3, nicht gemacht = 5

Das gilt für **jede** Kategorie, auch für Schularbeit, Diktat oder eine selbst angelegte Beurteilung. Du kannst also jede davon auf *ohne Note* stellen oder umgekehrt eine Einstufung mitzählen lassen. Die Einstellung gilt je Fach getrennt.

In den Einstellungen eines Fachs steht unter **Was zählt**, ausführlicher auf der Seite **Beurteilungsarten**, immer der aktuelle Stand im Klartext: welche Kategorien zählen, welche als Bonus wirken und mit welcher Obergrenze, und welche nur vermerkt werden.

Alle Texte in der App richten sich danach. Es wird nirgends behauptet, etwas werde nicht benotet, wenn du es doch mitzählen lässt.

Fächer, in denen aus einer früheren Fassung schon Noten in Mitarbeit oder Hausübung liegen, bleiben unverändert bei Noten, damit sich kein bereits angezeigter Notenschnitt rückwirkend ändert. Ebenso bleibt ein Fach, in dem du die Mitarbeit ausdrücklich auf *zählt mit* gestellt hast, genau dort stehen. Den Bonus bekommt nur, wo die Mitarbeit bisher gar keine Wirkung hatte.

## Nicht mitgeschrieben

Wer bei einer Schularbeit gefehlt hat, bekommt keine Note und auch keine Lücke. In der Notenvergabe steht unter dem Speichern-Knopf **nicht mitgeschrieben, keine Note**, in der Sammelerfassung ist es das graue Feld ganz rechts in der Zeile. Der Vermerk steht im Verlauf und auf dem Elternsprechtag-Blatt, geht aber in keine Berechnung ein.

## Ruhige Schüleransicht

Ganz oben stehen Notenschnitt, Anzahl der Noten, der Notenverlauf und die Zusammenfassung von Mitarbeit und Hausübung. Die vollständige Liste aller Einträge liegt hinter dem Knopf **Einzelne Einträge anzeigen**, damit die Ansicht auf den ersten Blick übersichtlich bleibt.

## Grafischer Verlauf

In der Schüleransicht steht über den Noten ein **Notenverlauf**: die Noten in zeitlicher Folge, oben die Eins, unten die Fünf, die lang strichlierte Linie ist der Schnitt der Noten, eine fein gepunktete Linie kommt dazu, sobald ein Bonus wirkt. Er erscheint, sobald mindestens zwei Noten vorliegen, und steht genauso auf dem Elternsprechtag-Blatt.

In der Statistik gibt es zusätzlich die **Verteilung der Noten** für die ganze Klasse, also wie oft welche Note vergeben wurde. Auch sie ist auf der Klassenübersicht mit ausgedruckt.

## Erstes und zweites Semester

Über der Klassenliste steht eine Leiste mit *1. Semester*, *2. Semester* und *Ganzes Jahr*. Sie entscheidet alles auf einmal:

- welche Noten und Einträge angezeigt werden
- welcher Notenschnitt gerechnet wird
- in welchen Zeitraum eine neu eingetragene Note fällt
- welchen Zeitraum das Elternsprechtag-Blatt zeigt

Steht die Leiste auf *Ganzes Jahr*, landet eine neue Note automatisch im Semester, das zum heutigen Datum passt. September bis Jänner ist das erste, Februar bis Juli das zweite Semester.

Bestehende Einträge aus der Zeit vor dieser Version wurden anhand ihres Datums einmalig zugeordnet. Auf dem Elternsprechtag-Blatt und in der Wochensicherung stehen immer beide Semesterschnitte und der Jahresschnitt nebeneinander.

Ein Hinweis dazu, falls es beim Elternsprechtag Nachfragen gibt: Im Modus *Anteil in Prozent* wird der Jahreswert aus den Anteilen des ganzen Jahres neu gerechnet, er ist also nicht einfach der Mittelwert der beiden Semester. Ist eine Kategorie nur in einem Semester besetzt, trägt sie dort den vollen Anteil, über das Jahr aber nur ihren eigenen. Der Jahreswert kann dadurch knapp neben den beiden Semesterwerten liegen. Das ist rechnerisch richtig und liegt am Prozentmodell selbst. Im Modus *Faktor je Note* liegt der Jahreswert dagegen immer zwischen den beiden Semesterwerten.

## Neue Fassung einspielen

Die Noten liegen nicht in der Programmdatei, sondern im Speicher des Browsers. Eine neue Fassung einzuspielen heißt deshalb nur: die Datei `index.html` bzw. `Klassenheft.html` austauschen. Die Daten bleiben, wo sie sind, und werden von der neuen Fassung wiedergefunden.

Wichtig ist allein, dass die App am selben Ort bleibt. Ein Wechsel von der Datei auf eine Webadresse ist für den Browser eine andere Umgebung, dort ist zunächst nichts da. In dem Fall am alten Weg sichern und am neuen auf *Sicherung zusammenführen*.

Zusätzlich legt die App bei jeder neuen Fassungsnummer von selbst eine Sicherheitskopie im Gerät an. Sie steht unter *Einstellungen*, **Sicherung**, und lässt sich mit einem Tipp zurückholen.

## Wochensicherung

*Einstellungen*, **Sicherung**. Den Knopf **gedrückt halten**, bis der Balken ganz grün ist, knapp zwei Sekunden. Danach die Datendatei ablegen. Erst dann erscheint *Gesichert* mit Häkchen. Ist am Rechner ein Sicherungsordner gewählt, geht das Ablegen von selbst. Es entstehen immer **zwei** Dateien:

| Datei | wofür |
|---|---|
| `Klassenheft_Sicherung_JJJJ-MM-TT.**json**` | die **wichtige**: nur damit lässt sich der Stand zurückspielen oder mit einem anderen Gerät zusammenführen |
| `Klassenheft_Sicherung_JJJJ-MM-TT.**docx**` | zum Nachlesen und Ausdrucken |

Hast du einen **Sicherungsordner** eingerichtet (geht nur in Chrome und Edge am Rechner), legt die App beide Dateien von selbst dorthin.

Sonst — also am iPhone, iPad und in Safari am Mac — erscheint nach dem Sichern ein Kasten mit **zwei Knöpfen**, einen je Datei. Du tippst sie nacheinander an.

Das ist Absicht und kein Umweg: Zwei Downloads unmittelbar hintereinander lässt **Safari nicht durch**, es unterdrückt den zweiten stillschweigend. Genau so ist früher die Word-Datei angekommen und die Datendatei nicht — und ohne die kann man nichts zusammenführen. Ein Tipp ist ein Download, und den lässt jeder Browser durch.

Wer nur schnell den Datenstand braucht, etwa um ihn auf dem anderen Gerät zusammenzuführen, nimmt **Nur die Datendatei (.json)**.

## Handy und Rechner zusammenführen

Es gibt zwei Wege. Beide gehen ohne Cloud und ohne Internet.

### Weg 1: direkt im WLAN, ohne Datei

1. Am Rechner `Klassenheft_Uebertragung.command` doppelklicken (unter Windows die `.bat`-Datei). Es öffnet sich ein Fenster mit einer Adresse und einem vierstelligen Zahlencode. **Das Fenster offen lassen.**
2. Am Handy oder iPad die angezeigte Adresse im Browser eingeben, zum Beispiel `http://192.168.0.31:8787`. Die App öffnet sich dort.
3. Auf beiden Geräten unter *Einstellungen*, **Handy und Rechner**, den Zahlencode eintippen.
4. Am Gerät mit den neueren Einträgen auf *Daten hier ablegen* tippen.
5. Am anderen Gerät auf *Daten holen und zusammenführen* tippen.
6. Fertig. Das Fenster am Rechner kann geschlossen werden, damit ist auch die Ablage gelöscht.

Beide Geräte müssen im selben WLAN sein. Der Abschnitt *Direktübertragung im WLAN* erscheint unter **Handy und Rechner** nur, wenn das Programm gerade läuft.

Falls beim ersten Doppelklick am Mac eine Warnung kommt: einmal mit der rechten Maustaste auf die Datei klicken und *Öffnen* wählen. Fehlt Python, sagt das Fenster, wie es nachinstalliert wird.

### Weg 2: über die Sicherungsdatei

1. Am Gerät mit den neueren Einträgen unter *Einstellungen*, **Sicherung**, den Knopf gedrückt halten.
2. Die JSON-Datei auf das andere Gerät bringen, per AirDrop, Netzwerkfreigabe, Kabel oder Mail.
3. Dort unter *Einstellungen*, **Handy und Rechner**, auf *Sicherung zusammenführen* tippen und die Datei wählen.

### Einstellungen festschreiben

Beim Zusammenführen galt bisher immer der neuere Stand der Einstellungen, also Gewichtung, Beurteilungsarten, Notenschlüssel und Leistungsniveaus. Wer die Bewertung fertig eingerichtet hat, will das nicht mehr: dann soll ein Zusammenführen nur noch Noten bringen.

Dafür gibt es unter *Einstellungen* die Seite **Festschreiben** mit einem Schalter je Fach und dem Knopf *Alle festschreiben*. Derselbe Schalter steht auch in den Einstellungen des Fachs.

Festgeschrieben heißt:

- Beim Zusammenführen bleibt die Bewertung dieses Fachs unverändert, egal von welchem Gerät die Datei kommt und wie neu sie ist.
- Noten, Einstufungen, Fotos und neue Namen kommen weiterhin dazu.
- Nach dem Zusammenführen steht in der Meldung, bei wie vielen Fächern die Festschreibung gegriffen hat.
- Du selbst kannst jede Einstellung jederzeit ändern. Die Festschreibung richtet sich gegen das Zusammenführen, nicht gegen dich.

Ist ein Fach nur auf einem Gerät festgeschrieben, gilt dieser Stand auf beiden: Eine Festschreibung ist eine Entscheidung und gewinnt gegen jeden Zeitstempel.

Bei beiden Wegen gilt: Es wird nichts gelöscht und nichts überschrieben. Fehlende Klassen, Namen, Fächer und Einträge kommen dazu, bei zwei Fassungen desselben Eintrags gewinnt die neuere. Der Vorgang lässt sich beliebig oft wiederholen, es entstehen keine Dubletten.

## Verlauf je Beurteilungsart

Eine einzige Linie für alles ist für dich lesbar, für Eltern nicht: Schularbeiten, Mitarbeit und Hausübungen liegen dort durcheinander, und man sieht nicht, woran es liegt.

Deshalb gibt es jetzt zusätzlich **eine Linie je Beurteilungsart**, untereinander:

- in der **Schüleransicht** unter *Verlauf je Beurteilungsart*
- auf dem **Elternsprechtag-Blatt** gleich unter der Gesamtgrafik
- in der **Statistik** als Klassenschnitt je Beurteilungsart über die Zeit

Zwei Skalen, nicht eine. Noten laufen von 1 bis 5. Einstufungen wie Mitarbeit und Hausübung tragen ihre eigenen Stufen an der Achse, von der besten oben bis zur schwächsten unten. Sie werden **nicht** in Noten umgerechnet, denn eine Hausübung ist keine Note. Oben ist immer das Gute, in beiden Skalen.

Die gestrichelte Linie in einer Notenlinie ist der Schnitt dieser Beurteilungsart. Bei den Einstufungen steht daneben, welche Stufe im Mittel herauskommt, zum Beispiel *meist gute Mitarbeit*.

## Elternsprechtag

Unter *Statistik* ein Fach wählen. Dort gibt es *Klassenübersicht drucken* und *Alle Einzelblätter drucken*.

**Das Blatt zeigt das Fach, aus dem du druckst.** Druckst du in 2a Mathematik, steht Mathematik darauf und sonst nichts. Bis Version 17.9.2 standen immer alle Fächer der Klasse darauf, auch Bewegung und Sport mit seinem eigenen Bewertungsschema. Brauchst du doch ein Blatt über alle Fächer einer Klasse, etwa weil du dieselbe Klasse in zwei Fächern hast, gibt es dafür in der Statistik den Knopf *Einzelblätter über alle Fächer der Klasse*. Ein einzelnes Blatt gibt es auch direkt bei der Schüler:in über *Elternsprechtag-Blatt*. Im Druckdialog lässt sich das Blatt als PDF sichern und den Eltern mitgeben.

Damit im Kopf des Blattes der richtige Name steht, unter *Einstellungen* ganz oben auf den Namen tippen und einmal *Lehrkraft* und *Schuljahr* eintragen.

## Datenschutz

Alle Daten liegen im lokalen Speicher des Browsers auf dem jeweiligen Gerät. Es gibt keinen Server im Internet, keine Cloud und keinen Austausch zwischen Lehrkräften. Der Service Worker speichert ausschließlich die Programmdateien zwischen, niemals Schülerdaten.

Das Übertragungsprogramm läuft nur, solange sein Fenster offen ist, es ist nur im eigenen WLAN erreichbar, es schreibt nichts auf die Festplatte und die Ablage ist durch den Zahlencode geschützt, der ausschließlich in diesem Fenster steht. Am sichersten ist es, das Fenster gleich nach der Übertragung zu schließen.

Wichtig für die Testphase: Jede Kolleg:in klärt selbst kurz mit der Schulleitung ab, dass sie das Werkzeug mit echten Schülerdaten nutzt.

Ebenfalls wichtig: iOS räumt den lokalen Speicher von Web-Apps auf, die längere Zeit nicht geöffnet werden. Die Wochensicherung ist deshalb kein Luxus, sondern der eigentliche Schutz vor Datenverlust.
