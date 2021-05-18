

Anyone can write code that a computer can understand. Good programmers write code that humans can understand.

[Martin Fowler](https://twitter.com/martinfowler/status/1067179181140844544)

Deze quote van Martin Fowler slaat eigenlijk de spijker op zijn kop. Een computer kan code die er niet uit ziet prima begrijpen maar voor een mens is dat een ander verhaal. Nu is het zo dat jij je eigen code misschien nog wel kan begrijpen als het een rommeltje is maar wanneer je gaat samenwerken moeten ook andere mensen jouw code kunnen begrijpen. Dit is dan ook één van de belangrijkste redenen om clean code te schrijven.

Omdat ik aan het begin van dit project nog niet echt bezig was met hoe mijn code er uit zag is het nu handig om even terug te kijken en een aantal dingen te verbeteren.

# Refactor

### Refactor 1
**Before**
```JS
app.post('/toevoegen', (req, res) => {
  let profile ={firstname: req.body.firstname, lastname: req.body.lastname, leeftijd: req.body.leeftijd, keuken: req.body.keuken}
  users.push(profile)
  res.render('profile', {title: 'succesfully added profile' , profile, editing:true});
});
```

**After**
```JS
app.post('/toevoegen', (req, res) => {
  let profile ={firstname: req.body.firstname, lastname: req.body.lastname, leeftijd: req.body.leeftijd, keuken: req.body.keuken}
  users.push(profile)
  res.render('profile', {
    title: 'succesfully added profile' , 
    profile, 
    editing:true});
});
```
Bij de res.render in mijn server.js geef ik wat dingen mee. eerst stonden deze allemaal achter elkaar wat het onoverzichtelijker maakt. Nu ik een aantal enters heb gebruikt kan ik meteen zien wat waar bij hoort.

### Refactor 2
**Before**
```JS
app.get('/profile', (req, res) => {
  res.render('profile', {loggedIn: true, username: 'WoeStijn', users}); 
});
```
**After**
```JS
app.get('/profile', (req, res) => {
  res.render('profile', {users});
});
```
Op sommige plekken had ik nog wat code staan die ik niet meer gebruikte of nooit had gebruikt. Dit heb ik dus verwijdert. Als ik deze code ooit nog nodig zou hebben staat dit natuurlijk ook nog op mijn GitHub.

### Refactor 3
**Before**

![](https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/Screen%20Shot%20Refactor%203%20before.png)

**After**

![](https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/Screen%20Shot%20Refactor%203%20after.png)

Voor geen duidelijke reden waren de tabjes in dit bestand helemaal naar rechts geschoven, hierdoor verloor ik het overzicht makkelijker. Dit heb ik in zijn geheel terug geschoven en nu is het weer veel beter te volgen.

### Refactor 4
**Before**
```JS
app.post('/profile', (req, res) => {
  let profile ={firstname: req.body.firstname, lastname: req.body.lastname, leeftijd: req.body.leeftijd, keuken: req.body.keuken}
  users.push(profile)
  res.render('profile', {title: 'succesfully added profile' , profile, editing:true});
});
```

**After**
```JS
app.post('/toevoegen', (req, res) => {
  let profile ={firstname: req.body.firstname, lastname: req.body.lastname, leeftijd: req.body.leeftijd, keuken: req.body.keuken}
  users.push(profile)
  res.render('profile', {title: 'succesfully added profile' , profile, editing:true});
});
```
Ik heb vaak moeite met de namen van mijn variabelen, Nu kwam ik er ook achter dat ik dezelfde naam had gebruikt voor 2 verschillende dingen. Hierdoor begreep ik ook even niet meer wat ik aan het doen was. Dit heb ik natuurlijk meteen veranderd. Je ziet dat ik hier de Profile in mijn app.post heb veranderd naar toevoegen. Dit omdat dit niet dezelfde Profile is die je later ook ziet terug komen.

### Refactor 5

Als het om commenten gaat moet ik hier voor mijzelf nog een goede standaard in vinden. Soms comment ik juist bij elk klein dingetje, en een andere keer comment ik bij maar één ding op een hele pagina. Ik moet mijzelf gaan aanleren dat ik comments gebruikt bij dingen die redelijk 'lastig' zijn en wat uitleg kunnen gebruiken.

