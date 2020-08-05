### Kältenetz 
Nach der Modellierung des einzelnen Objektes und Simulation seiner Lastgänge und LCC Kosten wird zur Netzanalyse gewechselt. Dazu wird das eigene Netzprojekt gestartet. Hier wird zuerst einmal das Kältenetz geöffnet. Das verwendete Netz bildet das Flughafensystem mit den vorhandenen Lastprofilen des Jahres 2016 ab.
Dieses Netz kann mit Hilfe einer externen Simulation bzgl. Auslastung analysiert werden. Hierzu werden die von der externen Simulation benötigten Werte (Components --> SimulationParameters, ValueFields --> ChillerChi, CollectorTemp, TemperatureIncrease, Networks --> Kaeltenetz) markiert.
Dann unter Tools --> Export Cooling System auswählen und einen Ordner für den Export auswählen


### Objekt als Komponente hinzufügen
-Im Kältenetz das neue Objekt (in diesem Fall die neue Logistikhalle) hinzufügen. Objektliste --> add Component
-Objekt kennzeichnen, dass es in einem Netzwerk verortet werden kann

### Lastprofil importieren
-Kühllastprofil importieren: ValueFields --> Import CSV
-Lastprofil mit dem Objekt verknüpfen, indem dem Objekt ein Parameter hinzugefügt wird und mit Set Value Field die importiere Lastprofiltabelle ausgewählt wird

### Verbraucher im Netz hinzufügen und verorten
-Verbraucher im Netz hinzufügen: Dazu den Reiter Networks auswählen --> Kaeltenetz --> Rechtsklick Edit Network --> Es öffnet sich die logische Sicht des Netzwerks
-Verbraucher im Netz hinzufügen bei der Leitung, wo das Objekt drangehängt wird
--> Rechtsklick auf Verbraucher „Open subnetwork“

-Verbraucher „Logistikhalle hinzufügen
Plus auswählen und in die Zeichenfläche klicken
-Verbindung hinzufügen
Plus Kante auswählen --> Knoten, die verbunden werden sollen, anklicken
-Zuordnung der logischen Komponenten zu der neu erstellten Kante und dem neu erstellten Knoten per Drag & Drop
-Gleiches für die Anschlusskante wiederholen
-Simgeo File öffnen und den Knoten an die richtige geographische Verortung setzen
-Fertiges Netz wie zuvor exportieren und simulieren (siehe Abschnitt 8) und Ergebnisvisualisierung anschauen


### Stromnetz
Nach der Kältenetzwerksimulation wird das Stromnetz analysiert. Dazu wird das eigene Stromnetzprojekt gestartet. Das verwendete Netz bildet das Flughafensystem mit den vorhandenen Lastprofilen des Jahres 2016 ab.

SIMULATIONSEXPORT
Dieses Netz kann mit Hilfe einer externen Simulation bzgl. Auslastung analysiert werden. Hierzu werden die von der externen Simulation benötigten Werte (Components --> SimulationParameters, Networks --> Stromnetz) markiert.
Dann unter Tools --> Export Electric Grid auswählen und einen Ordner für den Export auswählen

Das Hinzufügen von Objekten im Stromnetz erfolgt vollkommen ident zum Hinzufügen und Verorten von Objekten im Kältenetz und wird daher hier nicht noch einmal gesondert aufgezeigt. Schritte sind gleich zu Abschnitt Objekt als Komponente hinzufügen


### Visualisierungstool Netze / Grid Viewer
Visualisierung von Netzen, Daten Ergebnissen von SIMULTAN Netzwerken und Daten
Auswahl eines Ordners mit den Inputdaten der durchgeführten Simulation / Default mäßigt wird der GridViewer direkt mit den Daten der durchgeführten Simulation geöffnet.

Project Tree: Übersicht im Projekt
-Anzeigen der Infos des Netzes
-Ein/Ausblenden von Komponenten und Labels

ViewManager: Anpassung der Visualisierung
-Ein-/Ausblenden von Komponenten und Labels
-Geometrie mit den Ergebnissen einfärben je nach Auswahl

Graphs: Visualisierung von Daten
-Darstellung der Daten als Graph oder Tabelle
-Darstellung und Vergleich mehrerer Ergebnisse
-Bearbeitung von Daten
-Linked View von mehreren Graphen über Settings
-Einfache Auswahl des Zeitbereichs in der Diagramm-Übersicht

Model Time: Globale Steuerung der Zeit im Modell
-Auswahl Zeitpunkte
-Auswahl Zeitspanne
-Play (Visualisierung der Daten im Zeitraum)
