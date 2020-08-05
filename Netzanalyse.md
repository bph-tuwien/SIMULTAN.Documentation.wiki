Nach der Modellierung des einzelnen Objektes und Simulation seiner Lastgänge und LCC Kosten wird zur Netzanalyse gewechselt. Dazu wird das eigene Netzprojekt gestartet. Hier wird zuerst einmal das Kältenetz geöffnet. Das verwendete Netz bildet das Flughafensystem mit den vorhandenen Lastprofilen des Jahres 2016 ab.
Dieses Netz kann mit Hilfe einer externen Simulation bzgl. Auslastung analysiert werden. Hierzu werden die von der externen Simulation benötigten Werte (Components --> SimulationParameters, ValueFields --> ChillerChi, CollectorTemp, TemperatureIncrease, Networks --> Kaeltenetz) markiert.
Dann unter Tools --> Export Cooling System auswählen und einen Ordner für den Export auswählen


### Objekt als Komponente hinzufügen
-Im Kältenetz das neue Objekt (in diesem Fall die neue Logistikhalle) hinzufügen. Objektliste --> add Component
-Objekt kennzeichnen, dass es in einem Netzwerk verortet werden kann

### Lastprofil importieren
-Kühllastprofil importieren: ValueFields  Import CSV
-Lastprofil mit dem Objekt verknüpfen, indem dem Objekt ein Parameter hinzugefügt wird und mit Set Value Field die importiere Lastprofiltabelle ausgewählt wird

### Verbraucher im Netz hinzufügen und verorten
-Verbraucher im Netz hinzufügen: Dazu den Reiter Networks auswählen  Kaeltenetz  Rechtsklick Edit Network  Es öffnet sich die logische Sicht des Netzwerks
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




