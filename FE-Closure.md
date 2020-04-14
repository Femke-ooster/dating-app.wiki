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

Wanneer je een closure gebruikt, betekend dat dat je een variabele kan gebruiken in een functie die buiten de functie staat. Dit kan alleen met JavaScript, bij andere code talen kan dit niet!

Waarom dit kan heeft weer te maken met scoping.  
In JavaScript heeft elke scope toegang tot de scope daarbuiten. Dit betekend in het geval van het voorbeeld dat de functie "printName" als local scope toegang heeft tot de global scope, namelijk alle dingen daarbuiten. Zo kan hij de waarde van "myName" verkrijgen.

Waar je dus rekening mee moet houden, is dat variabele die in je global scope staan door alle functies gebruikt kan worden. Dit betekend dus ook dat je zo veel mogelijk variabele wil declareren bovenin je code. Wanneer je dit niet doet en een variabele in de verkeerde scope zet, kan dit errors opleveren die niet snel te vinden zijn en daarnaast niet nodig hoeven te zijn.

Closure is dus een begrip die je moet begrijpen en waar je goed op moet letten. Weet waar je je variabelen declareert en welke functies hier toegang tot hebben!
