## Week 1

Week 1 van het project heb ik me bezig gehouden met de introductie. Deze introductie had nog niet heel veel te doen met het maken van de app, maar was meer een introductie voor degene nog niet heel veel wisten over het vak of juist voor mensen die even terug moesten komen in het maken/typen van code.

Hierbij was het eindproduct van de week een interactief visitekaartje.

## Week 2

In de tweede week ben ik gestart met het werken aan de eindopdracht. Hierbij was het voor mij belangrijk om een goed overzicht te creëren. Hoe gebruik ik mijn gekozen api? en wat moet er allemaal in de user interface komen? Waren dan ook vragen die ik mijzelf kon stellen.

Hieronder zie je het stukje code dat ik eerst gebruikte om mijn data op te halen uit de api. Na een code review met Melvin raadde hij mij aan om async functies en awaits te gebruiken, hierdoor zou mijn code een stuk overzichtelijker worden.

Dus hier het stukje hoe ik het eerst ophaalde:
```
fetchData()

   function fetchData() {
	
      const url = 'https://quote.api.fdnd.nl/v1/quote/'
      const data = fetch(url)
	.then(response => response.json())
	.then(data => {
	button.addEventListener ('click', () => {
		getQuote(data)
	})
})

}
```

En daarna omgebouwd naar het volgende, ook meteen als een module:

```
/** Fetch data from the API **/

async function getData() {
	
   // API shizzle
   const options = {
     method: 'GET'
     headers: { 'X-Api-Key': '52PGo1SLf0DTCOeeIwkOLA==vn2PBEcplAZg1IJJ'},
   }
   const url = 'https://api.api-ninjas.com/v1/dadjokes?limit=10'
	
   // Get API from url with API key
   const response = await fetch(url, options)
	
   return await response.json()

}

export default getData;
```

En ook heb ik ervoor gezorgt dat van de array die word opgehaald, er een random quote uit word gepakt en ingeladen. 

```
function getQuote(data) {

const name = data.data[Math.floor(Math.random()*data.data.length)].text

console.log(name)

quote.innerHTML = name

}
```

## Week 3

Aan het begin van een nieuwe week realiseerde ik me dat ik toch niet heel tevreden was met de api die ik had gekozen. De quotes die hij teruggaf waren soms een beetje te lang waardoor het niet meer als een quote voelde maar meer als een stukje tekst, en ik kon ook maar 10 quotes per keer ophalen met de api waardoor de random functie niet heel goed werkte en vaak dezelfde quotes terug gaf.

Daarom heb ik een andere api gekozen van api-ninja. De dad joke api, deze was zelf ook iets grappiger en had kortere grappen. Het probleem bleef hierbij wel staan dat ik maar 10 per keer op kon halen maar daar heb ik uiteindelijk wel wat op kunnen vinden. 

Ik heb namelijk twee keer de api call gemaakt om 10 jokes op te halen, en heb deze daarna gecombineerd en gereturned. Niet de meest mooie uitwerking, maar ik moest wat als ik maar 10 jokes tegelijkertijd op mocht vragen.

```
/** Get two arrays with data and combine those **/

async function logData() {

// Get arrays with 10 quotes two times from the api
const quote1 = await getData()
const quote2 = await getData()
	
// Break apart both arrays and return them as a single one

return [...quote1, ...quote2]

}
```

Verder heb ik ook gekeken of ik mijn code iets beter kon ombouwen. Er was bijvoorbeeld in mijn oude code een lelijke fix waarvoor ik een lege `let data = ''` gebruikte om op te lossen dat een functie het `data` attribuut niet kon vinden. Door te focussen op het slimmer schrijven van mijn functies en elke functie te richten op een bepaalde taak heb ik wat code kunnen verwijderen waaronder ook het weghalen van dat lege variabel.