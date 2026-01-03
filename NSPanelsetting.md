# NSPanel Settings  
  
in diesem Tab wird das Panel initialisiert. Das bedeutet das alle wichtigen Daten für die Verbindung mit dem Adapter hier zum Panel übertragen werden und im Panel alle Einstellungen vorgenommen werden. Durch den Benutzer üssen keine Weitern Einstellungen am Panel durchgeführt werden. Es müssen nur die Felder ausgefüllt weerden.  

- die IP-Adresse, nach Möglichkeit eine feste IP im Router einstellen  
- einen Namen für das Panel vergeben (einmalig im Adapter)  
- den Mqtt-Topic unter dem das Panel lauscht  
- den Panel-Typ [EU, US-P, US-L]  
- Zeitzone auswählen  

zum Schluss auf den Button `NSPanel-Initialisierung` klicken.  
Es werden die MQTT-Daten und Tasmota-Einstellungen an das Panel gesendet und damit alle Einstellungen richtig gesetzt. Desweiteren wird der Berry-Treiber installiert, sowie die NSPanel Firmware installiert (ca. 10 Minuten).  
Nach der Initialisierung wird das Panel in die Liste automatisch eingetragen.  
  
> [!Note]  
> Sollte das Panel einmal neu angemeldet werden am Adapter, muss es vorher aus der Liste gelöscht werden.  
    
<img alt= "Panel Settings" src="Pictures/nspanelSettings/Nspanelsettings.png" width="100%" height="100%"/>    