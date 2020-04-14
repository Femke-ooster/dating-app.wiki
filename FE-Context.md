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