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
