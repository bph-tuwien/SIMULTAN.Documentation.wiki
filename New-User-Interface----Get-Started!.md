### Download und Installation
Nach dem Download vom gezippten Ordner mit rechter Maustaste die Eigenschaften Ordner öffnen und bei "Zulassen, dass diese Datei Inhalte zusätzlich zu Dateieigenschaften indiziert werden" ein Hackerl setzen. 
Danach den Ordner extrahieren.
Nun kann im Ornder der Simultan Component Builder problemlos geöffnet werden.


### Start
Nach dem Start vom Simultan Component Builder (Component Manager) öffnet sich ein Fenster indem man entscheiden kann
-	ein neues Projekt zu starten 
-	oder ein bereits bestehendes Projekt zu öffnen


### Neues Projekt starten
Dazu auf den Headernavigationsbereich „File“ gehen und „New“ klicken. Nach der Benennung und Abspeichern eines neuen Files öffnet sich ein Fester um die Datei als Administrator zu sichern, um so zu jedem Zeitpunkt versichern zu können, dass ungewünschte Änderungen durch andere Personen erfolgen.

_VORSICHT!_
**_Das Passwort des Administrators kann nicht zurückgesetzt werden._** 
Somit ist sicherzustellen, dass der Benutzername und das Passwort entweder unvergesslich sind, oder an einem sicheren Ort gespeichert wird. Ansonsten ist das Projekt leider nicht mehr verfügbar.
Die anderen Benutzer (Architekt, Building Developer, Building, Contractor, Guest, Fire Safety, etc.) und deren Passwörter können vom Administrator zurückgesetzt werden.

 
### Bestehendes Projekt öffnen
Dazu auf den Headernavigationsbereich „File“ gehen und „Browse“ klicken, das gewünschte Projekt auswählen und starten. Es können nur bestehend Projekte geöffnet werden, welche als Simultan File gespeichert wurden. 
Das Umwandeln der alten User-Interface-Dateien wird vom Simultan-Team der TU Wien durchgeführt. Dafür sich bitte an jemanden vom Team wenden. 


### Anlegen neuer Benutzter/User
Hierfür gibt es im Headernavigationsbereich „General“ das Feld „User Management“. 
Mit einem Klick auf der rechten Maustaste „Add User“ können neue Benutzer hinzugefügt, Ihnen Rollen und Passwörter gegeben werden. 

_Benutzer und deren Rollen:_
Jedem Benutzer wird bewusst eine Rolle geben und somit Berechtigungen in diesem Projekt. Sie/er kann die Bereiche, welche sie/ihn betreffen editieren und nichts verändern was in den Zuständigkeitsbereich jemand anderes fällt. 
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

- unter „Optionen“ befinden sich weitere Einstellungen 
   * „Environment“ / Umgebung:
     -- Visual Color Theme / farbliches Layout der Software (Dark & Orchid, Dark & Orange, Light & Blue)
     -- Sprache: Englisch und Deutsch (Deutsch wurde noch nicht übersetzt, deswegen sind auch hier die  
        meisten Begriffe auf Englisch)
     -- Updates: bei dieser Option, kann man auf eine vorige Version umsteigen um zum Beispiel zu 
        schauen, ob durch ein Update ein Fehler verursacht wurde und in einer alten Version nicht 
        vorkommt
   * „Clear Settings“
     -- Clear Setting, Reset Layout und Clear Credentials: setzt alle vorigen Einstellung zurück. Ist zu 
        empfehlen, wenn man bereits am Gerät mit der alten Simultan Version gearbeitet hat



### Tools

### Components
_add Component_  neue Komponenten hinzufügen 
- in dem Property Editor rechts kann man all mögliche Einstellungen für diese Komponente bearbeiten
- Name, Funktion der Komponente (Element, Liste, Rechnung, Material, Geometrisches Objekt, Heizung, Lüftungsanlage, etc.)
- Bezug zur Geometrie (Geometry Relation) – flächenbezogen, volumenbezogen, begrenzend, etc. 



# Material erstellen
Um diesen Schritt zu erleichtern gibt es ein bereits vorhandenes Material welches man kopieren kann
drag an drop / ziehen und fallen lassen
--> linke Maustaste & „Strg“-Taste (KOPIEREN)
Oder man erstellt ein Material selbst neu
*  neue Komponente anlegen (im Headnavigationsfeld „Components“ und dann „Add Component“ 
--> danach wie oben beschrieben im Property Editor (Einstellungen der Eigenschaften) bearbeiten

 wichtige Einstellungen zum neuen Material
*  da ein Material auch Parameter wie Dichte, Leitfähigkeit hat müssen diese hier angelegt werden um diesen Schritt für die Benutzer zu erleichtern  gibt es bereits ein vorhandenes Material daraus kopiert man die Parameter in das neu angelegte Material 
* Kopieren von Komponenten: „Strg“ + linke Maustaste  drag and drop
*  Man kann nun entweder direkt Links in der Liste alle Parameter umändern für das Material oder Rechts im Property Editor  


# Schicht erstellen

# Wandaufbau erstellen

# Rechnung erstellen 

# Wandaufbauten/Räume im GeometryViewer Flächen/Volumen zuweisen 
