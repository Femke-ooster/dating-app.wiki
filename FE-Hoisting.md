# Hoisting

![img width="1000" alt= Schermafbeelding 2020-03-28 om 15 32 05](https://user-images.githubusercontent.com/59652062/77825397-50a73080-7109-11ea-9da7-415d2255202f.png)

> "Hoisting is JavaScript's default behavior of moving all declarations to the top of the current scope (to the top of the current script or the current function)."
> "JavaScript only hoists declarations, not initializations."

> "Declare Your Variables At the Top !
Hoisting is (to many developers) an unknown or overlooked behavior of JavaScript."

![IMG_4516](https://user-images.githubusercontent.com/59652062/79201158-eba54780-7e37-11ea-998a-a57caea67a8b.png)

> "If a developer doesn't understand hoisting, programs may contain bugs (errors)."

> "To avoid bugs, always declare all variables at the beginning of every scope."

> "Since this is how JavaScript interprets the code, it is always a good rule."

Hoisting is dus eigenlijk een standaard in JavaScript. Het zorgt ervoor dat er altijd een variabele wordt aangemaakt voor een declaratie en die komt dan bovenin je code te staan (global of local). 

Bijvoorbeeld, dit is wat wij zien:

`function A() {`  
  `x = 4`  
  `console.log(x)`  
`}`

`A();`

Dit is wat JavaScript doet op de achtergrond:

`function A() {`  
  `var x`  
  `x = 4`  
  `console.log(x)`  
`}`

`A();`

JavaScript maakt dus zelf een variabele aan die bovenin de code wordt gezet. Dit keer betekend dat bovenin de functie, omdat de variabele in een local scope zit, namelijk in een functie.

Wat hoisting niet kan doen is een op de juiste plek zetten wanneer jij zelf de code verkeerd hebt geschreven. Dit betekend bijvoorbeeld dat als je een variabele opvraagt hij is aangemaakt, de console jouw een error geeft. 

Bijvoorbeeld, als jij dit opschrijft: 

`function A() {`  
  `console.log(x)`  
  `x = 4`  
`}`

`A();`

Zal JavaScript nog steeds dit doen op de achtergrond:

`function A() {` 
  `var x`  
  `console.log(x)`  
  `x = 4`  
`}`

`A();`

Maar dit geeft nog steeds een error.  
Dit komt omdat "x" nog niet gedefinieerd is voordat hij wordt geroepen. Dit soort problemen kan JavaScript door middel van hoisting dus niet voor jou oplossen.

Wat dit betekend is dat je altijd moet letten op je code en je variabelen altijd moet declareren bovenaan je JavaScript document. Wanneer je dit niet doet of niet begrijpt, levert dit vele errors op die lastig te vinden zullen zijn. Dus wees altijd netjes met je code!