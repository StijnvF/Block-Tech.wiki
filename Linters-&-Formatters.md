# Onderzoek naar verschillende linters

Een linter is een tool die je code analyseert de linter zoekt naar programming errors, bugs, style errors en naar onhandige constructies. Ook zorgt een linter er voor dat je code consistent blijft. En dit zorgt er op zijn tijd weer voor dat je code overzichtelijker en makkelijker leesbaar is, voor jezelf maar ook voor anderen. Er zijn drie linters waar ik onderzoek naar heb gedaan.

### ESLint

EsLint is met een marge de meest geïnstalleerde linter in VS Code. Er zijn een hoop voordelen aan deze linter. Zo is ESLint volledig zelf in te stellen zoals jij dat wilt. Je kan elke rule aan of uit zetten, ook is het zelfs mogelijk om zelf rules toe te voegen. Es6 wordt volledig gesupport door ESLint het zelfde geld voor React. Je kan ESLint configureren met een json file, en hierdoor is het heel makkelijk om deze zelfde configuratie met bijvoorbeeld je team genoten te delen.

Er zijn ook een paar nadelen. Zo is ESLint wat traag en is het niet een directe plug and play, je moet is wat dingen configureren voordat deze liter werkt. 

### JSHint

JSHint heeft ook veel downloads maar een stuk minder dan ESLint. Ook deze linter support ES6 volledig, en ook bij JSHint kan je rules aan en uit net zoals bij ESLint. Wat JSHint ook heeft is een sterke community en daar komt veel support uit voor.

Er zijn ook wat nadelen bij deze linter, zo is het moeilijk om te zien welke rule het niet helemaal doet. En is het ook niet mogelijk om zelf rules toe te voegen, iets wat juist weer wel kan bij ESLint. 

### JSLint

Bij JS lint Zijn de downloads beduidend minder, en ik kan begrijpen waarom dat zo is. Er is een stuk minder wat kan met deze linter. Wat wel heel fijn is dat deze Linter plug and play is, Je download hem en hij is dus klaar om te gaan.

Alleen zijn er ook nadelen. Zo is er geen support voor ES6, kunnen er geen custom rules worden toegevoegd, is de documentatie niet fijn en is het ook moeilijk te zien welke rule niet werkt. 

### Conclusie

Ik ben uiteindelijk dus voor ESLint gegaan omdat dit het meest volledige pakket is in mijn ogen. Nadat je even wat moet doen om het aan de praat te krijgen is dit the whole package. Ook is het een hele populaire linter en is er veel documentatie over te vinden. Dit is iets waar ik toch vaak ook waarde aan hecht.

## Mijn ES lint

Bij de foto hieronder zie je de .eslint.js file. Hier staan de rules die ES lint gaat toepassen in mijn code editor.

![](https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/ESLInt.rules.png)

Op de foto hieronder zie je een voorbeeld hoe ES lint er uit ziet als er iets niet goed gaat in je code. Je ziet hier dus dat ik ben vergeten om een curly bracket te gebruiken. 

![](https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/ESLint.works.png)

# Formatters

### Eerste keuze

Als formatter heb ik eigenlijk altijd beautify gebruikt. Deze format dus als het waren je HTML en CSS bestanden zodat al je tabjes en spaties netjes staan. En ook dit voegt weer flink toe aan nette en overzichtelijke code. Ik heb ook nog naar prettier gekeken alleen wil ik deze niet gaan gebruiken omdat deze meteen na het opslaan van je bestand begint met formatten. Bij beautify kan ik beter zelf bepalen wanneer ik dit doe en dat vind ik persoonlijk fijner. Nu is het natuurlijk zo dat prettier veel meer talen support alleen voor dit project gaan wij niet gebruik maken van talen die Beautify niet support dus voor nu zit ik prima met Beautify. Ik realiseer mij ook dat Prettier ESlint goed aanvult en dat deze twee goed samen werken alleen ben ik graag eigenweis en maak ik dus gebruikt van Beautify.

### Naderhand
**samenwerken**

Bij het team onderdeel van dit blok heb ik de voordelen van prettier ondervonden. Zeker bij het samenwerken was dit heel handig. Op een gegeven moment waren een team genoot en ik samen aan het werken met live share in VSCode, en dit liep helemaal in de soep omdat ik geen prettier had. 

**Waarom dan toch geen beautify?**

Ik heb gemerkt dat het soms heel vervelend is om beautify te gebruiken. Los van het feit dat ik het soms nog steeds handig vind om niet meteen te formatten is het voor mij 10 keer fijner geworden om prettier te gebruiken. Een groot voordeel is natuurlijk dat je dan zelf kan instellen wat voor opmaak je wilt gebruiken. Ook is het meteen formatten na het opslaan iets wat toch wel erg fijn kan zijn. Want de stappen die ik nu moet zetten zijn best heel vevelend als je ze vaak moet nemen.

Bij de twee foto's hier onder zie je welke stappen ik moet zetten om beautify te gebruiken. Dit is opzich niet veel moeite tot dat je dit 100 keer moet doen op een dag. Dan is het gebruiken van CMD + S toch echt fijner.

![](https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/Beautify.1.png)

![](https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/Beautify.2.png)

**Bronnen**
* Meghani, S. (2018, 31 mei). JavaScript Linting Tools Comparison - codeburst. Medium. https://codeburst.io/javascript-linting-tools-comparison-ebcb4aa23c49
