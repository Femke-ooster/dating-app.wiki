# Coding Standards

<img width="1000" alt="Schermafbeelding 2020-03-22 om 17 48 22" src="https://user-images.githubusercontent.com/59652062/77255099-5615fe00-6c65-11ea-8dca-28c8a4762247.png">

Code kwaliteit - Hoe definieer je dat?
_van slecht naar goed_
* De code ziet er complex, onlogisch en slordig uit en het werkt niet.
* De code ziet er slordig uit, maar werkt wel.
* De code ziet er goed en netjes uit, maar werkt niet.
* De code ziet er netjes uit en werkt goed.

Uiteindelijk ligt het ook aan de voorkeuren van de developer.

Je wil zo veel mogelijk verkomen dat er fouten zitten in je code die je niet meer kan vinden.

Advantages of Coding Guidelines:

* Coding guidelines increase the efficiency of the software and reduces the development time.
* Coding guidelines help in detecting errors in the early phases, so it helps to reduce the extra cost incurred by the software project.
* If coding guidelines are maintained properly, then the software code increases readability and understandability thus it reduces the complexity of the code.
* It reduces the hidden cost for developing the software.

# Code Linters

<img width="1000" alt="Schermafbeelding 2020-03-22 om 17 57 04" src="https://user-images.githubusercontent.com/59652062/77255281-8b6f1b80-6c66-11ea-8f8a-54d7e01fae14.png">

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

lint, or a linter, is a tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs.[1] The term originates from a Unix utility that examined C language source code.[2]

# Editors

<img width="1000" alt="Schermafbeelding 2020-03-22 om 17 50 31" src="https://user-images.githubusercontent.com/59652062/77255147-a2613e00-6c65-11ea-9e1b-88515c642a42.png">


#### Lightweight editors

“Lightweight editors” are not as powerful as IDEs, but they’re fast, elegant and simple.

They are mainly used to open and edit a file instantly.

The main difference between a “lightweight editor” and an “IDE” is that an IDE works on a project-level, so it loads much more data on start, analyzes the project structure if needed and so on. A lightweight editor is much faster if we need only one file.

In practice, lightweight editors may have a lot of plugins including directory-level syntax analyzers and autocompleters, so there’s no strict border between a lightweight editor and an IDE.

The following options deserve your attention:

Atom (cross-platform, free).
Visual Studio Code (cross-platform, free).
Sublime Text (cross-platform, shareware).
Notepad++ (Windows, free).
Vim and Emacs are also cool if you know how to use them.

De code editors die ik heb gebruikt voor dit project zijn Brackets en Atom.

Brackets heb ik vooral gebruikt om aantekeningen in te maken en wanneer ik een statische website wil maken zonder server en/of database. Dit is namelijk een makkelijke editor waar alle basics in zitten voor wanneer je een statische website wil maken.

Atom heb ik gebruikt voor het maken van mijn feature. Ik heb hier ook gebruik met EJS linter gemaakt. Deze editor is namelijk iet meer _advanced_ dan brackets en kan meer extensies en code linters aan.

# Extensies

<img width="1000" alt="Schermafbeelding 2020-03-22 om 17 53 46" src="https://user-images.githubusercontent.com/59652062/77255207-169be180-6c66-11ea-8ff3-f469b03586a1.png">

What are extensions?

Extensions are small software programs that customize the browsing experience. They enable users to tailor Chrome functionality and behavior to individual needs or preferences. They are built on web technologies such as HTML, JavaScript, and CSS.

An extension must fulfill a single purpose that is narrowly defined and easy to understand. A single extension can include multiple components and a range of functionality, as long as everything contributes towards a common purpose.

* Extensie in je editor     = meteen feedback
* npm in your package.json  = git commit wordt afgebroken als er fouten inzitten
* or both - recommended

.editorconfig = ook een tool die helpt, maar helpt ook achter de schermen
*alleen voor indentatie, je wordt _niet_ gewaarschuwd bij veranderingen*

# Packages

<img width="1000" alt="Schermafbeelding 2020-03-22 om 17 54 34" src="https://user-images.githubusercontent.com/59652062/77255222-33381980-6c66-11ea-8fb6-5f682154e1a6.png">

Een pakkage voor je editor is eigenlijk een kleine extensie voor je text-editor. Dit betekend dat er nieuwe functies kunnen worden toegevoegd om de werkervaring of organisatie te verbeteren.

Voor Atom zijn er een paar packages die misschien wel handig kunnen zijn voor mijn code editor. Dan heb ik het vooral over packages die mijn code beter leesbaar maken. 

* file-icons
* atom-beautify

Ik heb de file-icons geïnstalleerd op mijn Atom editor, zo kan ik namelijk heel snel zien in wat voor bestand ik werk. Bijvoorbeeld een css, html of javascript bestand. Je kan zelfs zien wanneer je in een .ejs bestand aan het werken bent. Zo is mijn code en side-var op Atom veel overzichtelijker.

# Template Engines

<img width="1000" alt="Schermafbeelding 2020-03-22 om 17 55 17" src="https://user-images.githubusercontent.com/59652062/77255239-4cd96100-6c66-11ea-8f46-9bbe1dd0c88b.png">

Briefly, a template engine is a tool that you can use to do programming tasks involving a lot of textual data. The most common usage is HTML generation in web applications. Specifically in Python, we have a few options right now if you want one template engine, like jinja or mako. Here we are going to find out how a template engine works by digging in the template module of the tornado web framework, it is a simple system so we can focus on the basic ideas of the process.

Ik heb onderzoek gedaan naar 2 template engines:
* pug 
* ejs 

De template engine die ik uiteindelijk heb gebruikt voor mijn project is EJS, omdat deze dezelfde code syntax heeft als JavaScript, dus dat is wel zo makkelijk.