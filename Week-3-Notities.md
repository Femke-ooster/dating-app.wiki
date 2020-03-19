# Backend Notes

### *Week 3*
##### _Donderdag 27 februari 2020_

#### Templating
_HTML mengen met data_

Store HTML outside of JS

* HandleBars
* EJS

index.ejs = eigenlijk een html bestand

Wat je ziet in de browser:
`<h1>`
`My cool Website`
`</h1>`

Wat je ziet in de server:
`<h1>`
`<%= title %>`
`</h1>`

<% JavaScript code %>

Bijvoorbeeld:

Als je een bestand hebt head.ejs met de code die je gebruikt in je header,
kan je deze herhalen in je andere bestanden met:

> <% include head.ejs %>


app.set ('view engine', 'ejs')
app.set ('views', 'views')      - views in map views

res.render('home.ejs', data)    - er wordt data gekoppeld naar home.EJS

res.status(404).render('home.ejs', data) - 404 wordt gekoppeld naar je pagina


<%= name %> wordt gekoppeld met {name:'hallo'}

### *Week 4*
##### _Maandag 2 maart 2020_

#### Data

Je kan voor het ophalen van data een moeilijke manier,
maar het kan ook via ejs

met bijvoorbeel:
> <% for(var i = 0, i data.lenght; i++) { %>

#### form

Via een post iets sturen naar de server =
> <form action=""/add-movie" name="title" method=post>

de titel wordt gestuurd naar de pagina add movie door middel van een post

* voeg toe: npm install slug body-parser

slug - speciale tekens niet toegang
body-parser - maakt de data makkelijker te filteren

req.body - data verstuurd door de client
res.redirect - naar een route



app.use     = file die je mag gebruiken
 - app.use("/static", express.static(__dirname + "/static"));
 
app.set     = zet de mapjes waar je je template kan vinden
 - app.set("views", "views");
 
app.get     = client die verzoek doet
 - app.get("/", function(req, res){})
 
app.listen  =
app.delete  =
app.post  =

res = sturen naar client: methods
req = ontvangen van

res.render  = tik in de pagina die je wil laten zien
res.write   =
res.end     =
res.status  =
res.open    =
res.onload  =
res.send    =

window.location =



post een movies
redirect naar een nieuwe webpagina
vind die pagina terug

film verwijderen
params - aan het einde van je URL

xhr
fetch

# Frontend Notes

### *Week 3*
##### _Donderdag 27 februari 2020_

#### DOM Node

* node      = een HTML element
* tag name  = de naam van het element

HTML - body - script

            - p - span
                - span

            - h1 - span


* parentNode    = naar boven in de boom
* childNode     = naar beneden in de boonm

GetElementByTag = altijd een array van bijv alle span

## Recursive function

*Recursion* heeft nodig:
* call naar zichzelf
* end state/condition - wanneer er geen children meer zijn in de boom



----------------------------------------------------------------------------------
function recus(data, tries) {
    if(tries === 10) {
        return data;
    }

    if(data!) {
        data = []
    }

    data.push(tries);
    return recur(data, tries+1);
}

recur (null, 0)
> [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]






<h1>Heading with a <span>span</span> element.</h1>
<p>A paragraph with <span>one</span>, <span>two</span>
  spans.</p>

<script>
  function byTagName(node, tagName) {
    *// Your code here.*
  }

  console.log(byTagName(document.body, "h1").length);
  // → 1
  console.log(byTagName(document.body, "span").length);
  // → 3
  let para = document.querySelector("p");
  console.log(byTagName(para, "span").length);
  // → 2
</script>


*// Your code here.*
function byTagName(node, tagName) {
    console.log(node, tagName);
  }

  > HTMLBodyElement{} h1


*// Your code here.*
function byTagName(node, tagName) {
    var currentTagName = node.nodeName;

    console.log(node, tagName);
  }

> BODY h1

*// Your code here.*
function byTagName(node, tagName) {
    var currentTagName = node.nodeName;
    var currentTagNameLowerCase = currentTagName.toLowerCase();

    console.log(node, tagName);
  }

> body h1
----------------------------------------------------------------------------------

Wat je wil is dat je code door de boom gaat en alles vergelijkt met de tagName die je wil hebben (bijv h1), dan kijk je of die tak een child heeft, wel, dan gaat de code nog een keer doorheen, niet, stopt de code.


#### *GOEIE CODE* get ellements by tagName

`<script>`
    `function byTagName(node, tagName) {`
    `var nodes = [];`

    `checkTagName(node, tagName);`

    `return nodes`

    `function checkTagName(node, tagName) {`
        `var currentTagName = node.nodeName;`
        `var currentTagNameLowerCase = currentTagName.toLowerCase;`
        `var children = node.childrenNodes;`

        `if(currentTagNameLowerCase === tagName) {`
            `nodes.push(node);`
        `}`

        `if(children) {`
            `for(var index = 0 index < children.lenght - 1; index++) {`
                `checkTagName(children[index], tagName);`
            `}`
        `}`
      `}`
    `}`

`console.log(`
    `byTagName(document.body, "span")`
`);`
`</script>`