### Erstellung von Anlagen / Eingabe der Nutzung

- Komponente anlegen und beschriften
- Parameter Lastgang, Profil und Stromverbrauch anlegen

![Anlagen1](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/Anlagen1.png)

- In Reiter „Value Fields“ ein neues Function Field zeichnen

![Anlagen2](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/Anlagen2.png)

- Neue Funktion entsprechend gewünschten Profil anlegen

![Anlagen3](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/Anlagen3.png)

- X- und y-Achse skalieren (auf Achse zum Bearbeiten klicken) und Graphen zeichnen (Rechtsklick in das Funktionsfeld)

![Anlagen4](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/Anlagen4.png)

- Funktion als Tabelle exportieren

![Anlagen5](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/Anlagen5.png)

- Mit Value Field des Parameters Profil verknüpfen (Tabelle via Drag&Drop in das Value-Field des Parameters ziehen)

![Anlagen6](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/Anlagen6.png)

- Gleichung für Lastgang erstellen und berechnen lassen

![Anlagen7](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/Anlagen7.png)


### Erstellung von Anforderungen

- Übergeordnete Komponente erstellen (hier Energieverbrauch & Energieausweis)
- Parameter erstellen
- Einheit definieren (später für das Analysetool wichtig)
- Funktion auf Export umstellen
- Grenzwerte definieren

![Anforderungen](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/anforderungen.PNG)


### Mapping für Simulationstools / Thermische Simulation

Um gewisse Simulationen und Berechnung durchzuführen, können andere Tools angesprochen werden. Seitens des Forschungsbereichs wird das eigens entwickelte TopPhiCO2-Excel-Tool für eine thermische Simulation verwendet.

- Im Reiter Tools das entsprechende Tool auswählen

![mappingToolWaehlen](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/mappingToolWaehlen.png)

- Zuzuweisende Komponente auswählen und auf „Assign Components“ klicken

![mappingAssignComponents](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/mappingAssignComponents.png)

- Gewünschte Regeln im Dropdown Menü den Input Parametern zuweisen

![mappingInputParam](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/mappingInputParam.PNG)

- Mapping Regeln können mit der Funktion „Edit selected tool“ angepasst werden. Hier können sowohl Input, als auch Output Regeln definiert werden

![mappingEditSelectedTool](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/mappingEditSelectedTool.PNG)

- Ergebnisse der thermischen Simulation werden laut Output-Regeln in die ausgewählten Parameter gespielt und mit den vordefinierten Grenzwerten verglichen. Überschrittene Grenzwerte werden visuell (rot) gekennzeichnet

![mappingGrenzwerte](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/mappingGrenzwerte.PNG)


Es können alle Value Fields wie z.B. die berechneten Lastprofile (z.B. Strom, Kälte) exportiert werden um z.B. in anderen Projekten importiert und genutzt zu werden.
- Value Fields auswählen und „Export to CSV“ auswählen

![mappingExportCSV](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/mappingExportCSV.PNG)


### Mapping für Simulationstools / LCC Berechnung

Wie im vorigen Abschnitt kann auch für die Lebenszykluskostenberechnung ein externes Simulationstool angesprochen werden. Hier wird die Simulation anhand einem sehr einfachen rudimentären LCC Excel Tool gezeigt.
- Mit den aus der thermischen Simulation erhaltenen Parametern das LCC-Analysetool anstoßen
- Tool auswählen

![lccTool](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/lccTool.PNG)

- Entsprechend Mapping Regeln zu analysierende Komponenten auswählen

![lccRegeln](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/lccRegeln.PNG)

- Simulation starten

![lccStart](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/lccStart.PNG)

- In die Komponente LCC und Baukosten werden die Ergebnisse in das Modell zurückgespielt und mit den Grenzwerten verglichen

![lccGrenzwerte](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/lccGrenzwerte.PNG)
