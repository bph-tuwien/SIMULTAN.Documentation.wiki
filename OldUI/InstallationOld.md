# Installation und Einrichtung von Simultan

Das Programm wird derzeit als Zip-Archiv ausgeliefert.

## Simultan starten

Die Installationsdatei ***.zip** sollte in einen Folder auf der lokalen Maschine entpackt werden, wo der Benutzer Lese- und Schreibrechte hat. Nach dem Entpacken sieht die Datenstruktur folgendermaßen aus:
* ![#c0c0c0](https://placehold.it/15/c0c0c0/000000?text=+) `ComponentBuilder`
  * ![#a0a0a0](https://placehold.it/15/a0a0a0/000000?text=+) `bin`
    * ![#909090](https://placehold.it/15/909090/000000?text=+) `Release`
      * ![#606060](https://placehold.it/15/606060/000000?text=+) `de`
      * ![#606060](https://placehold.it/15/606060/000000?text=+) `lib`
      * ![#606060](https://placehold.it/15/606060/000000?text=+) `plugins`
      * ![#000000](https://placehold.it/15/000000/000000?text=+) **`ComponentBuilder.exe`**
      * ...

Um Simultan zu starten führen Sie die Datei **ComponentBuilder.exe** aus. Eventuell muss in den Einstellungen Ihres Viren-Schutz-Programms **ComponentBuilder.exe** als vertrauenswürdig eingestellt werden.

Nach dem Ausführen der ***.exe** sollte das Programm starten und die Benutzerrollen-Auswahl angezeigt werden:

[[https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/Installation/Installation_01.png]]

Im Fenster wird eine Warnung über ein nicht vorhandenes GIT-Repository angezeigt. Dies deutet darauf hin, dass noch keine Einrichtungen für Team-Arbeit durchgeführt worden sind, und hat keinen Einfluss auf die eigenständige Arbeit auf der lokalen Maschine. In diesem Fenster kann die Benutzerrolle im Projekt frei gewählt werden. Bei noch unerfahrenen Benutzern wird empfohlen, sich als **Administrator** (oben links) anzumelden.

## Konfiguration

**Bei Windows 7 Nutzern:** 

Unter Windows 7 gibt es unter Umständen bei der Synchronisierung über GIT ein Problem, welches mit Hilfe der folgenden Anleitung behoben werden kann: 
[[https://support.microsoft.com/en-us/help/3140245/update-to-enable-tls-1-1-and-tls-1-2-as-default-secure-protocols-in-wi]]

Falls mache Buchstaben nicht angezeigt werden, fehlt eine Schriftart, das über die TU ownCloud heruntergeladen werden kann:

[[https://owncloud.tuwien.ac.at/index.php/s/nqnPNmmj93fR1iU/download?path=%2F&files=segoeuib.zip]]

## Erste Schritte

Um mit Komponenten arbeiten zu können werden Kennfelder benötigt, die mehrere Werte gebündelt aufbewahren. Einfache tabellarische Werte können aus einer bestehenden **Excel Tabelle** importiert werden:

[[https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/Installation/Installation_02.png]]

Als Testdatei können die folgenden [Wetterdaten](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/Installation/Tabelle_8760x10.xlsx) genutzt werden, die aus der TU ownCloud unter folgendem Link heruntergeladen werden können:

[[https://owncloud.tuwien.ac.at/index.php/s/3iocK1T7ncl0XmJ/download?path=%2FInstallation&files=Tabelle_8760x10.xlsx]]

Falls der Import korrekt funktioniert hat, sollte die Tabelle in der Liste der Kennfelder erscheinen:

[[https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/Installation/Installation_03.png]]

Sollte stattdessen eine Fehlermeldung kommen, ist es notwendig die **Microsoft Access Database** über die TU ownCloud herunterzuladen und zu installieren:

[[https://owncloud.tuwien.ac.at/index.php/s/nqnPNmmj93fR1iU/download?path=%2F&files=AccessDatabaseEngine_X64.zip]]
