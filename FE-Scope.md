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

Er word alleen een nieuwe scope aangemaakt door middel van functies. Een if else statement doet dit bijvoorbeeld niet.

Waar je dus rekening mee moet houden is dat je je variabele altijd in de juiste scope neerzet. Wanneer je dat niet doet kan je variabele niet gevonden worden door JavaScript en werkt je code niet. 

De veiligste manier is om je belangrijkste variabelen, die je veel nodig gaat hebben, bovenin je code te zetten. Zo weet je zeker dat deze altijd te verkrijgen zijn. 

Wanneer je dit niet doet en veel variabele aanmaakt op random plekken in je code, kan je uren zoeken om je errors te achterhalen. Doe dit dus altijd netjes en gestructureerd! 