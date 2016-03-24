### Wie kann ich ein bestehendes Device nutzen/verändern? ###
Ein Device wird durch eine XML Datei im Verzeichnis **xml** definiert.
Die Struktur ist im Detail vom Device selbst abhängig.  
Jede XML Datei muss ein **Device** Objekt beinhalten, welches zwangsweise ein
Attribut **Type** besitzt um das verwendete Device zu bestimmen.
Jedes weitere Attribut und darin enthaltene Unterknoten sind Device spezifisch.

***

### Wie kann ich einen Filter erstellen/verändern? ###
Filter werden unter **Tools -> Logging Monitor** [de]aktiviert und bearbeitet.
[[https://github.com/GFEeV/SUNHand/blob/master/docs/filter_overview.png|alt=filter_overview]]
[[https://github.com/GFEeV/SUNHand/blob/master/docs/filter_overview_2.png|alt=filter_overview_2]]
- Der **Name** bestimmt den Filternamen
- **Active** gibt den Aktivstatus an
- **Overwrite** gibt an ob die Datei überschrieben werden soll
- **Linebreak** gibt an ob nach jeder Nachricht ein automatischer Linebreak eingefügt werden soll.
- Das **Format** gibt die Ausgabestruktur an, in welche die Daten umgewandelt werden.  
  Hierbei existieren folgende Sonderbezeichner: [[siehe Postman|Postman]]
  - **{message}** Übertragene Nachricht
  - **{sender}** Sender der Nachricht
  - **{receiver}** Empfänger der Nachricht
  - **{line}** Zeilennummer der Exportdatei
- Der **Header** wird einmalig an den Anfang der Export Datei geschrieben, soweit angegeben.
- **Output File** gibt den Namen der Exportdatei an
- ein **Trigger** entscheidet ob ein Filter behandelt werden muss
  Er besteht aus einem **Target** (sender, receiver, message}
  und einem **Pattern** (regex)
- **Preprocess** verändert die abgefangenen Daten bevor sie gespeichert werden.
  Die Action bezeichnet vorgefertigte Methoden zur Vorverarbeitung.
  Die Parameter sind abhängig von der Action:
  - **Unhexlify** Verwandelt Hex Werte in ein Binär Format
  - **Decode** wandelt Binäre werte in UTF-8 um
  - **Encode** wandelt UTF-8 in Binär um
  - **JSON** Verwandelt eine JSON Nachricht in das im Parameter angegebene Format
