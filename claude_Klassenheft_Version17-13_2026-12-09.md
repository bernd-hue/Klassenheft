# Klassenheft Version 17.13 (09.12.2026)

Dringende Fehlerbehebung vor dem Elternsprechtag. Baut auf 17.12 auf.

## Problem
Das Elternsprechtag-Blatt und die Druckknöpfe in der Statistik öffneten am iPhone und am Mac keine Druckansicht.

## Ursache
- Mit der Sicherung vom 09.12.2026 lassen sich alle Blätter fehlerfrei erstellen: jede Schülerin, jeder Schüler, alle Fächer, alle Zeiträume, Klassenübersichten.
- Der schwache Punkt ist der letzte Schritt. Die App rief direkt den Druckdialog des Browsers auf. In Safari-Web-Apps (Homescreen am iPhone, „Zum Dock hinzufügen“ am Mac) geht dieser Dialog oft gar nicht auf. Es passiert dann einfach nichts.

## Neu: Druckansicht am Bildschirm
- Jeder Druckknopf öffnet zuerst das Blatt groß am Bildschirm, immer schwarz auf weiß. Das gilt für das Elternsprechtag-Blatt, das Blatt aus der Statistik, die Klassenübersicht, alle Einzelblätter und die Schularbeits-Ausdrucke. Das Blatt lässt sich am Elternsprechtag also direkt am iPad oder Mac zeigen, auch ohne Drucker.
- Oben gibt es drei Knöpfe:
  - **Drucken oder PDF**: öffnet den Druckdialog.
  - **In eigenem Fenster**: öffnet das Blatt als eigene Seite. Dort geht es über Teilen › Drucken (iPhone/iPad) oder Ablage › Drucken (Mac). Dort lässt es sich auch als PDF sichern.
  - **Schließen**: zurück in die App.
- Falls ein Blatt doch einmal nicht erstellt werden kann, erscheint statt nichts ein Fehlertext zum Weiterschicken.

## Geprüft
- Mit der echten Sicherung (2A, 2B, 3C, 6a): alle Blätter fehlerfrei.
- Echte Klicks auf „Elternsprechtag-Blatt“ und alle Druckknöpfe der Statistik bei Handy-, iPad- und Rechnergröße, Farben Hell und Salbei, große Schrift: Die Druckansicht öffnet sich jedes Mal und ist gefüllt.
- Im Druck selbst ist nur das Blatt zu sehen. Das eigene Fenster ist gefüllt und gleich formatiert.
- Funktions-, Regressions- und 17.11-Prüfungen: alle grün.
- Nicht prüfbar: echtes Safari. Die Safari-Engine ließ sich in der Testumgebung nicht installieren.
