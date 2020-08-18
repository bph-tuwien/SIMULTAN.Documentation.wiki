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
* Wandaufbau (Komponente)
* * Schicht 1 (Komponente)
* * * Dicke (Parameter)
* * * Rohdichte (Parameter)
* * * Wärmeleitzahl (Parameter)
* * * Ect.
* * Schicht 2 (Komponente)
* * * Dicke (Parameter)
* * * Rohdichte (Parameter)
* * * Wärmeleitzahl (Parameter)
* * * Ect.
* * Schicht 3…ect (Komponente)
* Wandaufbau (Komponente)
* * Schicht 1 (Komponente)
* * * Dicke (Parameter)
* * * Rohdichte (Parameter)
* * * Wärmeleitzahl (Parameter)
* * * Ect.
* * Schicht 2 (Komponente)
* * * Dicke (Parameter)
* * * Rohdichte (Parameter)
* * * Wärmeleitzahl (Parameter)
* * * Ect.
* * Schicht 3…ect (Komponente)
...

rechts im Property Editor werden Einstellungen für diese Komponente bearbeiten
- Name, Funktion (Slot) der Komponente 
- Bezug zur Geometrie (Geometry Relation) (flächenbezogen, volumenbezogen, begrenzend, etc.)