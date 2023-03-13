## Analyseren
Om te beginnen zijn er groepjes gevormd op de opleiding, in deze groep hebben wij geanalyseerd bij dit project om een werkende squad page te bouwen. Er is een workshop gegeven over de verschillen in sorteren / filteren. Hier zijn wij als groep mee aan de slag gegaan. Wij hebben gekeken naar de verschillende manieren van sorteren. Dit hebben wij op een groot vel papier neergezet en gebrainstormd over welke wij toe wilde voegen aan onze squad page.

![IMG_0032](https://user-images.githubusercontent.com/112857190/220988028-86d77ff1-9954-4af6-9043-ae24ebb60cc1.jpeg)

Ik heb er uiteindelijk voor gekozen om meerdere filter opties toe te voegen in mijn website. Ik vond het interessant om mijn klasgenoten te kunnen filteren op afstand van school, reistijd en vervoersmiddel. Met deze filters in mijn achterhoofd ben ik verder gegaan naar de ontwerpfase. 

## Ontwerpen
Voordat ik begin met schetsen ga ik altijd eerst op het internet kijken wat de rest van de wereld al heeft bedacht. Ik probeer een richting te kiezen en vanuit daar mijn concept er in te verwerken. hieronder wat voorbeelden van inspiratie dat ik gevonden heb. 

![image](https://user-images.githubusercontent.com/112857190/220989075-f5289255-d2b5-403f-8913-8c84e291e9c8.png)
![image](https://user-images.githubusercontent.com/112857190/220989424-9979c35c-445a-4d51-97ea-76cbcb1d3f4d.png)

Na het zoeken van inspiratie ben ik begonnen met het schetsen van van mijn website. 

<img width="1035" alt="image" src="https://user-images.githubusercontent.com/112857190/221013765-1d11be5f-a6a4-4de6-bc0d-f076bc80432f.png">

In deze schets heb ik vooral geprobeerd de layout van de website in kaart te brengen. Uiteindelijk ben ik begonnen met het coderen.

## Bouwen 

Tijdens het bouwen van deze website heb ik gebruik gemaakt van Node.JS. De bedoeling dit project was om een squad page te maken waarin de data uit een API komt. Deze is hier te vinden:  http://whois.fdnd.nl/. Door code zoals hieronder beschreven is het mij gelukt data te fetchen uit een JSON bestand.

````
const url = 'https://whois.fdnd.nl/api/v1/squad/'

app.set("view engine", "ejs");
app.set("views", "./views");

app.use(express.static("public"));

app.get('/', function (request, response) {
  console.log(request.query.squad)

  let slug = request.query.squad || 'squad-a-2022'
  let orderBy = request.query.orderBy || 'name' + '&direction=ASC'
  let squadUrl = url + slug + '?orderBy=' + orderBy + '&direction=ASC'

  fetchJson(squadUrl).then((data) => {
    response.render('index', data)
  })
});
````
Hiermee heb ik een loop geschreven die ervoor zorgt dat alle kaartjes gegenereerd worden:

````
<div class="cards-wrapper">
    <div class="cards">
      <% squad.members.forEach(member=> { %>
      <div class="card">
        <a href="<%= " https://github.com/" + member.gitHubHandle %>"
        target="_blank"> <% if (member.avatar) { %>
        <img
          src="<%= member.avatar %>"
          alt="De avatar van <%= member.name %>"
        />
        <% }else{ %>
        <img src="/img/placeholder.jpeg" alt="Placeholder avatar" />
        <% } %>
        <h2 class="name__card">
          <%= member.name %>
          <!-- <%= member.prefix %> -->
          <%= member.surname %>
        </h2>
      </div>
      <% }) %>
      <div class="card placeholder-card"></div>
    </div>
  </div>
````

Mijn ontwerp bestaat uit kaartjes die elkaar wegduwen, dit is met pure CSS gedaan. Dit was een grote uitdaging omdat de kaartjes steeds versprongen naar de volgende regel. In de code hieronder is te zien hoe de kaartjes breder en smaller kunnen worden maar niet kunnen verspringen naar de volgende regel. 

````
.cards {
  position: relative;
  display: flex;
  justify-content: flex-start;
  flex-direction: row;
  align-items: stretch;
  flex-wrap: wrap;
  height: 100%;
  width: 100%;
}
````

````
.card {
  position: relative;
  width: 30%;
  max-width: 49%;
  flex-grow: 1;
  flex-shrink: 1;
  border-radius: 2em;
  overflow: hidden;
  aspect-ratio: 1;
  transition: .6s;
}
````



## Integreren
Aan het einde van deze sprint moesten wij uit alle squad pages een pagina kiezen. Wij konden onze beste elementen samenvoegen tot een uiteindelijke squad page. Dit ging niet zonder problemen. Wij moesten allemaal samenkomen in de repo van Sanne. Hierbij was het problematisch dat de code van iemand anders altijd best lastig is om te begrijpen en dat wij allemaal tegelijk onze code wilden toevoegen aan de repo. Om dit op te lossen zijn wij in verschillende branches gaan werken binnen de repo. Door deze later samen te voegen met pull requests werkte uiteindelijk super goed! 


## Testen 
<img width="497" alt="image" src="https://user-images.githubusercontent.com/112857190/221017332-dbdf91ac-50a7-411d-bcf4-3fe81344a149.png">

Er is nog veel te halen als het gaat om accessibility. Hier ben ik helaas nog niet aan toe gekomen. 

Verder heb ik tests gedaan door klasgenoten naar mijn werk te laten kijken, hier zijn issues uitgekomen en deze heb ik zo veel mogelijk verwerkt in mijn project.

<img width="781" alt="image" src="https://user-images.githubusercontent.com/112857190/224672077-b9bf3e5c-804b-4b24-a8d7-d443d625b17a.png">







