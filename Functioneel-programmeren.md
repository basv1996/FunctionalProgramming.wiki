# Wat is functioneel programmeren?


>In de informatica is functioneel programmeren een programmeerstijl en een programmeerparadigma. Hierbij wordt de informatieverwerking in de vorm van functies uitgedrukt, vergelijkbaar met wiskundige functies. Bij deze stijl dienen (liefst alle) wijzigingen van variabelen buiten de functie (de zogenaamde "neveneffecten") en het opslaan van programmatoestand en wijzigbare variabelen vermeden te worden. Variabelen voor onder meer een accumulator, teller, globale of controlevariabele zijn uit den boze.
Voorbeelden van meer of minder zuivere programmeertalen voor functioneel programmeren zijn APL, Erlang, F♯, Haskell, Lisp, ML, Scala en Scheme, waarvan Haskell de puurste is. 

Bron: Wikipedia-bijdragers. (2021, 19 januari). Functioneel programmeren. Geraadpleegd op 27 oktober 2021, van https://nl.wikipedia.org/wiki/Functioneel_programmeren

## Voorbeeld

```javascript
function greeting(name){
return "hello " + name + " nice to meet you"
}

greeting("John Doe")
```

## Functional programming in eigen woorden

Kort door de bocht komt het hier op neer. Je hebt een functie en daar stop je een input in en hier krijg je een output uit(return).
Bij functionele programeer talen heb je dat dit declaratief is, de code laat je iets bereken. Er bestaan geen **global variables** waardoor je dus parameters door blijft geven in de functies binnen in de applicatie. 
