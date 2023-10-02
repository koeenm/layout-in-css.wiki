Layout in CSS

Ik heb met behulp van grid-template-areas de lay out benoemd. daarna heb ik met grid-template-rows en grid-template-columns de grootte van elk oppervlak bepaald met behulp van fr. ik heb over het algemeen bij de basic layouts dezelfde technieken gebruikt.
bij de eerste layout vulde ik nog alles manual in bij grid-template-areas. maar dat vond ik niet efficient genoeg dus had Dorien me bij layout 2 uitgelegd hoe de rows en columns werkte in combinatie met fr waardoor alles een stuk sneller ging.


Hieronder is een voorbeeld van layout 8, die ook te zien is in mijn schets. ik heb een grid-template-area gebruikt en voor elke header of nav etc. heb ik een fr neergezet. die zorgt voor de % aan oppervlakte op het scherm. dus bij grid-template-columns staat 1fr 1fr 1fr dus is elke fr 33%. bij de grid-template-rows staat 1fr 3fr, dus is de 1fr 25% van de height en de 3fr is 75% van de height.
```
      body {
        display: grid;
        grid-template-columns: 1fr 1fr 1fr;
        grid-template-rows: 1fr 3fr;
        grid-template-areas: 
        "header header header"
        "nav main footer";
      }
```
Daarnaast heb ik bij elke layout dezelfde basis gebruikt bij de header, nav, main en de footer:

```
      header {
        grid-area: header;
        background: purple;
      }

      nav {
        grid-area: nav;
        background: green;
      }

      main {
        grid-area: main;
        background: blue;
      }

      footer {
        grid-area: footer;
        background: pink;
      }
```

Ik vond de basic layouts vrij simpel. Ze gingen best snel maarja als je de grid-templates eenmaal onder de knie hebt dan ga je er gewoon snel doorheen.
Bij de eerste advanced kwam ik gelijk even stil te staan. Maar na wat hulp van Dorien liet ze me inzien dat ik de lijnen van de verschillende grids moet tekenen. Daardoor had ik uiteindelijk 3 kolommen gemaakt in plaats van 2 kolommen, wat ik eerst gebruikte. En daardoor was die opdracht me gelijk erna gelukt.

```
      body {
        display: grid;
        grid-template-columns: 1fr 1fr 1fr;
        grid-template-areas: 
        ". header header"
        "nav nav ."
        ". main main"
        ". footer footer";
        row-gap: 1em;
        column-gap: 1em;
        padding: 0.2em;
      }
```
De "." staat voor een leeg oppervlakte

![schetsen basic layout 1](https://github.com/koeenm/layout-in-css/assets/144009715/4ce9fd6c-ccc4-4076-bcdb-98a6a2060817)
![schetsen basic layout 2](https://github.com/koeenm/layout-in-css/assets/144009715/048eeb2e-2970-4623-a38b-31271c368195)
![schetsen advancedlayout 1](https://github.com/koeenm/layout-in-css/assets/144009715/663cf837-e4d9-48a4-9469-97a7876f4445)

