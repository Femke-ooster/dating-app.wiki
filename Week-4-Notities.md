# Backend Notes

### *Week 4*
##### _Maandag 5 maart 2020_

#### File
_Afbeeldingen sturen_

npm install multer
* alle bestanden die de client stuurt -> static/uploads

method= post
enctype='multipart/form-data'
^
Zo kan je 

`<input name'cover' type='file' accept='image/*'>`
- img upload van alle types


`app.post('/add-movie', function(req, res){`
  `console.log(req.body)`
  `res.end()`
`})`

# Frontend Notes

### *Week 4*
##### _Donderdag 5 maart 2020_

#### Events
Interactie van user op de DOM

(document)
* .getElementByID
* .getElementByTag

Je pakt een button via de getElement
Maar hij werkt pas als je hem koppeld aan JS met .addEventListener

> addEventListener('click', function(event){
> console.log(event);
> });

* (onclick kan ook, maar is verouderd)
* touch Event - event.touch
  * touch start (voor swipen)
  * touch end (voor swipen)

* MouseEvent - event.mouse - zie waar je voor het laatst hebt gedrukt met de muis met x- en y- as
  * click event
  * target - zo kan je buiten de model klikken en de model afsluiten

* keyboard event - event.key
  * key up
  * key down

  (wanneer je op het donkere klikt achter de reclame bijv)

> document. - info wordt gehaald uit de DOM
> window.   - info worj

Model - forceerd je te kijken naar dat onderdeel door de achtergrond donker te maken bijv.

Events
- gaan van de window naar de target en dan weer terug naar de window
  je klikt dus op de window en op de butten tegelijk wanneer je klikt op het scherm

{name:'henk'} - dit staat in je RAM geheugen
Elke functie wordt aangemaakt en opgeslagen in de geheugen

Als je dit wil veranderen moet je een functie maken die die functie weer verwijderd


#### Timers
.setTimeout

* setTimeout
* clearTimeout

> => === function()

`var bombTimer = setTimeout( => {`
`console.log('BOOM!');`
`}, 500);`

- 500 staat voor 500 ms

*Asychronise programming*:

* Wanneer je een functie niet meer nodig hebt in je JS omdat hij al naar de browser is gestuurd
* Zo kan JS gewoon verder met lezen
* Nadat de functie is gebruikt op de browser,
* wordt het weer teruggestuurd naar de JS

- _Dit zorgt ervoor dat je JS niet hoeft te wachten met het uitlezen van je code_

#### Debouncing
- kijkt hoelaang je _niet_ aan het typen bent.

Zo roep je niet de hele tijd API's aan, maar alleen wanneer je een tijd niet hebt getyped.
Dit is bijvoorbeeld handig wanneer je autocomplete wil toevoegen

#### HTTP

router.get  - als je naar een url gaat
router.post - als je info naar de database wil sturen

<form method='get' action='example/message.html'>

#### Fetch
- browser API

Doet een request naar een server waardoor je acties en reacties krijgt.
Form tag maar dan met JS

#### Promises
Async

setTimeout - Promises
_zelfde functie, anders opgeschreven_

fetch('http//blabla.nl')
> promise {<pending>}

Er wordt gewacht totdat er data wordt teruggestuurd

`fetch('url')`
 `.then(function(response) {`
    `console.log(response);`
 `})`

 `.catch(function(error) {`
    `console.log(error);`
 `})`
 
# Project Tech Notes

### *Week 4*
##### _Vrijdag 6 maart 2020_

#### Coding Standards

Code kwaliteit - Hoe definieer je dat?
_van slecht naar goed_
* De code ziet er complex, onlogisch en slordig uit en het werkt niet.
* De code ziet er slordig uit, maar werkt wel.
* De code ziet er goed en netjes uit, maar werkt niet.
* De code ziet er netjes uit en werkt goed.

Uiteindelijk ligt het ook aan de voorkeuren van de developer.

Je wil zo veel mogelijk verkomen dat er fouten zitten in je code die je niet meer kan vinden.

*Linters* - voor consistente code
_Een tool die jouw code analyseert en je waarschuwt wanneer er styliste of syntax fouten in zitten_

https://www.freecodecamp.org/forum/t/what-is-linting-code-linting-in-javascript-explained-with-example-tools/14680 


> Linting is the process of running a program that analyzes your code for programmatic and stylistic errors. A linting tool, or a linter, marks or flags any > > potential errors in your code such as syntax errors or incorrectly spelled variable names. This can save time and help you write better code.

> Linters will go through your code, and highlight

> formatting discrepancy
> non-adherence to coding standards and conventions
> pinpointing possible logical errors in your program
> Running a linter on your code makes sure it follows best practices, is readable and easy to maintain.

> Linters can be installed using npm or another package manager. Linters can be used from the command line by passing in files. Linters are also available as > plugins for tools and sometimes they are directly integrated into editors.

> Here are some popular JavaScript Linters:

> JSLint 10

> JSHint 4

> JSCS 3

> *ESLint 9*

> Linters for Editors :

> Visual Code : To Install the eslint extension, open command palette (View -> Command Palette… or cmd+shift+p ) and execute command: ext install eslint
> Tools and Plugins

> Prettier

* Extensie in je editor     = meteen feedback
* npm in your package.json  = git commit wordt afgebroken als er fouten inzitten
* or both - recommended

.editorconfig = ook een tool die helpt, maar helpt ook achter de schermen
*alleen voor indentatie, je wordt _niet_ gewaarschuwd bij veranderingen*


"rule": 
* "error",
* "warn",
* ["error",3]

- Kijk op de website bij ESLint en download een paar Best Practices

- Kijk naar de extensios die je misschien wil gebruiken voor je text-editor

- Update je Wiki met je research

MoSCow method gebruiken voor je Jobstory.
Probeer ook een lijst te maken van dingen die in je feature moeten zitten.

GIT KENNIS!

document.onload - eventlistener, als pagina geladen = event  
ajax - 


window.data = koppelen data van backend gekoppeld - beschikbaar voor frontend

`app.get("/index", function(req, res){`
  `/*method .render beschikbaar gesteld door ejs op het response object*/`
  `res.render("index.ejs", {title: "hey", message: "bye"});`
`});`

if else 


mongoDB


Database moet iets hebben doie ik kan ophalen naar frontend

notificatie document: type value


*NOTEs voor de feature...*
Notificaties

1 document voor notificaties met
- type (boost, likes, messages)
- Value

Backend data moet te zien zijn in frontend
.onload
window.data
Of met mongoDB (test data in database stoppen)

If else statement voor notificatie 
- is niet gelijk aan 0 = notificatie met value
- Is gelijk aan 0 = display hidden

De nav kan het doen zonder javascript, alleen css of zelfs alleen html.

