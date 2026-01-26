# PageTrash  
  
<img alt='pageConfig' src='Pictures/pageTrash/panel-ansicht.png' width="40%">  
  
Die PageTrash ersetzt das externe Script von tt-tom und die Seiten-Konfiguration im Script als cardEntities bzw. cardSchedule.  
Genutzt wird hier weiterhin der Datenpunkt **table** vom iCal-Adapter.  
  
<img alt='pageConfig' src='Pictures/pageTrash/config.png' width="60%">  

### Beschreibung der Felder 
Überschrift  
=> sollte klar sein ;)  
  
JSON State  
=> Hier wird der Datenpunkt vom iCal-Adapter ausgewählt, der die Abfalltermine enthält. z.B. ical.0.data.table  
  
Farbfeld  
=> Auswahl der Iconfarbe   

Abfallart  
=> hier den Suchtext eingeben für die Abfallart. Kleines Beispiel: in den Daten vom iCal-Adapter gibt es einen Wert **event** der die Abfallart enthält.  
```json
{"date":"03.02.2026  ","event":"Ort - Straße - Papier",
"_class":"ical_Abfall ","_date":"2026-02-02T23:00:00.000Z",
"_end":"2026-02-03T23:00:00.000Z", ...
}
````
Um dieses Event zu finden muss als Suchtext **Papier** eingetragen werden. Beachtet das bei der Suche die Groß/Kleinschreibung beachtet wird.  
  
eigene Bezeichnung  
=> hier kann ein eigner Text eingetragen werden der angezeigt werden soll. z.B. Papiertonne an statt Papier. 