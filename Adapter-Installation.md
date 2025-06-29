## Grundeinstellung (MQTT)
- Im Tab General muss der MQTT eingestellen und die Pin für die Serviceseiten vergeben werden  

  - Bei der Nutzung des internen MQTT Server, ist es möglich, über den Button die Daten automatisch ausfüllen zu lassen. Diese Funktion sucht auch einen freien Port, damit es nicht zu Problemen  mit anderen Adapter kommt. (z.B. Shelly, Sonoff) 
  <img alt= "Startbild" src="Pictures/Installation/Installation_Start.png" width="100%" height="100%"/>
  - nach dem Speichern kann auf der Seite `Panel Einstellungen` die MQTT-Daten an das Panel gesendet werden 
  und damit werden die Tasmota-Einstellungen richtig gesetzt.  

## Panel Einstellungen  
  
  <img alt= "Panel Schritt 1" src="Pictures/Installation/Installation_Panels_1.png" width="100%" height="100%"/>  
  
- die IP-Adresse, nach Möglichkeit eine feste IP im Router einstellen  
- einen Namen für das Panel vergeben  
- den Mqtt-Topic unter dem das Panel lauscht  
- den Panel-Typ [EU, US-P, US-L]  
- Zeitzone auswählen  

zum Schluss auf den Button "NSPanel-Initialisierung" klicken  
  
Nach der Initialisierung wird das Panel in der Liste automatisch eingetragen  

<img alt= "Panel Schritt 21" src="Pictures/Installation/Installation_Panels_2.png" width="100%" height="100%"/>  
  
mit den Tasmota-Tools kann der Berry Treiber und die TFT-Firmware installiert werden. Dazu wird die IP/ Panel im Feld `IP des Panel` ausgewäht. Zusätlich besteht die Möglichkeit Tasmota neu zu starten und in die WebUI von Tasmota zu springen. (neues Fenster / Popup) 
<img alt= "Panel Schritt 3" src="Pictures/Installation/Installation_Panels_3.png" width="100%" height="100%"/>
Speichern und schliessen

Nächster Schritt:  
<img alt= "Panel Schritt 4" src="Pictures/Installation/Installation_Panels_4.png" width="100%" height="100%"/>
In der Seite Maintain das Panel auswählen und über den Button `Script` die aktuelle Version des Konfig-Scriptes anlegen. Es wird im JavaScript-Adapter in einem Ordner mit dem Namen der Adapter Instanz gespeichert. Der Dateiname gleicht dem Panelnamen.  
<img alt= "Panel Schritt 5" src="Pictures/Installation/Installation_Panels_5.png" width="50%" height="100%"/>

- das Konfig-Script 

[Beispiel Konfigurationsskript](https://github.com/ticaki/ioBroker.nspanel-lovelace-ui/blob/main/script/example_sendTo_script_iobroker.ts)
- Anschauen und die Konfiguration aus einem vorhandenen aktuellen Nspanel-Skript hinein kopieren.  
**Alle Servicepages** aus dem alten Skript nicht übernehmen.
- Der Topic hier muß identisch sein mit einem der Topics aus dem Admin.
- Jede Seite braucht eine Eigenschaft `uniqueName`

z.B. 
```
const main: ScriptConfig.pageGrid = {
    'type': 'cardGrid',
    uniqueName:'main',
    'heading': 'Wohnzimmer',
    'useColor': true,
    'items': [
        { navigate: true, id: 'alias.0.NSPanel.1.usr.Temperatur.M.Wohnzimmer', targetPage: 'this_Thermostat',name: 'Wohnzimmer', onColor: MSRed, offColor: Blue, useValue: true, colorScale: {'val_min': -20, 'val_max': 40, 'val_best': 19} },
        { id: 'alias.0.NSPanel.1.usr.Fenster.Obergeschoss.Wohnzimmer.room', onColor: MSRed, offColor: MSGreen},
        //{ navigate: true, id: '', targetPage: 'Alexa_Schlafzimmer', onColor: White},
        { navigate: true, icon:'home', name:'Haus', targetPage: 'MenuGrid', onColor: White},
    ]};
```
- Die Hauptseite muß **main** heißen
- `next`, `prev`, `home`, `parent` müssen Strings sein die auf einen der `uniqueName` verweist.
- Seiten die in `pages` eingetragen werden, werden im Kreis miteinander verlinkt, alle anderen Seiten die verwendet werden sollen müssen in `subPages` aufgeführt sein
- `button1` und `button2` ***haben eine neue Konfiguration***
- `useValue` wird nicht verwendet.

Wenn alles eingestellt ist, Skript starten und auf die Rückmeldung warten, das Skript beendet sich selbst.

Dabei bedeutet die Phrase: `not implemented yet!` das wir es noch nicht eingebaut habe und `not supported` das wir das auch nicht werden :)

Bei Fragen fragen - Discord, Frum, hier, Telegram, Teams alles vorhanden :)


[Alias Tabelle](https://github.com/ticaki/ioBroker.nspanel-lovelace-ui/blob/main/ALIAS.md)  
