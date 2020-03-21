# Coding Standards

Code kwaliteit - Hoe definieer je dat?
_van slecht naar goed_
* De code ziet er complex, onlogisch en slordig uit en het werkt niet.
* De code ziet er slordig uit, maar werkt wel.
* De code ziet er goed en netjes uit, maar werkt niet.
* De code ziet er netjes uit en werkt goed.

Uiteindelijk ligt het ook aan de voorkeuren van de developer.

Je wil zo veel mogelijk verkomen dat er fouten zitten in je code die je niet meer kan vinden.

# Code Linters

*Linters* - voor consistente code
_Een tool die jouw code analyseert en je waarschuwt wanneer er styliste of syntax fouten in zitten_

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

# Editors

De code editors die ik heb gebruikt voor dit project zijn Brackets en Atom.

Brackets heb ik vooral gebruikt om aantekeningen in te maken en wanneer ik een statische website wil maken zonder server en/of database. Dit is namelijk een makkelijke editor waar alle basics in zitten voor wanneer je een statische website wil maken.

Atom heb ik gebruikt voor het maken van mijn feature. Ik heb hier ook gebruik met EJS linter gemaakt. Deze editor is namelijk iet meer _advanced_ dan brackets en kan meer extensies en code linters aan.

# Extensies

* Extensie in je editor     = meteen feedback
* npm in your package.json  = git commit wordt afgebroken als er fouten inzitten
* or both - recommended

.editorconfig = ook een tool die helpt, maar helpt ook achter de schermen
*alleen voor indentatie, je wordt _niet_ gewaarschuwd bij veranderingen*

# Packages

Voor Atom zijn er een paar packages die misschien wel handig kunnen zijn voor mijn code editor. Dan heb ik het vooral over packages die mijn code beter leesbaar maken. 

* file-icons
* atom-beautify

Ik heb de file-icons geïnstalleerd op mijn Atom editor, zo kan ik namelijk heel snel zien in wat voor bestand ik werk. Bijvoorbeeld een css, html of javascript bestand. Je kan zelfs zien wanneer je in een .ejs bestand aan het werken bent. Zo is mijn code en side-var op Atom veel overzichtelijker.

# Template Engines

Ik heb onderzoek gedaan naar 2 template engines:
* pug 
* ejs 

De template engine die ik uiteindelijk heb gebruikt voor mijn project is EJS, omdat deze dezelfde code syntax heeft als JavaScript, dus dat is wel zo makkelijk.