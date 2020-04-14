# Scope 

![img width="1000" alt= Schermafbeelding 2020-03-28 om 14 49 39](https://user-images.githubusercontent.com/59652062/77824520-8fd28300-7103-11ea-9312-bd5515e8c0ad.png)

> "Scope is the accessibility of variables, functions, and objects in some particular part of your  code during runtime. In other words, scope determines the visibility of variables and other resources in areas of your code."

> "Only grant full access privileges when needed. This will help you track changes and keep an account of who did what. This is called The Principle of Least Access."

In the JavaScript language there are two types of scopes:

* **Global Scope**
* **Local Scope**

Variables defined inside a function are in local scope while variables defined outside of a function are in the global scope. Each function when invoked creates a new scope.

Global scope example:

`// the scope is by default global`  
`var name = 'Hammad';`  

`Local scope Example:`  
`// Global Scope`  
`function someFunction() {`  
    `// Local Scope #1`  
    `function someOtherFunction() {`  
        `// Local Scope #2`  
    `}`  
`}`

Een global scope is dus bijvoorbeeld wanneer je een variabele aanmaakt en deze bovenaan in je JavaScript zet. Die variabele kan je dus altijd en overal gebruiken.

Bij een local scope zit je in een functie. Dit betekend dat als je in een functie zit en daar een variabele wordt aangemaakt, deze niet gebruikt kan worden buiten de functie. Deze is alleen "lokaal" te gebruiken.

> "Block statements like if and switch conditions or for and while loops, unlike functions,  don't create a new scope. Variables defined inside of a block statement will remain in the scope they were already in."

# Context

![img width="1000" alt= Schermafbeelding 2020-03-28 om 15 30 47](https://user-images.githubusercontent.com/59652062/77825372-281f3680-7109-11ea-8f83-10cb5039274d.png)

>"Context is most often determined by how a function is invoked."

> "Context is used to refer to the value of this in some particular part of your code.
> Scope refers to the visibility of variables and context refers to the value of this in the same scope. We can also change the context using function methods, which we will discuss later. In the global scope context is always the Window object."

> "If scope is in the method of an object, context will be the object the method is part of."


this. keyword = uitkomstvan context

`const test = {`  
    `prop:42;`  
    `func: function() {`  
    `return this.prop;`  
    `}`  
`}`

this. = context en is dynamisch

Dit betekend dat this. refereert naar de functie waar die nu inzit. Wanneer je zoals in het voorbeeld de data van het element "prop" wil hebben, kan je dit doen door `this.prop` te returns. Dit geeft jou als uitkomt: 42.

dus kan veranderen wanneer je het keyword new gebruikt

`function notification(label) {`
    `this.label = label`
    
    `this.show = function`
    `console log('show')`
        `//show notification`
`}`

`var newMessageNotification = new notification(' new message')`

`newMessageNotification.show()`

> "If scope is in the method of an object, context will be the object the method is part of."

# Closure

![img width="1000" alt= Schermafbeelding 2020-03-28 om 15 34 13](https://user-images.githubusercontent.com/59652062/77825446-ae3b7d00-7109-11ea-98f1-a7a231d71010.png)

> "A Closure is created when an inner function tries to access the scope chain of its outer function meaning the variables outside of the immediate lexical scope. Closures contain their own scope chain, the scope chain of their parents and the global scope."

> "A closure can also access the variables of its outer function even after the function has returned. This allows the returned function to maintain access to all the resources of the outer function."

Een voorbeeld van closure is bijvoorbeeld:

`const myName = 'Femke'`  

`function printName() {`  
    `console.log(myName)`  
`}`

`printName();`

Wanneer je een closure gebruikt, betekend dat dat je een variabele kan gebruiken in een functie die buiten de functie staat.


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