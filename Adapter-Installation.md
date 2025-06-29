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

## Maintain  

<img alt= "Panel Schritt 4" src="Pictures/Installation/Installation_Panels_4.png" width="100%" height="100%"/>  

In der Seite `Maintain` das Panel auswählen und über den Button `Script` die aktuelle Version des Konfig-Scriptes anlegen. Es wird im JavaScript-Adapter in einem Ordner mit dem Namen der Adapter Instanz gespeichert. Der Dateiname gleicht dem Panelnamen.  

<img alt= "Panel Schritt 5" src="Pictures/Installation/Installation_Panels_5.png" width="50%" height="100%"/>

- das Konfig-Script 

[Beispiel Konfigurationsskript](https://github.com/ticaki/ioBroker.nspanel-lovelace-ui/blob/main/script/example_sendTo_script_iobroker.ts)
  
Weitere Erläuterungen zu diesem Script erhaltet ihr hier. [**Konfiguratiosscript** Einleitung](ScriptConfig)  

Bei Fragen fragen - Discord, Frum, hier, Telegram, Teams alles vorhanden :)


[Alias Tabelle](https://github.com/ticaki/ioBroker.nspanel-lovelace-ui/blob/main/ALIAS.md)  
