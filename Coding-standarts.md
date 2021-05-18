

Anyone can write code that a computer can understand. Good programmers write code that humans can understand.

[Martin Fowler](https://twitter.com/martinfowler/status/1067179181140844544)

Deze quote van Martin Fowler slaat eigenlijk de spijker op zijn kop. Een computer kan code die er niet uit ziet prima begrijpen maar voor een mens is dat een ander verhaal. Nu is het zo dat jij je eigen code misschien nog wel kan begrijpen als het een rommeltje is maar wanneer je gaat samenwerken moeten ook andere mensen jouw code kunnen begrijpen. Dit is dan ook één van de belangrijkste redenen om clean code te schrijven.

Omdat ik aan het begin van dit project nog niet echt bezig was met hoe mijn code er uit zag is het nu handig om even terug te kijken en een aantal dingen te verbeteren.

# Refactor

### 1
**Before**
```JS
app.post('/toevoegen', (req, res) => {
  // console.log(req.body)
  let profile ={firstname: req.body.firstname, lastname: req.body.lastname, leeftijd: req.body.leeftijd, keuken: req.body.keuken}
  users.push(profile)
  res.render('profile', {title: 'succesfully added profile' , profile, editing:true});
});
```

**After**
```JS
app.post('/toevoegen', (req, res) => {
  // console.log(req.body)
  let profile ={firstname: req.body.firstname, lastname: req.body.lastname, leeftijd: req.body.leeftijd, keuken: req.body.keuken}
  users.push(profile)
  res.render('profile', {
    title: 'succesfully added profile' , 
    profile, 
    editing:true});
});
```


