# PageTrash  
  
<img alt='panel-Ansicht-4' src='Pictures/pageTrash/panel-ansicht-4.png' width="40%"><img alt='panel-Ansicht-6' src='Pictures/pageTrash/panel-ansicht-6.png' width="40%">  
  
Die PageTrash ersetzt das [externe Script](https://github.com/tt-tom17/MyScripts/blob/main/Sonoff_NSPanel/Abfall_to%20NSPanel.ts) von tt-tom(tt-tom17) und die Seiten-Konfiguration im Script als cardEntities bzw. cardSchedule.  
in der Konfiguration kann die Termindatei (ics-Format) vom Entsorger direkt in den Adapter geladen bzw. auch weiterhin der Datenpunkt **table** vom iCal-Adapter geutzt werden.  
  
<img alt='pageConfigiCal' src='Pictures/pageTrash/config_ical.png' width="45%">
<img alt='pageConfig' src='Pictures/pageTrash/config.png' width="45%">  

### Beschreibung der Felder 
#### Überschrift  
=> sollte klar sein ;)  
  
#### Layout  
=> bestimmt wieviele Termine eingelesen werden und welche Card dafür genutzt wird. siehe oben  
  
#### Importtype  
=> hier wird entschieden, ob der Datenpunkt vom iCal - Adapter geutzt wird oder die .ics-Datei direkt gelesen werden soll  

#### JSON State - Button "..."  
=> Über den Button wird der Datenpunkt vom iCal-Adapter ausgewählt, der die Abfalltermine enthält. z.B. ical.0.data.table  
es kann auch der Datenpunkt direkt eingetragen werden.  

#### .ics-Datei inkl. Pfad  
=> wenn die Datei schon auf dem ioBroker liegt, muss hier der direkte Pfad angegeben werden  
  
#### Button "Datei hochladen"  
=> mit klick auf den Button öffnet sich ein Fenster zur Auswahl der .ics-Datei. nahc dem Hochladen wird der Pfad automatisch in das Textfeld eingetragen.  

#### Farbfeld  
=> Auswahl der Iconfarbe   

#### Abfallart  
=> hier den Suchtext eingeben für die Abfallart. Kleines Beispiel: in den Daten vom iCal-Adapter gibt es einen Wert **event** der die Abfallart enthält.  
```json
{"date":"03.02.2026  ","event":"Ort - Straße - Papier",
"_class":"ical_Abfall ","_date":"2026-02-02T23:00:00.000Z",
"_end":"2026-02-03T23:00:00.000Z", ...
}
````
Um dieses Event zu finden muss als Suchtext **Papier** eingetragen werden. Beachtet das bei der Suche die Groß/Kleinschreibung beachtet wird.  
  
#### eigene Bezeichnung  
=> hier kann ein eigner Text eingetragen werden der angezeigt werden soll. z.B. Papiertonne an statt Papier. 