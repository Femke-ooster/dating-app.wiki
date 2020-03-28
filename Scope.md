# Scope 

![Schermafbeelding 2020-03-28 om 14 49 39](https://user-images.githubusercontent.com/59652062/77824520-8fd28300-7103-11ea-9312-bd5515e8c0ad.png)

> "Scope is the accessibility of variables, functions, and objects in some particular part of your  code during runtime. In other words, scope determines the visibility of variables and other resources in areas of your code."

> "Only grant full access privileges when needed. This will help you track changes and keep an account of who did what. This is called The Principle of Least Access."

In the JavaScript language there are two types of scopes:

* **Global Scope**
* **Local Scope**

Variables defined inside a function are in local scope while variables defined outside of a function are in the global scope. Each function when invoked creates a new scope.

Global scope example:

`// the scope is by default global`

`var name = 'Hammad';`

Local scope Example:

`// Global Scope`

`function someFunction() {`
    `// Local Scope #1`

    `function someOtherFunction() {`
        `// Local Scope #2`

    `}`
`}`

> "Block statements like if and switch conditions or for and while loops, unlike functions,  don't create a new scope. Variables defined inside of a block statement will remain in the scope they were already in."