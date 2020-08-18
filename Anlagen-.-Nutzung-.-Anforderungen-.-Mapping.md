### Erstellung von Anlagen / Eingabe der Nutzung

- Komponente anlegen und beschriften
- Parameter Lastgang, Profil und Stromverbrauch anlegen
- In Reiter „Value Fields“ ein neues Function Field zeichnen
- Neue Funktion entsprechend gewünschten Profil anlegen
- X- und y-Achse skalieren (auf Achse zum Bearbeiten klicken) und Graphen zeichnen (Rechtsklick in das Funktionsfeld
- Funktion als Tabelle exportieren
- Mit Value Field des Parameters Profil verknüpfen (Tabelle via Drag&Drop in das Value-Field des Parameters ziehen)
- Gleichung für Lastgang erstellen und berechnen lassen


### Erstellung von Anforderungen

- Übergeordnete Komponente erstellen (hier Energieverbrauch & Energieausweis)
- Parameter erstellen
- Einheit definieren (später für das Analysetool wichtig)
- Funktion auf Export umstellen
- Grenzwerte definieren


### Mapping für Simulationstools / Thermische Simulation

Um gewisse Simulationen und Berechnung durchzuführen, können andere Tools angesprochen werden. Seitens des Forschungsbereichs wird das eigens entwickelte TopPhiCO2-Excel-Tool für eine thermische Simulation verwendet.

- Im Reiter Tools das entsprechende Tool auswählen
- Zuzuweisende Komponente auswählen und auf „Assign Components“ klicken
- Gewünschte Regeln im Dropdown Menü den Input Parametern zuweisen
- Mapping Regeln können mit der Funktion „Edit selected tool“ angepasst werden. Hier können sowohl Input, als auch Output Regeln definiert werden
- Ergebnisse der thermischen Simulation werden laut Output-Regeln in die ausgewählten Parameter gespielt und mit den vordefinierten Grenzwerten verglichen. Überschrittene Grenzwerte werden visuell (rot) gekennzeichnet

Es können alle Value Fields wie z.B. die berechneten Lastprofile (z.B. Strom, Kälte) exportiert werden um z.B. in anderen Projekten importiert und genutzt zu werden.
- Value Fields auswählen und „Export to CSV“ auswählen


### Mapping für Simulationstools / LCC Berechnung

Wie im vorigen Abschnitt kann auch für die Lebenszykluskostenberechnung ein externes Simulationstool angesprochen werden. Hier wird die Simulation anhand einem sehr einfachen rudimentären LCC Excel Tool gezeigt.
- Mit den aus der thermischen Simulation erhaltenen Parametern das LCC-Analysetool anstoßen
- Tool auswählen
- Entsprechend Mapping Regeln zu analysierende Komponenten auswählen
- Simulation starten
- In die Komponente LCC und Baukosten werden die Ergebnisse in das Modell zurückgespielt und mit den Grenzwerten verglichen

