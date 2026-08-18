Layerstruktur vorbereiten um einen guten Überblick zu schaffen:<br /> 
Beispiel: <br /> 

**1. Bibliothek**
 - 1.1. Materialbibiliothek
 - 1.2. Aufbautenbibilothek<br /> 

**2. Gebäude**
- 2.1. Aufbauten
- 2.2. Aufbautenzuweisungen
- 2.3. Raumliste<br /> 
</span> - 2.3.1. Erdgeschoß<br /> 
</span> - 2.3.2. Obergeschoß 1<br /> 
</span> - 2.3.3. Obergeschoß 2
- 2.4. Energieeinkauf
- 2.5. Nutzung
- 2.6. TGA - Technische Gebäude Ausstattung
usw.



# Material erstellen <br /> 
Um diesen Schritt zu erleichtern gibt es ein bereits vorhandenes Material welches man kopieren kann<br /> 
**drag an drop / ziehen und fallen lassen**<br /> 
**→ linke Maustaste & <kbd>Strg</kbd>-Taste (KOPIEREN)**

Oder Selbst erstellen eines Material <br /> 
neue Komponente anlegen (Headnavigationsfeld „Components“ unter „Add Component“ → danach im Property Editor (Einstellungen der Eigenschaften) bearbeiten 
- Eine neue Komponente anlegen 
- Im Property Editor bei Slot „Material“ auswählen


_wichtige Einstellungen zum neuen Material_
- Material haben Parameter wie Dichte, Leitfähigkeit und müssen angelegt werden
- um diesen Schritt zu erleichtern gibt es ein vorhandenes Material
- daraus kopiert man die Parameter in das neu angelegte Material 
- Kopieren: <kbd>Strg</kbd> + linke Maustaste → drag and drop
- Links in der Liste oder im Property Editor werden Parameter geändert
- Im Property Editor `Source` auf "User Input" stellen und materialbezogenen Werte eingeben

# Schicht erstellen
Schichten haben eine Referenz zu einem bestimmten Material 
- Eine neue Komponente anlegen 
- Im Property Editor bei Slot „Layer“ auswählen
- Referenz erstellen: <kbd>Alt</kbd> + linke Maustaste → drag and drop
- Wert als „aus Referenz“ definieren (werden automatisch von Material übernommen)
- Rechnung für R Widerstand erstellen = d/λ
- Dicke und Lage müssen „Input“ bleiben und manuell eingegeben werden

# Wandaufbau erstellen
Wandaufbauen bestehen aus Schichten 
- Eine neue Komponente anlegen 
- Im Property Editor bei Slot „Composite“ auswählen
- Die Schichten werden hinein gezogen nur linke Maustaste → drag and drop
- Rechnung erstellen für Gesamtdicke = d1+d2+d3+d3+usw



# Rechnung erstellen 
- Komponente auswählen, in welcher die Rechnung entstehen soll. (Wandaufbau, Schicht, …)
- im Navigationsfeld „Components“ „Add Calculation“ anklicken
- rechts im Property Editor bei „Expression“ eine Rechnung mit Variablen eingeben
- Variablen erscheinen direkt darunter 
- Parameter mit linke Maustaste → drag and drop ins Variabel Feld ziehen


# Aufbautenzuweisung
Da in einem Projekt mehrere Simgeodateien abgelegt werden können und auch Aufbauten bei mehreren Gebäuden in Benutzung sind, werden eigene Aufbautenzuweisungen für das jeweilige Gebäude kreiert. <br /> 
Es werden Komponenten erstellt die als Referenz einen Aufbau haben und zusätzlich einen Parameter Gesamtdicke.<br /> 
Komponenten der Aufbautenzuweisung muss im Property Editor bei Geometry Relation „Attaches to a Geometry Face“ ausgewählt haben

![Aufbauzuweisung](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/attaches%20to%20a%20geometry%20face%20(2).png)
![assign wall](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/surfaces_attaches%20to%20a%20surface.png)

Zuweisung wie unten erklärt durchführen!<br /> 
Danach:<br /> 
Es werden automatisch din und dout kreiert welche die Wanddicke im Geometry Viewer anzeigen. <br /> 
Rechnungen für din und dout erstellen.<br /> 
din und dout werden benutzt um die Richtung der Wanddicken zu definieren und beziehen sich auch auf die Referenzlinie der Wände, Boden, Decken.<br /> 
Außenwände und Dächer haben die Referenzlinie an der Außenkante und brauchen somit nur eines der beiden – zB nur din. Somit ist die din die Gesamtdicke des Bauteils. <br /> 
Innenwände haben ihre Referenzlinie auf der Achse und brauchen somit din und dout. Sowohl din als auch dout sind Hälfte der Gesamtdicke.<br /> 
Der Boden hat die Referenzlinie auf der Innen Gebäudeseite (Fußboden Oberkante), deswegen wird dout benutzt.<br /> 
- dinRechnung = d bzw. d/2 
- doutRechnung = d bzw. d/2 


# Aufbauten (Aufbautenzuweisungen) im GeometryViewer Flächen zuweisen 
- Vergewisserung, dass alle Aufbauten bei einer Aufbautenzuweisung referenziert wurden 
- Aufbautenzuweisungen werden zum Zuweisen von Flächen benutzt → nicht die Aufbauten direkt
- Komponenten der Aufbautenzuweisung muss im Property Editor bei Geometry Relation „Attaches to a Geometry Face“ ausgewählt haben
- die simgeo-Datei öffnen 
- Fläche(n) auswählen welche einem bestimmten Aufbau (in diesem Fall AW01) zugewiesen werden sollen
- im Property Editor den Button mit den 3 Punkten unter „No components“ drücken
- Im Assign Component Feld die gewünschte Aufbauzuweisung wählen 

![assign wall](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/Faces%20Aufbau%20zuweisen_3%20Punkte.png)
![assign wall](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/assign%20component.png)



# Räume erstellen
- Eine neue Komponente anlegen 
- Im Property Editor bei Slot „Geometry Volumes“ auswählen
- Bei Geometry Relation „Attaches to a geometry Volume“ auswählen 

![volumen room](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/attaches%20to%20a%20volume.png)
![assign a rrrom](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/Volumes_attaches%20to%20a%20volume.png)

# Räume im GeometryViewer Volumen zuweisen 
- Komponenten der Räume in der Raumliste muss im Property Editor bei Geometry Relation „Attaches to a Geometry Volume“ ausgewählt haben
- die simgeo-Datei öffnen 
- Volumen auswählen 
- im Property Editor den Button mit den 3 Punkten unter „No components“ drücken
- im Assign Component Feld den gewünschten Raum wählen

![assign a rrrom](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/Volumes%20Raum%20zuweisen_3%20Punkte.png.png)
![assign a rrrom](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/NewUI/assign%20room.png)

# Bibliothek importieren
Bibliothek von einem anderen Projekt exportieren und ins neue Projekte importieren<br /> 
Man kann entweder die Aufbauten einzeln oder mehrere gleichzeitig exportieren. Es werden alle exportierten Komponenten zusammen gelegt in eine Liste. <br /> 
Man muss danach also ein bisschen aufräumen. <br /> 
Tipp: Listen vorbereiten, welche nur Materiale beinhaltet soll. <br /> 
Da Aufbauten aus anderen Projekten referenziert werden auch Flächen, ist nun ein großes rotes X zu sehen im neuen Projekt. Um diese Verbindung zu lösen, Rechtsklick aufs `X` und auf „Remove missing Geo-References“ und im aufgehenden Feld auch „yes“ gehen.
