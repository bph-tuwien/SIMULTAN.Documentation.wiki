# Definition Baumkuchen
Der Baumkuchen ist **der typische Lastgang eines Objekts aufgeschlüsselt nach vordefinierten Verbrauchskategorien**. Üblicherweise zeigt der Baumkuchen den Lastgang der **elektrischen Leistung** des Objekts. Theoretisch könnte er auch für thermische Leistung (Wärme- oder Kälteverbräuche) erstellt werden, dann sollte er jedoch als "Wärme-Baumkuchen" oder "Kälte-Baumkuchen" bezeichnet werden.

Ist der Lastgang des Objekts für jeden Tag während des Jahres ungefähr gleich (d.h. keine Abhängigkeit von Wetter, Jahreszeiten oder anderen Gegebenheiten), so genügt es, den Baumkuchen für einen einzigen Tag zu analysieren/darzustellen.

Ist der Baumkuchen z.B. abhängig von der Jahreszeit, so muss er für jede der betreffenden Jahreszeiten separat dargestellt werden - also einer für den Sommerfall, einer für den Winterfall und einer für die Übergangszeit.

Das **Maximum des betrachteten typischen Tages** ergibt die sogenannte **"Basisanschlussleistung"**, also die **maximale Leistung, die bei gewöhnlichem Betrieb üblicherweise nicht** (nennenswert) **überschritten** wird.

[[https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/Baumkuchen/Basisanschlussleistung.png]]

Die Basisanschlussleistung **zeigt nicht die Summe** der Tagesmaxima der Leistungen jeder Kategorie. Sie zeigt nur wie sich die während einem typischen Tag auftretende Leistungsspitze **ungefähr** zusammensetzt.

Naturgemäß ist die Basisanschlussleistung immer geringer als die tatsächliche Anschlussleistung. Die Differenz zwischen beiden Leistungen wird als **"Option"** bezeichnet.

# Baumkuchen-Kategorien
Gemeinsam mit dem Flughafen Wien wurden im Herbst 2017 folgende Kategorien für den Baumkuchen festgelegt (zugrunde liegendes Excel siehe [[hier|https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/Baumkuchen/190206_Übersicht_Kategorien.xlsx]])

[[https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/Baumkuchen/Kategorien.png]]

Optimalerweise wird ein Verbraucher nicht nur einer Hauptkategorie, sondern auch einer Subkategorie zugeordnet. Falls das nicht möglich ist (z.B. weil der Verbraucher sich aus Verbrauchern mehrerer Subkategorien zusammensetzt), so sollte er einer Hauptkategorie zugeordnet werden und als Subkategorie wird die zur jeweiligen Hauptkategorie passende Subkategorie mit dem niedrigsten Code ausgewählt. Z.B. im Falle der Beleuchtung (Hauptkategorie "B") wäre das der Subkategorie-Code "30".
Lässt sich ein Verbraucher nicht auf die einzelnen Hauptkategorien aufschlüsseln, so sollte er der Hauptkategorie "X" und Subkategorie "140" zugeordnet werden.

# Baumkuchen im Idealfall
Das Ziel ist es, dass sich der Baumkuchen in SIMULTAN aus den Parametern der einzelnen Komponenten errechnet.
Hierfür wird eine Komponente für jede Verbrauchs(haupt)kategorie, in der die Komponente Energie verbraucht (üblicherweise ist dies nur eine Kategorie), um eine Subkomponente ergänzt, in der die Lastprofile dieser Hauptkategorie für diese Komponente gesammelt werden. Die Lastprofile werden als Parameter angelegt.

[[https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/Baumkuchen/Idealfall1.png]]

Schlussendlich wird eine eigene Komponente "Baumkuchen" erstellt, die alle in einem Projekt/einem Objekt/einem Teil vorhandenen Lastprofile je Kategorie summiert.

[[https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN-Documentation/-/raw/master/images/Baumkuchen/Idealfall2.png]]

# Berechnung des Baumkuchens aus flächenspezifischen Leistungsangaben
