

# MongoDB
Voor dit project heb ik gebruik gemaakt van MongoDB, en dan specifiek MongoDB Atlas. Dit is een database die niet lokaal is op mijn computer. Het is een globale cloud database voor veel verschillende applicaties.


## Mijn 'profile' collection
Wanneer je een database hebt gecreeerd met MongoDB dan kun je deze wellicht invullen als je andere gebruikers zou willen ophalen dan dat gene wat je invult in de form van 'create'.

```JS
_id: objectId(" ") //<-- Deze krijg je gratis van MongoDB
firstname: " "
lastname: " "
leeftijd: " "
keuken: " "
```

Je kan de informatie die je wilt toevoegen aan de database handmatig invullen, maar je kan ook een .json bestand uploaden naar de database. Als je er voor zorgt dat de data op deze manier is gestructureerd dan zouden beide manieren moeten werken.
### Bronnen
* Managed MongoDB Hosting | Database-as-a-Service. (z.d.). MongoDB. Geraadpleegd op 27 mei 2021, van https://www.mongodb.com/cloud/atlas