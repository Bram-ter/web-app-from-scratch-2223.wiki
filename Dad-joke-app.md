## Week 1

Week 1 van het project heb ik me bezig gehouden met de introductie. Deze introductie had nog niet heel veel te doen met het maken van de app, maar was meer een introductie voor degene nog niet heel veel wisten over het vak of juist voor mensen die even terug moesten komen in het maken/typen van code.

Hierbij was het eindproduct van de week een interactief visitekaartje.

## Week 2

In de tweede week ben ik gestart met het werken aan de eindopdracht. Hierbij was het voor mij belangrijk om een goed overzicht te creëren. Hoe gebruik ik mijn gekozen api? en wat moet er allemaal in de user interface komen? Waren dan ook vragen die ik mijzelf kon stellen.

Hieronder zie je het stukje code dat ik eerst gebruikte om mijn data op te halen uit de api. Na een code review met Melvin raadde hij mij aan om async functies en awaits te gebruiken, hierdoor zou mijn code een stuk overzichtelijker worden.

Dus hier het stukje hoe ik het eerst ophaalde:
```js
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

```js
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

```javascript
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

```js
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

### Vakantie dingen

Ik heb gewerkt aan het opdelen van mijn al geschreven code in modules. Ik vond het in het begin moeilijk om uit te vogelen hoe ik ze moest exporteren, en hoe dat werkte voor meerdere functies. Ook heb ik routes aangemaakt en heb ik hier het systeem van de views gekozen. Hieronder kan je zien hoe ik het nu heb staan. Doormiddel van een map met stukjes html in de root kan ik bij elke hash nieuwe html inladen in mijn `router-view`.

```js
/* Routing */
function onRouteChange() {
 const hash = window.location.hash
 const routerView = document.getElementById("router-view")
 const heading = document.querySelector('h1')

 if(window.location.hash == '' ){
  window.location.hash = '#home'
 }

 if (!(routerView instanceof HTMLElement)) {
  throw new ReferenceError("No router view element available for rendering")
 }

 switch (hash) {

  case "#home":
  fetch('pages/home.html')
  .then((response) => response.text())
  .then(html => routerView.innerHTML = html)
 break;

 case "#search":
  fetch('pages/search.html')
  .then((response) => response.text())
  .then(html => routerView.innerHTML = html)
 break;

 default:
  heading.innerHTML = "Hmm... We can’t find that joke"
 break;

 }
 
}

window.addEventListener("hashchange", onRouteChange)

export default onRouteChange;
```

In het weekend heb ik ook geprobeerd vorm te geven aan mijn meerdere states. Hiervoor heb ik bij het laden van een quote een loading state gemaakt. 

```js
/** Different states **/
export function startLoading() {
 const heading = document.querySelector('h1')

 heading.innerHTML = "A bad joke is on it's way!"
 heading.classList.toggle("disabled")
}

export function disableElement() {
 const button = document.querySelector('button')

 button.setAttribute("disabled", true)
 button.innerHTML = 'Loading bad joke'
}

export function stopLoading() {
 const button = document.querySelector('button')
 const heading = document.querySelector('h1')
  
 button.removeAttribute("disabled")
 button.innerHTML = 'Get a bad joke!'
 heading.classList.toggle("disabled")
}
```

Met de volgende code heb ik verschillende van mijn loading state gemaakt. Eerst heb ik de `startLoading()` functie gemaakt om er voor te zorgen dat de `h1` een andere tekst en styling krijgt, een disabled styling. Daarna de `disableElement()` functie om de button disabled te maken, en dus aa te geven dat hij dus niet meer gebruikt kan worden. Als laatste een functie om de andere twee weer te overschrijven aan het einde de `stopLoading()` functie. 

## Week 4

In de laatste week kwam ik er achter dat ik weer mijn code om wilde gaan gooien. Na een pier review met Danian kwam ik erachter dat bij elke druk op mijn *get a random dadjoke* button een api call deed. Dit is niet een hele mooie manier en is het ook logischer om 1 keer een api call te maken waarbij hij de data onthoud en daar een random joke uitpakt. Daarom heb ik meeste van mijn modules opnieuw opgebouwd.

```js
/** Fetch data from the API **/
async function getData() {
 try {
	// API shizzle
	const options = {
	 method: 'GET',
	 headers: { 'X-Api-Key': '52PGo1SLf0DTCOeeIwkOLA==vn2PBEcplAZg1IJJ'},
	}
	const url = 'https://api.api-ninjas.com/v1/dadjokes?limit=10'
	
	// Fetch API from url with API key
	const response = await fetch(url, options)
	
	// Get response as json
	const data = await response.json();
	
	// Merge both arrays into one
	const combinedData = data.concat(data);
	
	// Stringify otherwise it gives back the objects.
	const stringifiedData = JSON.stringify(combinedData);
	
	// Set the item to the local storage
	sessionStorage.setItem('dadJokes', stringifiedData);
	console.log('Data stored in session storage successfully!');
 } 

 catch (error) {
	console.error(error);
	heading.innerHTML = "Hmm... We can’t find that joke"
 }
}

export default getData;
```

Dit is dezelfde manier als hoe ik eerst mijn api call deed. Wat ik eerst anders deed was de api call verwerken in een `click` event op de button waardoor hij dus elke keer een array met jokes op zou halen bij een klik op de knop. Wat ik nu anders heb gedaan is dat hij de functie meteen bij het openen van de pagina aanspreekt in de `main.js` en stopt hij de `response.json` in de sessionStorage zodat hij deze later weer kan gebruiken. Ik hoef hiermee dus maar 1 keer een api call te doen.

```js
/** Randomizer array gotten from the api **/
export function parseSession() {
 // Get the array from session storage
 const combinedArray = sessionStorage.getItem('dadJokes')

 // Parse the JSON string back into an JavaScript object
 const parseArray = JSON.parse(combinedArray);

 return parseArray
}

export function makeRandom() {
 const gottenArray = parseSession()

 // Get the array and randomize it into a number
 const randomizer = Math.floor(Math.random() * gottenArray.length);

 // Get that number and get the string value
 const randomizeArray = gottenArray[randomizer.toString()];

 // Take the random number and get the key value from it
 const dadJoke = randomizeArray.joke

 console.log(dadJoke)

 return dadJoke
}

export async function TitleToJoke() {
 const heading = document.querySelector('h1')

 // Change HTML element to the randomized array
 heading.innerHTML = makeRandom()

 stopLoading()
}
```

Om de data uit de `sessionStorage` te gebruiken heb ik de volgende functies geschreven. Als eerste heb ik een een functie gemaakt die de data uit de sessionStorage weer terug zou geven als een array. Hierna heb ik een `makeRandom()` geschreven die hetzelfde doet als zijn naam voor staat, hij maakt zorgt ervoor dat er een random joke uit de array word gekozen. Als laatste heb ik een andere functie die de random joke in de `h1` invoert. 

## Waar ben ik niet aan toe gekomen/is niet gelukt?

Omdat ik er plotseling achter was gekomen dat ik mijn random button verkeerd had gebouwd, heb ik toch besloten om mij te focussen op het beter bouwen van deze feature. Hierdoor heb ik een aantal dingen niet kunnen doen.

- Mijn zoekpagina verder uitwerken met een werkende zoekfunctionaliteit.
- Zorgen dat de lijst op de search pagina niet mee word genomen naar andere routes.
- De ul waar de quotes in komen, nesten in een ander element met een mooie titel erbij.

```js
// export function searchInput() {
 // const gottenArray = parseSession()
 // const searchJoke = document.getElementById("search").value;  

 // const index = gottenArray.findIndex(obj => obj.joke === searchJoke);

 // if (index !== -1) {
 // console.log(`Found joke at index ${index}`);
 // } else {
 // console.log(`Joke not found in array`);
 // }
// }
```

Ik heb het bovenstaande stukjes gekregen door hulp van de AI in te schakelen. Dit om een beetje een idee te krijgen hoe ik het eventueel aan zou kunnen pakken. 

Verder heb ik de map functie van hieronder werkend gekregen maar niet goed genoeg uit kunnen werken zodat hij "bug vrij" is. 

```js
export function printItems() {
 const gottenArray = parseSession()
 const ul = document.createElement('ul') 

 const mapJokes = gottenArray.map(joke => {
  const li = document.createElement('li')
  li.innerText = joke.joke;
  return li
});

ul.append(...mapJokes);
document.body.appendChild(ul);
}
```