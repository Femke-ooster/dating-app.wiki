# Context

![img width="1000" alt= Schermafbeelding 2020-03-28 om 15 30 47](https://user-images.githubusercontent.com/59652062/77825372-281f3680-7109-11ea-8f83-10cb5039274d.png)

>"Context is most often determined by how a function is invoked."

> "Context is used to refer to the value of this in some particular part of your code.
> Scope refers to the visibility of variables and context refers to the value of this in the same scope. We can also change the context using function methods, which we will discuss later. In the global scope context is always the Window object."

> "If scope is in the method of an object, context will be the object the method is part of."

Context is een lastig begrip om te begrijpen. Het klinkt heel vaag en lijkt steeds te veranderen. Maar, dat is juist het hele ding! Context is een begrip dat eigenlijk wil zeggen dat de "context" van een variabele of functie steeds kan veranderen. Dit betekend dat de inhoud veranderd kan worden of dat er specifieke data opgehaald kan worden in plaats van alle data.

Hieronder een voorbeeld van context:

`const test = {`  
    `prop:42;`  
    `func: function() {`  
    `return this.prop;`  
    `}`  
`}`

Dit betekend dat this. refereert naar de functie waar die nu inzit. Wanneer je zoals in het voorbeeld de data van het element "prop" wil hebben, kan je dit doen door `this.prop` te returns. Dit geeft jou als uitkomt: 42.

Wat context dus doet is je kan kiezen in welke "context" van een variabele je wil zoeken. Je kan dus "this." voor meerde elementen in de functie gebruiken om hun data te verkrijgen. Context is dus dynamisch.  

Dit is heel handig voor je code. Je kan zo specifieke data uit je variabele of functie krijgen wat anders heel veel moeite en lange code had kunnen zijn.

Een lastiger voorbeeld van context zou deze code kunnen zijn: 

`const cases = data[data.length-1].Cases`

Dit is een voorbeeld van mijn code die ik in de topic voor backend heb gebruikt. De bedoeling was dat ik uit een externe API het aantal van het element "Cases" moest verkrijgen.  
Dit element stond in een object wat weer in een array stond van een json file. 

Wat deze regel doet is:

* Er wordt een variabele aangemaakt.
* De array wordt gepakt door "data" neer te zetten.
* Door gebruik te maken van de [] ga je zoeken in die array.
* In de array van "data" zitten verschillende objecten.
* Om het laatste object van de "data" array te verkrijgen zet je "data.length-1" neer.
* Deze verwijst naar de lengte van de array, dus hoeveel objecten er in de array zitten.
* Met de -1 pak je altijd het laatste en meest recente object.
* Dan wil je in het object een specifiek element pakken.
* Dit doe ik met ".Case", en krijg ik het aantal te zien in mijn console.

Met het gebruik van context kan ik dus data uit een specifiek element uit een specifiek object halen. Wanneer ik deze regel aanpas, krijg ik dus andere data. Het fijne aan context is dat je dus niet hele variabele of functies opnieuw hoeft op te schrijven, maar dat je maar een regel code nodig hebt. Wanneer je andere data wil hoef je alleen die regel aan te passen. 

Context zorgt dus voor schone code en minder werk. Wanneer je context goed begrijpt kan je deze op slimme manieren toepassen met minder code!

> "If scope is in the method of an object, context will be the object the method is part of."