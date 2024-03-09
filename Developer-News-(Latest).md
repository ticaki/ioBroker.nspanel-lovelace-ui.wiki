# Content

[Latest Changes](#latest-changes)  
* [Bearbeiten von Übersetzungen](#bearbeiten-von-übersetzungen)
* [Einfügen des Servicemenüs](#einfügen-des-servicemenüs)
* [Zugriff auf Paneldatenpunkte](#zugriff-auf-paneldatenpunkte)
* [Anlegen von Popups](#anlegen-von-popups)
* [Konfiguration - Enums](#konfiguration---enums)
* [Platzhalter - dbInit](#platzhalter---dbinit)

---

# Latest Changes

## Bearbeiten von Übersetzungen
**09.03.2024**
Übersetzungen von Tokens in Worte muß für en hier https://github.com/ticaki/ioBroker.nspanel-lovelace-ui/blob/e72aa58d709fa21abe2428097da61ea4a693a447/admin/i18n/en/translations.json#L44 eingetragen werden. Links ist das Token (key) rechts die gemeinte Bedeutung. Das sollte für en und de von hand erfolgen damit keine dummen übersetzungfehler vom Skript erzeugt werden.


Im Admin gibts dazu eine neue Option die unbekannte Tokens jede Minute ins Log schreibt. Unbekannte Tokens sind alles was nicht in der Übersetzung steht aber durch die Übersetzungsfunktion läuft. Bitte keine Tokens eintragen die von euch als Beschreibung hinzugefügt sind und unter persönliche Optionen fällt.

## Einfügen des Servicemenüs
**07.03.2024**
Das Servicemenü wird mit folgender Methode in die Navigation integriert:
```typescript
            {
                name: 'pagename', 
                page: 'page',
                left: { single: '///service' }, // das ///service ist das ziel für die Navigation
                right: { single: 'einZiel', double: 'main' },
            },
```
- Es muß als linkes Ziel einmal ///service ausgewählt werden und oder als rechtes Ziel. Dann wird das Menü dort eingefügt.
- die erste Seite ist eine cardUnlock mit keiner Pin. Eine Pin dazu kann im Admin eingegeben werden


## Zugriff auf Paneldatenpunkte
**03.03.2024**
- Um Zugriff auf Datenpunkte unabhängig von der Adapterinstanze und Panel zu erhalten muß folgender Platzhalter verwendet werden. `${this.namespace}` dieser wird dann ausgelöst in z.B. `nspanel-lovelace-ui.0.panels.C0_49_EF_FA_4C_6C`

## Anlegen von Popups
**03.03.2024**

Gibts zwar schon ein paar Tage länger, aber um Fragen vor zu beugen eine kurze Erklärung wie das funktioniert.
- Popups werden ausschließlich über entity1 getriggert - alle anderen trigger werden überschrieben.
- Popups dürfen nicht in der Navigation enthalten sein.
- Zeilenumbrüche immer mit `\n` angeben, die werden automatisch um das `\r` ergänzt.
- Popups die sich überschneiden, sollten beim Schließen alle vorhergehenden Popups anzeigen und auf der Ursprungsseite landen.
- **Wichtig** eine Page ist ein Popup auch wenn das mehrfach aktiviert ist, überschreibt es sich nur selber und ein verlassen geht zur letzten anderen Seite.
- wie man ein Popup erstellt sieht man hier. Die uniqueID /// ist für internes vorgesehen, diese Popups sollen in const/notification.ts drin sein.

```typescript
const popupWelcome: PageBaseConfig = {
    card: 'popupNotify',
    dpInit: '',
    alwaysOn: 'none',
    uniqueID: '///WelcomePopup',
    config: {
        card: 'popupNotify',
        data: {
            entity1: { value: { type: 'triggered', dp: '0_userdata.0.example_state' } },
            headline: { type: 'const', constVal: 'welcomeHToken' },
            colorHeadline: { true: { color: { type: 'const', constVal: Color.Green } } },
            buttonLeft: { type: 'const', constVal: '' },
            colorButtonLeft: { true: { color: { type: 'const', constVal: Color.White } } },
            buttonRight: { type: 'const', constVal: '' },
            colorButtonRight: { true: { color: { type: 'const', constVal: Color.White } } },
            text: { type: 'const', constVal: 'welcomeTToken' }, // text: { type: 'const', constVal: 'Text Test ${pl}' },
            colorText: { true: { color: { type: 'const', constVal: Color.White } } },
            timeout: { type: 'const', constVal: 3 },
            // {placeholder: {text: '' oder dp: ''}} im Text muss dann ${dieserKeyStehtImText} stehen
            // optionalValue: { type: 'const', constVal: { dieserKeyStehtImText: { text: 'das ist ein placeholder' } } },
            //setValue1: { type: 'const', constVal: true }, // alleine ist es ein switch
            //setValue2: { type: 'const', constVal: true }, // mit setValue2 wird 1, bei yes und 2 bei no auf true gesetzt
            closingBehaviour: { type: 'const', constVal: 'both' }, // 'both' | 'yes' | 'no' | 'none'
        },
    },
    pageItems: [],
    items: undefined,
};
```

## Konfiguration - Enums
**02.03.2024**

- Enums für Page und PageItems hinzugefügt `optional`: `string` oder `string[]`
- `enum.rooms` und `enum.functions` verfügbar die Strings müssen auch so anfangen.
- sind nicht in templates verfügbar - macht auch keinen Sinn - vielleicht für `functions` dann müssten wir aber erst definieren welche Funktion was bewirkt.

```typescript
        {
            enums: 'enum.rooms.kitchen' /* oder ['enum.rooms.kitchen'],
            template: 'text.battery.bydhvs',
        },
```


## Platzhalter - dbInit
**02.03.2024**

- dbInit ist in Templates verfügbar überall optional
- Platzhalter für dbInit hinzugefügt.
- dpInit muß immer ein `string` sein, regexp wird aus diesem String gebaut.
- device hinzugefügt `string`
- #°^°# // das ist ein plazhalter der mit device aufgefüllt wird. Wenn dpInit eine regex sein soll, muß die natürlich als String angelegt werden und das device muss dann für einen regexp escaped werden.

Beispiel:
```typescript
        {
            device: '0',
            template: 'text.battery.bydhvs',
        },
```
Auschnitt aus dem Template:
```typescript
    'text.battery.bydhvs': {
        /**
         * entity1 enthält den Füllstand
         * entity2 ebenfalls
         * entity3 ist true für laden und false für entladen. default ist false entity3 wird nicht automatisch gefunden
         */
        template: 'text.battery',
        role: 'battery',
        adapter: 'bydhvs',
        type: 'text',
        dpInit: '/bydhvs\\.#°^°#\\./',

        data: {
```

Da alle regexp darunter mit dem dpInit nur auf einen State zutreffen können, ist das Item mit dem `device='0'` konfiguriert.



---