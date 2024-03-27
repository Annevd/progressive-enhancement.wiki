Welcome to the progressive-enhancement wiki!

# Carrousel

## 1. Beschrijving
** Beschrijf in eigen woorden wat dit component is, en wat de _core functionaliteit_ is. Gebruik de demo video om een idee te krijgen:**

De _core funtionaliteit_ bij deze carrousel is het scrollen door een rij van articles of andere elementen. Als _enhancements_ heb je bijvoorbeeld de `scroll snap` en de knoppen om de carrousel daarmee te besturen.

## 2. Schets
**2. Schets het component en de interactie:**

![IMG_9410](https://github.com/Annevd/progressive-enhancement/assets/144004647/b1039755-639f-4952-86fa-86ceafe2eae5)

## 3. HTML
**Laag 1: Onderzoek welke HTML je voor de _core functionaliteit_ nodig hebt, maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse):**

Aan de hand van Krijn's workshop hebben wij de html opgedeeld in een `<section>` met `<article>`'s met daarin `<blockquotes>`. Overigens denk ik dat je in plaats van `<section>` ook een `<ul>` had kunnen gebruiken met `<li>`'s.

**Dit is de HTML:**
```HTML
<section>
	<article>
		<blockquote>“Websites leren bouwen, én praktijkervaring opdoen?”</blockquote>
	</article>
	
	<article>
		<blockquote>“FDND is de enige HBO-opleiding voor Frontend Development in Nederland, in twee jaar stomen wij jou klaar voor het werkveld”</blockquote>
	</article>
	
	<article>
		<blockquote>“Je werkt bij ons aan échte projecten voor échte opdrachtgevers”</blockquote>
	</article>
	
	<article>
		<blockquote>“In het studiomodel werken studenten onder begeleiding van coaches en experts uit het vakgebied aan praktijkgerichte opdrachten”</blockquote>
	</article>
	
	<article>
		<blockquote>“Bij FDND leer je websites bouwen en andere belangrijke skills die jij in de praktijk toe kan passen”</blockquote>
	</article>
	
	<article>
		<blockquote>“Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5”</blockquote>
	</article>
</section>
<button>Vorige</button>
<button>Volgende</button>
```

## 4. HTML test 
**Test deze HTML versie op verschillende browsers en devices.:**

Ik heb de HTML getest in Firefox en dit zag er uit zoals het zou moeten.

## 5. CSS
**Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en @supports:**

Ik heb alle basic CSS toegevoegd aan de elementen. Het belangrijkste zoals `display: flex;`, `scroll-snap-type` en `overflow: auto` op de `<section>` en `scroll-snap-align: center` op de `<articles>`.

Om de scrollbar weg te halen op browsers waar het ondersteund wordt gebruik ik `@supports`:
```CSS
@supports(scrollbar-width: none) {
	section {
		scrollbar-width:none;
	}
}
```

## 6. CSS test
**Test deze “enhanced” versie op verschillende browsers en devices:**

Ik heb deze versie getest op Firefox en Chrome en het werkt zoals het zou moeten. Je kan scrollen door te swipen en de scroll snap werkt ook.

## 7. Extra CSS & Js
**Laag 3 en verder: Voeg eventueel meer CSS & JS toe, aan de hand van MDN, CanIUse, @supports en feature detection:**

Om ervoor te zorgen dat je ook op de knoppen kan klikken om door de articles te scrollen heb ik gebruik gemaakt van Javascript.

**Eerst maak ik variabele aan om de knoppen en carousel te selecteren:**
```JS
const prevButton = document.querySelector(".container button:first-of-type")
const nextButton = document.querySelector(".container button:nth-of-type(2)")
const carrousel = document.querySelector(".container section")
```

**Vervolgens geef ik beide knoppen een 'click' eventlistener:**
```JS
prevButton.addEventListener('click', function() {		
})

nextButton.addEventListener('click', function() {
})
```

**Tot slot maak ik gebruik van de `scrollBy` functie:**
```JS
prevButton.addEventListener('click', function() {
	carrousel.scrollBy({
		left: -carrousel.offsetWidth,
		behavior: 'smooth'
        })
})

nextButton.addEventListener('click', function() {
	carrousel.scrollBy({
		left: carrousel.offsetWidth,
		behavior: 'smooth'
        })
})
```

De `scrollBy` functie scrollt de geselecteerde carrousel een aantal aangegeven breedte. 
De `left` property in de scrollBy functie specificeert de hoeveelheid die het horizontaal moet scrollen.

De `offsetWidth` property geeft de breedte van het carrousel element terug, inclusief padding, border en scrollbar. Deze wordt dan gebruikt om te bepalen hoeveel er gescrollt moet worden. De negatieve waarde wordt gebruikt om naar links te scrollen, en de positieve waarde om naar rechts te scrollen.

## Enhanced test
**Test deze “enhanced” versie(s) op verschillende browsers en devices:**

Ik heb deze versie getest op Chrome en Firefox en het werkt zoals het zou moeten. Je kan swipen en klikken op de knoppen om door de carrousel heen te gaan. Ook de scrollbar is weg op deze versies van Chrome en Firefox door de `@supports` query.

### Bronnen 

- [scrollBy()](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollBy)