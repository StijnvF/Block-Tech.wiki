# Deployment

Het deployen van een applicatie zijn alle activiteiten die nodig zijn om de applicatie beschikbaar te maken voor ons. 

## Hosting service

Ik heb naar twee hosting services gekeken. Bij Heroku vond ik het er in eerste instantie wat intimiderend uitzien. Maar ik had vernomen van wat mensen dat het niet heel lastig zou zijn om met Heroku aan de slag te gaan. Uiteindelijk was dit inderdaad niet heel moeilijk.

Ik heb ook gekeken naar DigitalOcean en dit was eigenlijk nog simpeler. In eerste instantie dacht ik alleen dat ik hier voor moest betalen maar nadat ik mij had aangemeld voor de GitHub student pack was dit niet meer nodig.

## Ervaring met DigitalOcean
Na een korte tutorial video die ik was tegen gekomen op de site van DigitalOcean kwam ik al een heel eind. Het proces kwam voornamelijk neer op het linken van je GitHub met je account en vandaar kon je gemakkelijk je webapplicatie hosten. Ik liep wel tegen een probleem aan, eerst kreeg ik een error en kon ik niet deployen. ik had daar even kort wat over opgezocht en kwam er niet direct uit. Gelukkig kon ik aan een vriend vragen of hij wist hoe dit zat en dat bleek hij te weten. Ik moest namelijk nog 1 regel code toevoegen aan mijn server.js bestand. Deze regel: `const port = process.env.PORT || 3000`. Dit is nodig omdat DigitalOcean zijn eigen port nodig heeft om mijn webapplicatie te kunnen hosten. Nadat ik dit probleem had opgelost ging alles prima en was mijn applicatie met een paar minuten live. https://block-tech-rny25.ondigitalocean.app/

### environment variables

Bij mijn webapplicatie zit natuurlijk een `.env` file. Hier bevinden zich te wachtwoorden en andere belangrijke dingen die de gebruiker niet mag zien. Deze `.env` staat natuurlijk in een `.gitignore` en daarom is deze niet zichtbaar op mijn github repo. Dit zorgt er natuurlijk ook voor dat de webapplicatie niet werkt, want deze gegevens zijn uiteraard wel nodig. Hier is een handige oplossing voor, namelijk environment variables. Je kan hier de gegevens die normaal in je `.env` staan invullen en op deze manier heeft de hosting service de nodige informatie om de applicatie te kunnen runnen. 

Je ziet in de foto hieronder mijn environment variables.
![](https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/digitalocean.2.png)



### heroku verder vergelijken --> waarom intimiderend of dus juist niet


![](https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/digitalocean.1.png)



![](https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/72bd2f14-1db1-4e37-a5a1-8f71e4e1994b_latest-at-do-blog-img.jpeg)

### Bronnen
* DigitalOcean Blog. (z.d.). Geraadpleegd op 18 mei 2021, van https://www.digitalocean.com/blog/latest-products-and-features-at-digitalocean-april-2021/
* Software deployment. (2021, 13 maart). Geraadpleegd op 18 mei 2021, van https://en.wikipedia.org/wiki/Software_deployment
