# Deployment

Het deployen van een applicatie zijn alle activiteiten die nodig zijn om de applicatie beschikbaar te maken voor ons. 

## Hosting services

<img src="https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/digitalocean-vs-heroku-2.webp" width="600">

Ik heb naar twee hosting services gekeken. Dit zijn Heroku en Digital Ocean. Beide platformen zijn vrij bekend en worden ook veel gebruikt. Ik heb de twee vergeleken en onderzocht om er achter te komen welke ik wilde gebruiken.

## Digital Ocean

Digital Ocean biedt cloud services aan bedrijven en programmeurs. Met Digital Ocean kan je heel gemakkelijk een applicatie deployen. Deze applicaties kunnen dan allemaal tegelijk aan staan zonder dat er sprake is van prestatie verlies omdat Digital Ocean gebruikt maakt van verschillende cloud servers. Ook is Digital Ocean een van de grootste cloud hosting bedrijven die er is. In dus US waren ze in 2018 zelfs de grootste.

Features:

* Heel makkelijk te gebruiken
* Gericht op developers
* Je kan makkelijk een VPS maken die je kan runnen op je eigen besturingssysteem
* Bekijk informatie over je server en maak backups
* Er wordt geen onderscheid gemaakt tussen welke web apps je kan uploaden
* Goede protectie met cloud firewalls
* Je kan deployen vanaf veel platformen

## Heroku

Heroku is dus ook een bedrijf dat cloud hosting services aanbied. Programeurs hoeven zich bij Heroku geen zorgen te maken over de infrastructuur van hun app, ze kunnen zich meer focussen op het developen van de app. 

Features:

* Gerich op developers
* Er worden veel programmeer talen gesupport
* Er wordt gebruikt gemaakt van containers (dynos) die ervoor zorgen da het laden en nog veel meer sneller en efficienter gaat.
* Je kan deployen vanaf veel verschillende platformen.


## Andere verschillen

**Kosten**

Bij Heroku zijn er meer opties en daarom zijn de kosten ook hoger. Digital Ocean laat meer over aan de programmeur zelf en daarom kunnen zij de prijzen wat lager houden.

**Server control**

Bij Digital Ocean is de optie er om een VPS te maken, deze optie is er niet bij Heroku.

**Datacenter locaties**

Bij Heroku zijn er maar twee datacenters te vinden en dan is in de US en in europa. Digital Ocean heeft een breeder bezette beschikking over locaties zijn zijn namelijk te vinden in de US, Europa, Asie en in India.

## Conclusie van mijn keuze (in eerste instantie)

Als ik zo naar beide platformen kijken dan haal ik er uit dat er eigenlijk geen foute keuze is. Wel zie ik ook dat Heroku in eerste instantie wat lastiger lijkt om te gebruiken voor mij en zelf wat intimiderend over komt. Dit heeft denk ik voornamelijk te maken met de grote hoeveelheid opties die er is. Digital Ocean ziet er heel makkelijk uit in gebruik. Dat is voor mij iets wat zeker meeweegt. Ondanks dat er iets minder dingen lijken te kunnen met Digital Ocean zijn er nog steeds heel veel dingen mogelijk en zit ik zeker niet verkeerd bij dit platform. Daarom kies ik er voor om Digital Ocean te gebruiken om mijn eerste webapplicatie te deployen.


## Ervaring met DigitalOcean
Na een korte tutorial video die ik was tegen gekomen op de site van DigitalOcean kwam ik al een heel eind. Het proces kwam voornamelijk neer op het linken van je GitHub met je account en vandaar kon je gemakkelijk je webapplicatie hosten. Ik liep wel tegen een probleem aan, eerst kreeg ik een error en kon ik niet deployen. ik had daar even kort wat over opgezocht en kwam er niet direct uit. Gelukkig kon ik aan een vriend vragen of hij wist hoe dit zat en dat bleek hij te weten. Ik moest namelijk nog 1 regel code toevoegen aan mijn server.js bestand. Deze regel: `const port = process.env.PORT || 3000`. Dit is nodig omdat DigitalOcean zijn eigen port nodig heeft om mijn webapplicatie te kunnen hosten. Nadat ik dit probleem had opgelost ging alles prima en was mijn applicatie met een paar minuten live. https://block-tech-rny25.ondigitalocean.app/

In de foto hieronder zie je dat mijn applicatie ook live staat.
![](https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/digitalocean.1.png)

### Environment variables

Bij mijn webapplicatie zit natuurlijk een `.env` file. Hier bevinden zich te wachtwoorden en andere belangrijke dingen die de gebruiker niet mag zien. Deze `.env` staat natuurlijk in een `.gitignore` en daarom is deze niet zichtbaar op mijn github repo. Dit zorgt er natuurlijk ook voor dat de webapplicatie niet werkt, want deze gegevens zijn uiteraard wel nodig. Hier is een handige oplossing voor, namelijk environment variables. Je kan hier de gegevens die normaal in je `.env` staan invullen en op deze manier heeft de hosting service de nodige informatie om de applicatie te kunnen runnen. 

Je ziet in de foto hieronder mijn environment variables.
![](https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/digitalocean.2.png)



### Heroku (conclusie)
Bij het team onderdeel van dit blok heb ik met Heroku gewerkt. En ik kwam er hier eigenlijk al snel achter dat het helemala niet intimiderend is. Ik denk zelf dat ik uiteindelijk langer bezig met geweest met het deployen via digital Ocean dan via Heroku. Dit kwam ook deels door het opzetten van het account van digital Ocean maar toch. 

Heroku werkt in heel veel dingen eigenlijk precies hetzelfde. Je kon wederom gewoon weer connecten via GitHub en op deze manier een specifieke repo koppelen. Ook was het mogelijk om via de CLI te deployen en zelf dit was prima te overzien. Kort gezegd had ik aan het begin even wat meer tijd moten besteden om Heroku te begrijpen en dan had ik het nooit zo intimiderend gevonden.




### Bronnen
* DigitalOcean Blog. (z.d.). Geraadpleegd op 18 mei 2021, van https://www.digitalocean.com/blog/latest-products-and-features-at-digitalocean-april-2021/
* Software deployment. (2021, 13 maart). Geraadpleegd op 18 mei 2021, van https://en.wikipedia.org/wiki/Software_deployment
* DigitalOcean vs Heroku | Which is better? (2021, 14 mei). Back4App Blog. https://blog.back4app.com/digitalocean-vs-heroku/
