# Backend Notes
### *Week 2*
##### _Donderdag 13 februari 2020_

Recap

* node modules
* npm 

* npm init (zeggen tegen een map: dit is een node project)
* npm install (depedencie met package en versie: 2.5.1 - major.minor.patch)

#### Server
Wanneer een client(web, app, game) iets opvraagt van de server.
Response is wanneer de server(machine) iets terug geeft.

developer.mozilla.org = verzoek van client
webpagina = response van de server



#### HTTP
_een pad_

Eigen http aanmaken gaat via onrequest.
Dan wordt er een port aangemaakt die wanneer je op jouw website wil, zal worden geopend.

Wanneer je een poort hebt aangemaakt, met een paar andere functies, kan je via node.js een server opnenen.

Met if else statements kan je met /about bijv een nieuwe pagina maken



#### Express
_maakt het makkelijker om features toe te voegen_

API: geeft toegang tot andere informatie die al eens is gegeven.

.get = method: iets wat jij als client wil hebben
app.get ('/', callback) = * /* is een positie van een bestand of map
                          * /movies* 
                          * /:id* is een identifier
                          * /static* waar je direct naartoe kan zonder het pad te hoeven volgen, het is een open bestand zonder gatekeeper
                          Dit is dan toegankelijk voor iedereen ook de client.

.post = wanneer een client iets wil sturen naar een server

.delete = wanneer een client iets wil verwijderen



#### Terminal

spatie = \ 
map omhoog = cd ..

node index.js
> Hello World!

--------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------

# Frontend Notes
### *Week 2*
##### _Donderdag 13 februari 2020_

[Smashing Magazine](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)

#### Progressive Enhancement

Cutting the Musterd test: 
Cmd + p of cmd + shift + p of control + shift + p  _in de console_
(haalt javascript weg uit de browser)

Je wil dat je website een goede ervaring geeft aan iedereen, dus ook die mensen waar JavaScript niet van toepassing is.

Kijk dus eerst naar wat wel en niet ondersteund wordt bij de gebruiker op de browser; _browser stack_.
(dit kan je checken bij _caniuse.com_)

In je CSS zou je bijvoorbeeld RGB en HSL gebruiken. Wordt HSL niet ondersteunt, dan wordt deze overgeslagen. Zo zullen oude browsers nog steeds de RGB kunnen gebruiken in plaat van de HSL. 

#### Job Stories
Welke feature wil je maken?
Moet kunnen werken *zonder enhancent* van JavaScript!
Dit betekend dat je de extra styling van je pagina zonder JavaScript zou kunnen doen.

En denk aan je Progressive Enhancement: 
* html
* css
* js

#### In de database _zonder_ JavaScript
Zoek informatie over de <form> 
* action tag
* method tag

Frontend = de laptop
Backend  = de server (node) _we weten dat de server JS kan gebruiken, dus we kunnen wel JS gebruiken om data op te halen via de server.
Database = de data


typeof 42
> 'number'

typeof typeof 42
> 'string'


var number = [10, 20, 30, 40];

for (var indeex = 0; index <number.length; index++) {
    console.log(index, number[index]);
};

> 0 10
> 1 20
> 2 30
> 3 40
> undefined

var number = [10, 20, 30, 40];

for (var indeex = 0; index <number.length; index++) {
    setTimeout (function() {
    console.log(index, number[index]);
    }, 1000);
};

> 4 undefined

JavaScript gaat door met de forloop, dit betekend dat de uitkomst al 4 keer is geloopt, en het laatste resultaat is >undefined, dus deze krijg je ook te zien in je console,

*Duidelijkheid staat _boven alles_ in JavaScript*

--------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------

# Project Tech Notes
### *Week 2*
##### _Vrijdag 14 februari 2020_

#### Command-line interface  (CLI)
Alternatief voor een GUI

Servers often have a CLI, not a GUI.

(Bash is a command lamnguage )

[~]$ rm -f foo.tx

[~]$    = promt
rm      = Command
-f      = option
foo.txt = Arguments

ls      = show files/print files
ls -a   = show hidden files (start with .)

cd      = navigate through files
cd ~    = shortcut naar user directory
cd ..   = map terug
cd ../a = een map terug en dan naar file a

mkdir   = nieuwe map/folder aanmaken

touch   = file aanmaken

pwd     = current directory
cmd k   = clear terminal
:q!     = quit whatever you are doing
rm      = remove
rm      = remove file
rm -r   = remove directory(map)
i -S    = package toevoegen 
cat     = concatenate (print) files
mv      = move file to other file (geeft hem een andere naam)
cp      = copy a file (from a.txt to b.txt)

echo    = console.log maar dan voor in de terminal
echo ~  = zie de folder waar je in zit (net als ls)

echo "Alpha" >> foo.txt = wanneer je een text wil printen in een file (append)


git init    = gelinkt met Git (bijv in je project folder)
git staus   = status van je Git files 
git add     = een file toevoegen
git add .   = alles 
git reset   = terug naar eerdere versie

.gitignore  = wanneer je een map of file niet wil meenemen in bijv je git add.
             _zet in de .gitignore file de files en mappen die je niet wil meenemen_
             
             
git commit -m ""    = defenitieve commit voor je files naar Git 
git log             = laat alle commits zien

git branch      = master branch, dit is ook wat je ziet op je life server
git checkout -b = kopie van master branch voor als je bijv features wil toevoegen
                  deze kan je gebruiken wanneer je nieuwe dingen wil proberen en niet
                  wil committen naar de master branch
                  
git push (naam repository) master  = 


.env        = word gebruikt voor vertouwelijke informatie die je moet gebruiken voor
              je website of app
             *.env zet je dus ook in je .gitignore file*


Wanneer er een spatie zit in je map naam, kan je twee dingen gebruiken:
* hello\ world
* hello_world

*DANGER* : Sudo Commando 
With this command you can do anything, even deleting data or maps.
_Be careful with this!!_


*Git is lokaal : GitHub zet je lokale bestanden online*
*Wanneer je je project in een serber wil zetten, kan je niet de GitHub desktop gebruiken, maar een command line in je Terminal met Git*
