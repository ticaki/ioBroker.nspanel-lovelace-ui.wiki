# Content

[Latest Changes](#latest-changes)  
* [Konfiguration - Enums](#konfiguration---enums)
* [Platzhalter - dbInit](#platzhalter---dbinit)

---

# Latest Changes

## Konfiguration - Enums
**02.03.2024**

- Enums für Page und PageItems hinzugefügt `optional`: `string` oder `string[]``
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