### Week 1
Voor het vak Human Centered Design ben ingedeeld in groep twee. Dit houdt in dat ik een applicatie moet ontwerpen voor Larissa. Larissa is blind, dus maakt zij gebruik van een screen reader en een brailleregel. Voordat ik ben begonnen met het verzinnen van een concept, heb ik eerst onderzoek gedaan naar wat een screen reader en een brailleregel precies is.

Een screen reader maakt het mogelijk dat blinde/slecht ziende mensen het web kunnen gebruiken. Een screen reader leest in principe aan de gebruiker voor, wat hij in de browser tegen komt. De screen reader is te besturen met de tab toets en de pijltjes op je toetsenbord. Het is van groot belang dat je semantische juiste code schrijft, zodat de gebruiker weet waar hij aan toe is. Zo is het bijvoorbeeld bij een image niet slim om de alt text weg te laten. Wanneer je dit doet, leest de screen reader de src van de afbeelding en dit is natuurlijk niet wenselijk. Wat je wel kan doen is de image een waardevolle alt text mee te geven, zodat de gebruiker weet wat er in de afbeelding gebeurd. Je zou er ook voor kunnen kiezen om een lege alt text mee te geven. In dit geval wordt de afbeelding overgeslagen door de screen reader. 

Zo zijn er nog talloze voorbeelden die ik hoogstwaarschijnlijk de aankomende drie weken ga tegen komen.

Vanwege de vage opdrachtomschrijving liep ik de eerste dag een beetje vast. De opdrachtomschrijving mist naar mijn idee veel informatie waardoor ik niet echt weet waar ik moet beginnen. Koop gaf zelf aan dat het voor nu handig is om een aantal vragen op te stellen die ik morgen aan Larissa kan voorleggen.

vragenlijst:
- Hoe ziet jouw trainingsprogramma eruit?
- Wat is voor jouw het belangrijkst tijdens het gebruik van een screen reader?
- Van welke informatie moet het trainingsprogramma voorzien?

Ik vandaag nog wel een tabel gemaakt en getest met een screen reader. Het werken met een screen reader viel me zwaar tegen en als ik eerlijk ben weet ik nog steeds niet hoe het precies werkt. th staat voor 'table head' en td staat voor 'table data'. Ik heb een scope aan de th's toegevoegd, zodat de screen reader herkent welke td bij welke th hoort. Dit maakt voor de gebruiker duidelijk bij welk onderwerp een bepaalde td hoort.

``` js
<table>
	<tr>
		<th scope="col">Oefening:</th>
		<th scope="col">herhalingen:</th>
		<th scope="col">Series:</th>
		<th scope="col">gewicht:</th>
	</tr>
	<tr>
		<td>Push up</td>
		<td>15 keer</td>
		<td>3 keer</td>
		<td>lichaamsgewicht</td>
	</tr>
</table>
```

Nu de tabel stond was het tijd om het te gaan testen met de screen reader. Dit is by far de meest frustrerende ervaring die ik heb gehad op het web. Na veel gezocht en geprobeerd te hebben ben ik er nog steeds niet achter hoe ik met mijn de screen reader bij de tabel kom. Ik ga vandaag aan Larissa vragen of zij mij kan uitleggen hoe ik dit moet doen.

Ik ben wel één of twee keer 'per ongeluk' in de tabel gekomen met de screen reader. Toen viel mij op dat het niet duidelijk was welke data bij welke oefening hoort. Dit heb ik opgelost door van iedere oefening een th te maken en hieraan een scope = row mee te geven. Zo is het voor de gebruiker duidelijk welke data hoort bij welke oefening.

``` js
<table>
	<tr>
		<th scope="col">Oefening:</th>
		<th scope="col">herhalingen:</th>
		<th scope="col">Series:</th>
		<th scope="col">gewicht:</th>
	</tr>
	<tr>
		<th scope="row">Push up</th>
		<td>15 keer</td>
		<td>3 keer</td>
		<td>lichaamsgewicht</td>
	</tr>
</table>
```

Nu heb ik voornamelijk heel veel vragen en weet ik niet zo goed wat ik moet doen. ik denk dat het verstandig is om te wachten op Larissa en dan kennis te maken.

Larissa (kennismaking/test 1) notities:

- Visuele aspecten implementeren. Kan als fijn ervaren worden
- Kan met screen reader alles bedienen in principe
- Gebruikt uitsluitend de screen reader
- Normaal font gebruiken (zo simpel mogelijk)
- 6 keer in de week sporten tijdens trainingsperiode (soms 2 x per dag)
- Voornamelijk baan training en kracht training 
- Training peeks
- Week micro details uitschrijven
- Input geen behoefte aan
- Maandag en donderdag krachttraining 
- Na afloop van training opschrijven wat je hebt gedaan 
- Erg praktisch gericht
- Jaar kalender is behoefte naar
- Oranje lievelingskleur
- JAWS screen reader 
- Claire als stem
- Nederlands
- Alles groot maken, grote font size gebruiken
- Niet te veel tegelijkertijd 
- Vooral a of buttons gebruiken 
- Tab index gebruiken 

De kennismaking/eerste test was erg nuttig en interessant. Het is mij veel duidelijker wat Larissa haar behoeftes zijn. Ik heb tijdens het testen aantekeningen gemaakt, zodat ik hier naar kan kijken tijdens het ontwikkelen van de applicatie voor Larissa. het was ook er interessant om te zien hoe zij navigeert op het web. Je ziet, zelfs na al haar ervaring, dat ze redelijk veel struggled om bepaalde dingen te vinden. Dit heeft mij wel extra gemotiveerd om een bruikbare app te maken voor Larissa.

Volgende week ga ik aan de slag met alles wat ik heb meegenomen uit deze meeting.

Op basis van alle feedback die ik gekregen heb tijdens de test, heb ik de structuur van de app geschetst. Op het eerste scherm krijgt Larissa de keuze uit een jaartal en een maand. Wanneer Larissa een keuze heeft gemaakt komt ze op de tweede pagina.

<img src='https://github.com/samclarkb/human-centered-design-2122/blob/main/images/lowFi1.png' width='300px' />

Op dit scherm kan Larissa kiezen uit een specifieke dag. Door op een specifieke dag te klikken wordt Larissa geleidt naar een detail pagina van die dag.

<img src='https://github.com/samclarkb/human-centered-design-2122/blob/main/images/lowFi2.png' width='300px' />

Op deze pagina ziet Larissa het uitgeschreven trainingsprogramma van die specifieke dag.

<img src='https://github.com/samclarkb/human-centered-design-2122/blob/main/images/lowFi3.png' width='300px' />

### Week 2

Op koningsdag was ik vrij en die dag daarna was ik redelijk brak, dus ik heb deze week weinig aan HCD gewerkt. Ik heb mijn applicatie gelukkig wel kunnen testen met Larissa. Uit deze test zijn weer wat bevindingen gekomen:
- recente datum beginnen 
- Lang aanpassen
- Meer contrast 
- Tabel werkt niet col=row
- Terug navigatie 
- Zoekfunctie specifi
- Grapjes maken via de screenreader 
- Grap aan de hand van hoeveel ze heeft gedaan

### Vakantie week

Omdat ik vorige week weinig aan HCD heb gewerkt, heb ik het een en ander in de vakantie gedaan.

Ik heb vorige week het idee bedacht om op basis van de input van Larissa, een bericht te laten afspelen. Omdat Larissa vol met humor zit, leek mijn dit een leuk idee. Ik schat Larissa in dat zij wel tegen wat hardere grapjes kan. De onderstaande code leek voor mij erg logisch, maar helaas gebeurt er vrij weinig. Hij reageert niet op de ingevoerde input, hij voert constant het laatste statement uit

```js
const saveFormInput = () => {
	let input = document.getElementById('input')
	if (input.value.lenght > 10) {
		document.getElementById('result').textContent =
			'Notities van training: ' + input.value + ' Larissa, je had beter thuis kunnen blijven'
	} else if (input.value.lenght > 20) {
		document.getElementById('result').textContent =
			'Notities van training: ' +
			input.value +
			' Larissa, zo komt die tweede gouden plak er niet hoor'
	} else {
		document.getElementById('result').textContent =
			'Notities van training: ' + input.value + ' Dit lijkt er meer op'
	}
}
```

Wanner ik input.value.lenght log naar de console geeft hij undefined aan. Ik heb geen idee waarom. Ik ben hier in de vakantie helaas niet uitgekomen. Ik parkeer dit probleem even en ik vraag om hulp zodra ik weer op school ben.

Tijdens het bekijken van het beoordelingsformulier kwam ik erachter dat ik nog niet echt 'nonsense' heb toegevoegd aan de applicatie. Ik ben op het idee gekomen om mijn CSS to the rescue toe te voegen aan de resultaten pagina. Dit is natuurlijk nonsense, omdat Larissa dit nauwelijks of niet zal zien. 

<img src='https://github.com/samclarkb/human-centered-design-2122/blob/main/images/nonsense.png' width='600px'/>

Larissa gaf ook aan terug te willen kunnen naar de vorige pagina. Ik heb dit toegepast door back buttons toe te passen op iedere pagina behalve op index.html. Om het principe ignore conventions nog verder uit te breiden heb ik de back button onderaan de pagina gezet. Daarbuiten denk ik ook dat het Larissa goed zal doen. Larissa komt natuurlijk voor bepaalde content op een pagina, dus is het naar mijn mening niet logisch om de back button bovenaan te zetten.

<img src='https://github.com/samclarkb/human-centered-design-2122/blob/main/images/backButton.png' width='600px'/>

Added more nonsense:

Larissa ziet dit natuurlijk nauwelijks tot niet, maar ik denk dat ze de humor ervan zeker kan waarderen. Het uiterlijk van de back button heb ik compleet veranderd. De letters staan ver uit elkaar, het woord staat op zijn kop, het staat ergens random op de pagina en het is bijna onzichtbaar. Daarnaast roteert de knop als een malle wanneer je erop focust.

<img src='https://github.com/samclarkb/human-centered-design-2122/blob/main/images/backButton1.1.png' width='600px'/>

Zodra je focust op de resultaten van de input, wordt de tekst daarvan onzichtbaar gemaakt. Voor Larissa maakt dit natuurlijk niet uit.

<img src='https://github.com/samclarkb/human-centered-design-2122/blob/main/images/resultsBlur.png' width='600px'/>

Larissa gaf tijdens de vorige test ook aan dat ze het fijn zou vinden om vanuit de home pagina gelijk naar een specifieke datum te navigeren. Dit heb ik toegepast door bovenaan de pagina een formulier toe te voegen waar Larissa naar een specifieke datum kan navigeren.

``` html
<form action="day.html">
	<label tabindex="0" for="specific">Navigeer naar een spcifieke datum</label>
	<input required name="specific" type="date" />
	<button type="submit">zoek</button>
</form>

```

### Week 3
Dit is de laatste week van het project. De test is deze week ook op woensdag in plaats van op donderdag. Woensdag zal mijn focus liggen om de laatste dingetjes toe te voegen voor de laatste test met Larissa. Donderdag zal ik de tijd nemen om van de bevindingen een rapport/advies te schrijven.

Lotte (klasgenoot) wees mij erop dat Larissa het fijn vind als zij gelijk naar haar ingevoerde tekst wordt genavigeerd, wanneer zij iets in het textarea heeft geschreven. Ik heb de focus method toegevoegd aan het element waar Larissa naar genavigeerd wil worden. Ik heb dit toegepast binnen de click eventListener, zodat wanneer Larissa klikt op _opslaan_ ze genavigeerd wordt naar de tekst.

```js
feedback.focus()
```

Ik ben vandaag (woensdag) naar Daan gelopen om te vragen of hij mij kon helpen met de functie waar ik in de vakantie niet uitkwam. Blijkbaar had ik length verkeerd geschreven, Ik schreef lenght in plaats van length. Redelijk dom, maar ik ben blij dat de functie het nu doet. Wanneer Larissa minder dan 75 characters invoert, wordt Larissa meteen geleid naar de tekst 'Larissa, je had deze dag beter thuis kunnen blijven'. Wanneer Larissa tussen de 75 en 150 characters invoert, wordt Larissa geleid naar de tekst 'Larissa, zo komt die tweede gouden plak er niet hoor'. En heeft Larissa meer dan 150 characters ingevoerd, dan wordt ze geleid naar 'De resultaten zijn nog niet om naar huis te schrijven, maar het is meer dan ik gewend ben van je'

```js
const saveFormInput = () => {
	let input = document.getElementById('input')
	let resultaten = document.getElementById('result')
	let feedback = document.getElementById('feedback')

	if (input.value.length > 0 && input.value.length < 75) {
		feedback.textContent = ' Larissa, je had deze dag beter thuis kunnen blijven '
		resultaten.textContent = input.value
	} else if (input.value.length > 75 && input.value.length < 150) {
		feedback.textContent = ' Larissa, zo komt die tweede gouden plak er niet hoor'
		resultaten.textContent = input.value
	} else {
		feedback.textContent =
			' De resultaten zijn nog niet om naar huis te schrijven, maar het is meer dan ik gewend ben van je '
		resultaten.textContent = input.value
	}
	feedback.focus()
}
```

Bevindingen finale test:
- zowel terugknop naar home als naar de maand op de pagina van een specifieke dag
- Radio buttons op de home pagina veranderen naar a elementen, zodat het navigeren makkelijker gaat 
- Op de home pagina de twee verschillende filters beter onderscheiden
- De tabel zo maken dat Larissa weet welke dag ze geselecteerd heeft

ps: Ze vond het grapje op basis van haar ingevoerde tekst erg grappig

Omdat ik na de laatste test nog een volledige dag had om eraan te werken, heb ik alle vier de opmerkingen van Larissa verwerkt in het eindproduct. Ik ben begonnen met het toevoegen van een extra terugknop op de pagina waar Larissa haar trainingsresultaten kan terugkijken en invullen. Ik heb simpelweg een extra a toegevoegd die beschikt over een href link die naar de home pagina navigeert.

Vervolgens heb ik op de home pagina alle radio buttons vervangen door a elementen. Larissa gaf aan tijdens de test dat ze het verwarrend vind om binnen met te pijltjes te navigeren. Daar geef ik haar groot gelijk in, zeker als je nagaat dat de rest van de app te navigeren valt met de tab toets. Dit is de reden waarom ik de radio buttons heb vervangen met a elementen.

Ik merkte dat Larissa de draad soms een beetje kwijt was op de home pagina. Dit kwam doordat er erg weinig context werd gegeven op de home pagina. Ik heb geprobeerd om meer context te geven door middel van tekst.

<img src='https://github.com/samclarkb/human-centered-design-2122/blob/main/images/context.png' width='650px' />

Tot slot heb ik het tabel. Tijdens het testen kreeg Larissa niet te horen op welke kolom zij zich bevond. Dit vond ik apart, omdat ik wel een scope op de th elementen had toegevoegd. Scope zorgt ervoor dat de screenreader voorleest op welke kolom en/of rij de gebruiker zich bevindt. Na het kijken van een filmpje van Leonie Watson over accessibility kwam ik erachter dat je binnen een tabel de alt, option en de pijltjes toetsen moet gebruiken om de juiste data te horen te krijgen. Dit komt doordat je op een td element niet kunt tabben. Na het kijken van het filmpje heb ik het tabel getest met de alt, option en pijltjes toetsen en toen werkte het tabel naar behoren. Ik heb boven het tabel gezet dat Larissa deze toetsen moet gebruiken om te kunnen navigeren binnen het tabel.





