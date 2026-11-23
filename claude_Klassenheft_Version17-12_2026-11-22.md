# Klassenheft Version 17.12 (22.11.2026)

Fehlerbehebung zu 17.11. Baut auf 17.11 auf.

## Behoben
- **Elternsprechtag-Blatt und alle Ausdrucke wirkten leer.** Seit 17.11 (Farbwelt Salbei oder Terrakotta) kam die cremeweiße Bildschirmschrift auch aufs Papier: weiße Schrift auf weißem Blatt. Die Druckvorschau sah dadurch aus, als hätte sie sich nicht geöffnet. Das betraf das Elternsprechtag-Blatt, die Klassenübersicht, „Alle Einzelblätter drucken“, die Blätter aus der Statistik und die Schularbeits-Ausdrucke.
  - Der Ausdruck ist jetzt immer schwarz auf weiß, egal welche Farbe am Bildschirm eingestellt ist.
  - Noten-, Tendenz- und Diagrammfarben auf dem Blatt kommen wieder in den hellen Papierfarben. Die dunklen Bildschirmvarianten gelten nur noch am Bildschirm.
- Bei Farbe „Hell“ oder Amtlich-klar war der Druck schon vorher in Ordnung.

## Geprüft
- Belastungstest mit vielen Eintragsarten (Noten in allen Beurteilungsarten, nicht mitgeschrieben, Positiv, Negativ, Notiz, 1. und 2. Semester), alle drei Zeiträume.
  - Bildschirmgrößen: Handy 390 und 375 px, iPad hoch 820 px, Rechner 1280 px.
  - Erscheinungsbilder: Automatisch, Freundlich, Tafel-Leiste, Amtlich-klar.
  - Farben: Salbei, Terrakotta, Hell.
- Echte Mausklicks auf alle drei Reiter, auf den Knopf „Elternsprechtag-Blatt“ und auf alle Druckknöpfe in der Statistik. Jeder Klick erzeugt ein Blatt, keiner ist verdeckt, es gibt keine Fehlermeldungen. Gezählte Probleme: 0.
- Alle Elternsprechtag-Blätter für jede Schülerin und jeden Schüler, mit und ohne Fach, sowie Klassenübersicht und Einzelblätter: alle gefüllt.
- Das Blatt im Druckmodus als PDF erzeugt und angesehen: schwarz auf weiß, Diagramme lesbar.
- Funktionstests (26), Regressionstests (12) und die Prüfungen zu 17.11 (20): alle grün.

## Hinweis
- Die Meldung „ablage/status nicht gefunden“ in der Entwicklerkonsole ist gewollt. Die App fragt nach, ob das Übertragungsprogramm läuft. Ohne dieses Programm gibt es die Adresse nicht.
- Noch nicht auf echtem iPhone oder iPad geprüft. Falls beim Tippen auf das Blatt am iPhone weiterhin gar nichts erscheint, bitte melden und dazusagen, ob die App vom Home-Bildschirm oder in Safari geöffnet war.
