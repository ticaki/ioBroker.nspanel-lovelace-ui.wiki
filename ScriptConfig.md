# Erläuterungen zum Konfig - Script für den Adapter

Es gibt in dem Script drei Bereiche:  
- [Seiten-Konfiguration](#seiten-konfiguration)
```typescript
        /***********************************************************************
         **                                                                   **
         **                       Page Configuration                          **
         **                                                                   **
         ***********************************************************************/
```  
  
- [Screensaver-Konfiguration](#screensaver)
``` typescript
        /***********************************************************************
         **                                                                   **
         **                    Screensaver Configuration                      **
         **                                                                   **
         ***********************************************************************/
```
  
- Codebereich  
Änderungen im Codebereich sind vom User nicht nötig. Sollten für das Script Updates zur Verfügung stehen, können diese über die [Maintain Seite](Maintain) des Admin eingespielt werden.
```typescript
    /**
     ********************************************************************************
     ********************************************************************************
     ********************************************************************************
     ********************************************************************************
     ********************************************************************************
     ********************************************************************************
     ********************************************************************************
     *  END STOP END STOP END - No more configuration - END STOP END STOP END       *
     ********************************************************************************
     *  For a update copy and paste the code below from orginal file.               *
     * ******************************************************************************
     ********************************************************************************
     ********************************************************************************
     ********************************************************************************
     ********************************************************************************
     ********************************************************************************
     ********************************************************************************
     */
```  

## Seiten-Konfiguration   
  
Die Konfiguration der Seiten gleich fast der wie im Panel-Script. Es gibt ein paar wichtige Punkte die sich von dem Panel_Script unterscheiden.  
- Jede Seite braucht die Eigenschaft `uniqueName` -> Das ist ein eindeutiger Name für die Seite.   
- Die Hauptseite muß als `uniqueName` **main** haben  
- `next`, `prev`, `home`, `parent` müssen Strings sein, die auf einen der `uniqueName` verweist.
- Seiten die in `pages` eingetragen werden, werden im Kreis miteinander verlinkt, alle anderen Seiten die verwendet werden sollen müssen in `subPages` aufgeführt sein. 
- Die erste Zeile hat sich auch etwas geändert. Aus `let main: Pagetype ={` wird `const main: ScriptConfig.PageGrid = {` Die Page hinter `ScriptConfig` gleicht dem type `cardxxx`. Hier im Beispiel PageGrid = cardGrid.  
- `button1` und `button2` ***haben eine neue Konfiguration*** mehr dazu [hier](#hardwarebutton-config)


Hier ein Beispiel für eine Hauptseite   
```typescript
const main: ScriptConfig.PageGrid = {
    type: 'cardGrid',
    uniqueName: 'main',
    heading: 'Wohnzimmer',
    useColor: true,
    items: [
        // hier kommen die PageItems rein
    ]
};
```
  
Hier eine Subpage  
```typescript
   const lichttest: ScriptConfig.PageEntities = {
        type: 'cardEntities',
        heading: 'Lichttest',
        uniqueName: 'lichttest',
        home: 'main',
        prev: 'gate',
        useColor: true,
        items: [
            // hier kommen die PageItems rein
        ]
    };
```  
Dann gibt es noch die Standard Seiten PageQR, PageChart, PagePower und PageAlarm. Sie haben eine einfache Config, da sie in der WebUI des Adapter konfiguriert werden. Der `uniqueName` muss dabei dem in der Adapter-config entsprechen. Bei der PageChart muss zum `uniqueName` auch der card`type` passen.  Mehr zu diesen Thema in den [speziellen Wiki Seiten.](Pages)
```typescript
    const wlandaten: ScriptConfig.PageQR = {
        uniqueName: 'wlandaten',
        type: 'cardQR'
    };

    const stromChart: ScriptConfig.PageChart = {
        uniqueName: 'strom',
        type: 'cardChart' // Balkenchart
    };

    const temperatur: ScriptConfig.PageChart = {
        uniqueName: 'temperatur',
        type: 'cardLChart' // Linienchart
    };

    const powerGrid: ScriptConfig.PagePower ={
        uniqueName: 'powerpage',
        type: 'cardPower'
    };
```  

## PageItems    
Die PageItems gleichen die vom Script, wobei der Adapter vieles aus den Objekten Channel und State auslesen kann. Deshalb reicht beim Adapter nur der Parameter `id` aus, um das pageItem zu erstellen. Vorausgesetzt der Channel und die States darunter sind richtig eingestellt, was die Rollen betrifft bzw. min/max oder der Type (number/string/usw.).  
Für ein pageItem, was als Navigation genutzt werden soll, muss zusätzlich die Parameter `navigate: true` sowie `targetPage: 'uniqueName der Seite wohin gesprungen wird'` angegeben werden.  
  
```typescript
        { id: 'alias.0.NSPanel.1.usr.Fenster.Obergeschoss.Wohnzimmer.room'},
        
        { navigate: true, icon:'home', name:'Haus', targetPage: 'MenuGrid'},
```

Wenn alles eingestellt ist, Skript starten und auf die Rückmeldung warten, das Skript beendet sich selbst.

Dabei bedeutet die Phrase: `not implemented yet!` das wir es noch nicht eingebaut haben und `not supported` das wir das auch nicht werden ;)

## Hardwarebutton Config  
Es gibt vier Modis für die Button. 
- page -> navigiert zu einer Seite
- switch -> toggelt einen Datenpunkt zwischen true/false
- button -> setzt ein Button-Datenpunkt kurz auf true
- null -> Button ohne Funktion

Hier Beispiele mit dem linken Button, der rechte Button heißt `buttonRight`.  

```typescript
    buttonLeft: {
    mode: 'page',
    page: 'main' // uniqueName der Seite als String 
    }

    buttonLeft: {
    mode: 'switch',
    state: 'alias.0.Licht.switch' // Datenpunkt vom Type boolean z.B. ein Schalter 
    }

    buttonLeft: {
    mode: 'button',
    state: 'alias.0.Rollo.up' // Datenpunkt vom Type boolean und Rolle Button z.B. ein Taster vom Rollo  
    }

    buttonLeft: null
```  
---
## Screensaver  
  
Beim Screensaver lassen sich mehere Layouts auswählen. Diese werden über die Serviceseiten aktiviert. Im Script, was vom Adapter automatisch angelegt wird, sind schon diverse Einträge für alle Layouts hinterlegt. Diese müssen nur etwas angepasst werden, gleichen aber im Großen und Ganzem dem Script. Weitere Details zum Screensaver in einem [eigenen Kapitel.](Screensaver) 

---

## Templates  
  
Templates sind ein Feature vom Adapter was die Config der Seiten oder pageItems vereinfachen soll. Dieses Feture steckt noch in den Kinderschuhen, wobei es schon kleine Erfolge gibt. Welche Templates es gibt seht ihr [hier](Developer-Templates). Im Laufe der Adapterentwicklung können diese aber nicht mehr funktionieren und müssen angepasst werden.  
  
---
  
**AB HIER NUR ABLAGE damit verloren geht :)**  
  

- Farbthemen hingefügt - werden immer weiter auf die Items verteilt - findet man im Admin 2. Seite unter der Tabelle
- Scrollarten auswählbar gemacht im Skript scrollPresentation: 'classic' das ist default, das scrollen greift auf die Navigationsicons zu.  
- scrollPresentation: 'arrow' das fügt ein pageitem mit der Pfeiloptik hinzu und man kann im Kreis blättern. Ist eine Eigenschaft von Page.  

Der Adapter reagiert in **0_userdata.0** und **alias.0** auf jede Änderung (`ack=true` oder `ack=false`) eines abonnierten Datenpunktes. Ansonsten gilt nachfolgendes:
- Auserhalb vom Adapter namespace(`nspanel-lovelace-ui.0`) reagiert dieser Adapter auf `ack=true` und setzt Datenpunkte mit `ack=false`
- Innerhalb des Adapter namespace reagiert dieser Adapter auf `ack=false` und setzt Datenpunkte mit `ack=true`

Beim Farbscalieren `colorScale` gibt es diese unteren Zusatzoptionen
```typescript
/**
* The color mix mode. Default is 'mixed'.
* ‘mixed’: the target colour is achieved by scaling between the two RGB colours.
* 'cie': the target colour is achieved by mixing according to the CIE colour table. 
* 'hue': the target colour is calculated by scaling via colour, saturation and brightness.
*/
mode?: 'mixed' | 'hue' | 'cie';
/**
* The logarithm scaling to max, min or leave undefined for linear scaling.
*/
log10?: 'max' | 'min';
```

---