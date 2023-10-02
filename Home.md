Layout in CSS

Ik heb met behulp van grid-template-areas de lay out benoemd. daarna heb ik met grid-template-rows en grid-template-columns de grootte van elk oppervlak bepaald met behulp van fr. ik heb over het algemeen bij de basic layouts dezelfde technieken gebruikt.
bij de eerste layout vulde ik nog alles manual in bij grid-template-areas. maar dat vond ik niet efficient genoeg dus had Dorien me bij layout 2 uitgelegd hoe de rows en columns werkte in combinatie met fr waardoor alles een stuk sneller ging.

''' CSS
      body {
        display: grid;
        grid-template-columns: 1fr 1fr 1fr;
        grid-template-rows: 1fr 3fr;
        grid-template-areas: 
        "header header header"
        "nav main footer";
      }
'''


![schetsen basic layout 1](https://github.com/koeenm/layout-in-css/assets/144009715/4ce9fd6c-ccc4-4076-bcdb-98a6a2060817)
![schetsen basic layout 2](https://github.com/koeenm/layout-in-css/assets/144009715/048eeb2e-2970-4623-a38b-31271c368195)
![schetsen advancedlayout 1](https://github.com/koeenm/layout-in-css/assets/144009715/663cf837-e4d9-48a4-9469-97a7876f4445)

