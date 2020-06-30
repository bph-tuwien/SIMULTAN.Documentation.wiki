### Download und Installation
Nach dem Download vom gezippten Ordner mit rechter Maustaste die Eigenschaften Ordner öffnen und bei "Zulassen, dass diese Datei Inhalte zusätzlich zu Dateieigenschaften indiziert werden" ein Hackerl setzen. 
Danach den Ordner extrahieren.
Nun kann im Ornder der Simultan Component Builder problemlos geöffnet werden.


### Start
Nach dem Start vom Simultan Component Builder (Component Manager) kann man entweder:
- ein neues Projekt starten 
- oder ein bereits bestehendes Projekt öffnen


### Neues Projekt starten
Im Headernavigationsbereich auf „File“ bzw. „Datei“, danach auf „New“ klicken. 
Jede Simultan-Datei hat einen Administrator. Neben dem Administrator gibt es noch weitere Rollen (wie unten angegeben), welche durch den Administrator vergeben werden können. Bestimmte Rollen, können im Simultan-Projekt nur jene Bereiche ändern, zu welchen sie auch Berechtigungen bekommen haben. 


_VORSICHT!_
**_Das Passwort des Administrators kann nicht zurückgesetzt werden._** 
Es ist sicherzustellen, dass Benutzername und Passwort nicht vergessen werden.
Das Projekt ist ansonsten nicht mehr verfügbar.
Das Zurücksetzen von Passwörtern der anderen Benutzerrollen (Architekt, Building Developer, Building, Contractor, Guest, Fire Safety, etc.) ist durch den Administrator möglich.


 
### Bestehendes Projekt öffnen
Im Headernavigationsbereich auf „File“, danach auf „Browse“ klicken und das Projekt wählen.
Es können nur bestehend Projekte geöffnet werden, welche als Simultan-Datei gespeichert wurden. 
Das Umwandeln der alten User-Interface-Dateien wird vom Simultan-Team der TU Wien durchgeführt. 		E-Mail an: simultantechnikteam@tuwien.ac.at


### Anlegen neuer Benutzter/User
Im Headernavigationsbereich auf „General“, danach auf „User Management“ klicken. 
Rechte Maustaste drücken und neue Benutzer „Add User“ mit Rollen und Passwörtern anlegen.

Benutzer und deren Rollen:
Jedem Benutzer wird bewusst eine Rolle geben, somit Berechtigungen in diesem Projekt. 
Benutzer können nur jene Bereiche editieren, welche in den Zuständigkeitsbereich der Rolle fallen.

Die verschiedenen Rollen:

* Administrator | Administrator
* Architect | Architekt
* Building Contractor | Bauunternehmer/Bauherr
* Building Developer | Bauträger/Bauentwickler
* Building Operator | Gebäudebetreiber
* Building Physics | Bauphysiker
* Energy Network Operator | Energienetzbetreiber
* Energy Supplier | Energieversorger
* Fire Safety | Brandschutz
* Guest | Gast
* Building Service Engineer | Gebäudetechniker
* Moderator | Moderator
* Process Measuring Control | Prozess-, Messsteuerung



# Headnagivationsfelder

### File
- öffnen bestehender Projekte
- anlegen neuer Projekte
- Datei speichern 
- Datei schließen

## General
- Benutzer/User Management 
anlegen neuer Benutzer 
kann auch erreicht werden unter „User List“ in der Toolbar direkt unter der Headnavigation

- ansehen bestehender Components

- aktivieren des Property Editors (Eigenschafteneinstellungen)

- erstellen und verwalten von Networks (Netzwerke)	
      springt automatisch zum Feld Networks an der unteren Leiste

- verwalten von Value Fields (Werte)
      springt automatisch zum Feld Networks an der unteren Leiste

- verwalten von Parametern
      springt automatisch zum Feld Networks an der unteren Leiste

- öffnen vom Projekt Explorer 
      steuert das Feld unten im Fenster mit allen Dateien, welche in der Simultan-Datei integriert/abgelegt sind wie zum Beispiel  
       Simgeo-Dateien (Zeichen-Dateien) für den Geometry Viewer oder imortierte Excelldateien etc.

- „Optionen“ sind weitere Einstellungen wie: 
   * „Environment“ / Umgebung:
     -- Visual Color Theme / farbliches Layout der Software (Dark & Orchid, Dark & Orange, Light & Blue)
     -- Sprache: Englisch und Deutsch (Deutsch wurde noch nicht übersetzt, deswegen sind auch hier die  
        meisten Begriffe auf Englisch)
     -- Updates: bei dieser Option, kann man auf eine vorige Version umsteigen um zum Beispiel zu 
        schauen, ob durch ein Update ein Fehler verursacht wurde und in einer alten Version nicht 
        vorkommt
   * „Clear Settings“
     -- Clear Setting, Reset Layout und Clear Credentials: setzt alle vorigen Einstellung zurück. 
     -- Ist nötig, wenn man am Gerät mit der alten Simultan Version gearbeitet hat.


### Tools

### Components
_add Component_  neue Komponenten hinzufügen 
Eine Komponente kann als eine beliebige Funktion (Slot) definiert werden (Element, Liste, Rechnung, Material, Geometrisches Objekt, Heizung, etc.). Komponenten können Subkomponenten und Parameter besitzen.
Z.B.: Ebenen-Struktur einer Komponente
1. Wandaufbau (Komponente)
1. 1. Schicht 1 (Komponente)
1. 1. 1. Dicke (Parameter)
1. 1. 2. Rohdichte (Parameter)
1. 1. 3. Wärmeleitzahl (Parameter)
1. 1. 4. Ect.
1. 2. Schicht 2 (Komponente)
1. 2. 1. Dicke (Parameter)
1. 2. 2. Rohdichte (Parameter)
1. 2. 3. Wärmeleitzahl (Parameter)
1. 2. 4. Ect.
1. 3. Schicht 3…ect (Komponente)
...

rechts im Property Editor werden Einstellungen für diese Komponente bearbeiten
- Name, Funktion (Slot) der Komponente 
- Bezug zur Geometrie (Geometry Relation) (flächenbezogen, volumenbezogen, begrenzend, etc.)


# Material erstellen
Um diesen Schritt zu erleichtern gibt es ein bereits vorhandenes Material welches man kopieren kann
**drag an drop / ziehen und fallen lassen**
**--> linke Maustaste & „Strg“-Taste (KOPIEREN)**

Oder Selbst erstellen eines Material 
neue Komponente anlegen (Headnavigationsfeld „Components“ unter „Add Component“ --> danach im Property Editor (Einstellungen der Eigenschaften) bearbeiten 
- Eine neue Komponente anlegen 
- Im Property Editor bei Slot „Material“ auswählen


_ wichtige Einstellungen zum neuen Material_
- Material haben Parameter wie Dichte, Leitfähigkeit und müssen angelegt werden
- um diesen Schritt zu erleichtern gibt es ein vorhandenes Material
- daraus kopiert man die Parameter in das neu angelegte Material 
- Kopieren: „Strg“ + linke Maustaste --> drag and drop
- Links in der Liste oder im Property Editor werden Parameter geändert
- Wert als „Input“ definieren und materialbezogenen Werte eingeben


# Schicht erstellen
Schichten haben eine Referenz zu einem bestimmten Material 
- Eine neue Komponente anlegen 
- Im Property Editor bei Slot „Layer“ auswählen
- Referenz erstellen: „Alt“ + linke Maustaste --> drag and drop
- Wert als „aus Referenz“ definieren (werden automatisch von Material übernommen)
- Rechnung für R Widerstand erstellen = d/λ
- Dicke und Lage müssen „Input“ bleiben und manuell eingegeben werden

# Wandaufbau erstellen
Wandaufbauen bestehen aus Schichten 
- Eine neue Komponente anlegen 
- Im Property Editor bei Slot „Composite“ auswählen
- Die Schichten werden hinein gezogen nur linke Maustaste --> drag and drop
- Rechnung erstellen für Gesamtdicke = d1+d2+d3+d3+usw



# Rechnung erstellen 
- Komponente auswählen, in welcher die Rechnung entstehen soll. (Wandaufbau, Schicht, …)
- im Navigationsfeld „Components“ „Add Calculation“ anklicken
- rechts im Property Editor bei „Expression“ eine Rechnung mit Variablen eingeben
- Variablen erscheinen direkt darunter 
- Parameter mit linke Maustaste  drag and drop ins Variabel Feld ziehen


# Aufbautenzuweisung
Da in einem Projekt mehrere Simgeodateien abgelegt werden können und auch Aufbauten bei mehreren Gebäuden in Benutzung sind, werden eigene Aufbautenzuweisungen für das jeweilige Gebäude kreiert. 
Es werden Komponenten erstellt die als Referenz einen Aufbau haben und zusätzlich einen Parameter Gesamtdicke.
Komponenten der Aufbautenzuweisung muss im Property Editor bei Geometry Relation „Attaches to a Geometry Face“ ausgewählt haben

Zuweisung wie unten erklärt durchführen!
Danach:
Es werden automatisch din und dout kreiert welche die Wanddicke im Geometry Viewer anzeigen. 
Rechnungen für din und dout erstellen.
din und dout werden benutzt um die Richtung der Wanddicken zu definieren und beziehen sich auch auf die Referenzlinie der Wände, Boden, Decken.
Außenwände und Dächer haben die Referenzlinie an der Außenkante und brauchen somit nur eines der beiden – zB nur din. Somit ist die din die Gesamtdicke des Bauteils. 
Innenwände haben ihre Referenzlinie auf der Achse und brauchen somit din und dout. Sowohl din als auch dout sind Hälfte der Gesamtdicke.
Der Boden hat die Referenzlinie auf der Innen Gebäudeseite (Fußboden Oberkante), deswegen wird dout benutzt.
- dinRechnung = d bzw. d/2 
- doutRechnung = d bzw. d/2 


# Aufbauten (Aufbautenzuweisungen) im GeometryViewer Flächen zuweisen 
- Vergewisserung, dass alle Aufbauten bei einer Aufbautenzuweisung referenziert wurden 
- Aufbautenzuweisungen werden zum Zuweisen von Flächen benutzt --> nicht die Aufbauten direkt
- Komponenten der Aufbautenzuweisung muss im Property Editor bei Geometry Relation „Attaches to a Geometry Face“ ausgewählt haben
- die simgeo-Datei öffnen 
- Fläche(n) auswählen welche einem bestimmten Aufbau (in diesem Fall AW01) zugewiesen werden sollen
- im Property Editor den Button mit den 3 Punkten unter „No components“ drücken
- Im Assign Component Feld die gewünschte Aufbauzuweisung wählen 


#Räume erstellen
- Eine neue Komponente anlegen 
- Im Property Editor bei Slot „Geometry Volumes“ auswählen
- Bei Geometry Relation „Attaches to a geometry Volume“ auswählen 


# Räume im GeometryViewer Volumen zuweisen 
- Komponenten der Räume in der Raumliste muss im Property Editor bei Geometry Relation „Attaches to a Geometry Volume“ ausgewählt haben
- die simgeo-Datei öffnen 
- Volumen auswählen 
- im Property Editor den Button mit den 3 Punkten unter „No components“ drücken
- im Assign Component Feld den gewünschten Raum wählen


#Bibliothek von einem anderen Projekt exportieren und ins neue Projekte importieren
Man kann entweder die Aufbauten einzeln oder mehrere gleichzeitig exportieren. Es werden alle exportierten Komponenten zusammen gelegt in eine Liste. 
Man muss danach also ein bisschen aufräumen. 
Tipp: Listen vorbereiten, welche nur Materiale beinhaltet soll. 
Da Aufbauten aus anderen Projekten referenziert werden auch Flächen, ist nun ein großes rotes X zu sehen im neuen Projekt. Um diese Verbindung zu lösen, Rechtsklick aufs X und auf „Remove missing Geo-References“ und im aufgehenden Feld auch „yes“ gehen.
