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

## Einleitung

Templates bieten eine einfache Möglichkeit, häufig verwendete Anzeige- und Steuerungselemente in **PageItems** zu integrieren. 
Ein Template wird als Objekt im `items`-Array einer Seite eingebunden und stellt automatisch die passende Visualisierung und Logik bereit.

## Verwendung

Ein Template wird über das Attribut `native.template` definiert. 
Über `dpInit` wird die Datenpunkt-ID angegeben, an die das Template gebunden ist.

Beispiel für eine Uhr (digitale Anzeige):

```ts
{ native: { template: 'text.clock', dpInit: '' } },
```

Beispiel für Batterieanzeige (niedriger Batteriestand, mit `indicator.lowbat`-Role):

```ts
{ native: { template: 'text.battery.low', dpInit: 'hm-rpc.1.0000DYXSDSDEF71111B7.0.LOW_BAT' } },
```

### Navigationserweiterung

Alle Templates unterstützen zusätzlich die Attribute `navigate` und `targetpage`. Damit kann beim Auslösen eine andere Seite geöffnet werden.  
Falls notwendig, muss `type: 'button'` ergänzt werden.

```ts
{
  navigate: true,
  targetpage: 'zielseite',
  native: { template: 'text.battery.low', dpInit: '', type: 'button' },
},
```

## Beispiele

### Grid mit Template

Templates können in **cardGrid**-Seiten genutzt werden:

```ts
const subgrid1: PageType = {
  uniqueName: 'media2',
  heading: 'Grid 1',
  items: [
    { native: { template: 'text.battery.low', dpInit: '0_userdata.0' } },
  ],
  type: 'cardGrid',
  home: 'hidden',
  parent: 'cardGrid1',
  hiddenByTrigger: false,
};
```

### Einschränkungen

- Templates stehen in `cardMedia`-Seiten **nicht** zur Verfügung.  
  Benutzerdefinierte PageItems können jedoch weiterhin genutzt werden.  
  Bei `cardMedia` ist der Suchpfad für Datenpunkte fest vorgegeben und nicht veränderbar.

- Bei Rollen muss die Schreibweise **exakt** stimmen (z. B. `indicator.lowbat`).

## Verfügbare Templates

Die folgende Übersicht zeigt gängige Templates und ihre Einsatzbereiche:

| Template                  | Beschreibung                         |
|----------------------------|-------------------------------------|
| `text.clock`              | Digitale Uhr                        |
| `text.battery.low`        | Batterieanzeige (niedrig)            |
| `text.battery`            | Batterieanzeige allgemein            |
| `text.window.isOpen`      | Fenster offen                       |
| `text.window.isClose`     | Fenster geschlossen                 |
| `text.temperature`        | Temperaturanzeige                   |
| `text.door.isOpen`        | Tür offen                           |
| `text.gate.isOpen`        | Tor offen                           |
| `text.motion`             | Bewegungserkennung                  |
| `text.info`               | Infotext                            |
| `text.warning`            | Warnanzeige                         |
| `text.wlan`               | WLAN-Status                         |
| `text.shutter.navigation` | Rollladensteuerung (Navigation)      |
| `text.lock`               | Schlosszustand                      |
| `text.isOnline`           | Online-/Offline-Status              |

Zusätzlich existieren Templates für spezielle **Anwendungsfälle** (z. B. `text.sainlogic.windarrow`, `text.custom.windarrow`, `text.hmip.windcombo`).

Es gibt noch weitere Templates, die je nach **Anwendungsfall** genutzt werden können.  
Die Benennung orientiert sich am vorgesehenen Einsatzgebiet (z. B. `button`, `light`, `shutter`).  

Eine vollständige Übersicht kann bei Bedarf bereitgestellt werden.

## Erweiterte Anpassungen (für Experten)

Templates können vollständig angepasst werden – etwa Farbe, Icon oder auch die zugehörigen Datenpunkte.  
Dies sollte jedoch **nur von erfahrenen Anwendern** und nach Rücksprache erfolgen, da solche Änderungen leicht zu Fehlern führen können.  

Ein Beispiel: Änderung der Farbe der Uhr (`text.clock`) :

```ts
// Beispiel 1: Feste Farbe (const)
native: {
    template: 'text.clock',
    dpInit: '',
    data: {
        icon: {
            true: {
                color: { type: 'const', constVal: Red },
            },
        },
    },
},
```

```ts
// Beispiel 2: Dynamische Farbe aus einem State (RGB JSON-String)
native: {
    template: 'text.battery.low',
    dpInit: 'hm-rpc.1.Battery-Device.0.LOW_BAT',
    data: {
        icon: {
            true: {
                color: { type: 'state', dp: '0_userdata.0.visuals.batteryColorRGB' },
            },
        },
    },
},
```

```ts
// Beispiel 3: Dynamische Farbe per Trigger (RGB JSON-String)
native: {
    template: 'text.battery.low',
    dpInit: 'hm-rpc.1.Battery-Device.0.LOW_BAT',
    data: {
        icon: {
            true: {
                color: { type: 'triggered', dp: '0_userdata.0.visuals.triggeredBatteryColor' },
            },
        },
    },
},
```

## Wichtige Hinweise zum Schluss

1. Für den Block `native` existieren **keine Typdefinitionen** im Konfigurationsskript.  
   Der Grund: Hier wird direkt die adapterinterne Konfiguration berührt, die aufwendig ist und sich teilweise noch ändern kann.  

2. Alle beschriebenen Möglichkeiten funktionieren grundsätzlich.  
   Es kann jedoch vorkommen, dass bestimmte Optionen noch nicht im Konfigurationsskript eingebaut sind.  
   Das Hinzufügen ist meist in wenigen Minuten erledigt – bitte einfach Bescheid sagen, wenn etwas fehlt oder nicht wie erwartet funktioniert.

  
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