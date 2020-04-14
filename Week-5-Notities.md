# Backend Notes

### *Week 5*
##### _Donderdag 27 februari 2020_

#### SQL

NoSQL

MongoDB
Data opslaan maar niet in tabel, maar alles in een schema alles op een hoop.
- gebruikt js syntax dus dezelfde taal
- handige methods - method-reduce
als je mongodb download wordt je laptop een database 

hoe werkt het met node?

npm install mongodb
npm install dotenv

- maak een bestand aan: .env
zet daar alle dinegen in die je nodig hebt
- port is altijd 27017
Deze bestanden wil je *niet* op github zetten (met .gitignore)
zet daar alle info op die iemamd anders niet nodig zou moeten hebben

*mongoDB atlas*,
je hebt een login waardoor je altijd een databese hebt, zelfs als het niet op je laptop is

ip adress toevoegen op school en thuis

*in .env* 
db_user

DB_HOST=url
DB_PORT=27017
DB_NAME=

process.env.db_user


*compass* - visueel overzicht van je database

mongobd:// = een link naar je database

.collection - tabel waar info in kan

.find - alles dat teruggeven wordt (alles terug uit connectie)
.findOne - zoek een specifiek deel ()

.insertOne - een heel object opslaan in je database

wat doet renderen precies?

### *Week 5*
##### _Donderdag 12 maart 2020_

.gitignore toevoegen
compass app downloaden

mongoose voor simpele data - optioneel

#### Sessions
_cookies_

Beveiliging

sessions: cookies opslaan bij clients
cookie opslaan in browser

bijv: niet inloggen, maar wel onthouden wat er in je winkelmandje zit

npm install express-session

cookie kan voor een bepaalde data voor een tijdje automatisch voor je invullen
dus, niet steeds opnieuw inloggen

*In je .env*
SESSION_SECRET=ilikecats
Geheime code die alleen je server weet

test of het werkt:
open browser - network - cookie

# Frontend Notes

### *Week 5*
##### _Donderdag 12 maart 2020_

#### Looping
* while loop            - run block of code or doesn't execute when false
* do-while loop         - at least excecuted once
* for loop              - loop till certain condition - three parts: initializer, test condition, and updater
* for-in loop           - executes loop's body once : key
* for-inoof loop        - executes loop's body once :  
* break statement       - immidietly exits the loop
* continue statement    - stops the execution of the current iteration and goes back to the beginning of the loop to begin the next iteration

#### Higherorder Functions
_A higher order function is a function that takes a function as an argument, or returns a function._

- outer function
- inner function

Examples: 
> .map()  
> .filter(). Both of them take a function as an argument. They're both higher order functions.

In other words, you can use higher order functions to make a function polymorphic. As you can see, higher order functions can be a whole lot more reusable and versatile than their first order cousins. 
Generally speaking, *you’ll use higher order functions in combination with very simple first order functions in your real application code*.

`greaterThan(number){`
    `return innerNumber => number < innerNumber`
`}`

`greaterThan10 = greaterThan(10)`
`greaterThan20 = greaterThan(20)`

`var user = { preverence: 21 }`

`greaterThan20(user.preverence)`
> true



Assesment 1 - Basis kennis over artikelen
Assesment 2 - Progressive enhanced

Progressive Enhancement:
centreer je tekst: div {margin: width: 40 rem; margin: 0 auto;}
flex - order 1 zet block op eerste plek

href="#" inpage navigation
dus:

a href="#menu"
nav id="menu"


in html:
a data-hamburger
in javascript:
document.querySelector('[data-hamburger]')

preventDefault = annuleert andere events

position: absolute  - in DOM
position: fixed     - in viewport
position: sticky    - eerst DOM dan in viewport

animatie: transform en opacity

transform: translatex(-100%);
^ duwt element helemaal naar links

class toevoegen:

id.classList.add('js');
nav.js


id.classList.toggle('is-open')
nav.js.is-open

websocked   - openstaande verbinding met zerver voor nieuwe data
Pulling     - vraagt server om de zoveel minuten of er nieuwe data is

### *Week 6*
##### _Donderdag 19 maart 2020_

#### Prototyping

Property on a function that points to an object:

ImAFunction.prototype
{constructor: f}

Share methods amongst all instances

.new keyword
Creates a new object 

_proto_: Array(0)
alle functies en properties van een array


var array = new Array('henk', 'jan')
var array = ['henk', 'jan']
^ doet hetzelfde

constructor = altijd hoofdletter

Array(args) {
...
}



var person = {
    name: 'henk'
    age: 25
    speak: function() {
        console.log('Hello, my name is ${this.name}');
    }
}

var person2 = {
    name: 'henk'
    age: 25
}

var person3 = {
    name: 'henk'
    age: 25
}

^ heel veel text

*beter: gebruik een constuctor*

function Person(name, age) {
    this.name = name;
    this.age = age;
    this.greeting = function() {
    console.log('hello, my name is ${this.name}');
    }
}

var henk = new Person('henk, 25);

*f Person is constructor van henk*

greeting is static method =  buiten instancies leven



Person.prototype.greeting = function() {
    console.log('hello, my name is ${this.name}');
}

var henk = new Person('henke', 25)

henk 
> Person {name: 'henk', age: 25}

    _proto_
        greeting: f
            Hello, my name is henk
            
henk.greeting 
> Hello, my name is henk


Object (constructor)
Person (Person constructor) - greeting
Henk (Person instant) - name age


this. = refereert naar de context waar je nu in werkt
This is een keyword wat refereert naar property binnen de functie waarin je nu werkt


Functie aanroepen zonder context is window.greeting()
Dus je krijgt de global scope van .this


https://tylermcginnis.com/beginners-guide-to-javascript-prototype/ 



_https://scotch.io/tutorials/understanding-scope-in-javascript_
Hammad Ahmed, februari 2017



