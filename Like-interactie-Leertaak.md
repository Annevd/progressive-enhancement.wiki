## 1. Beschrijving

**Beschrijf in eigen woorden wat dit component is, en wat de core functionaliteit is. Gebruik de demo video om een idee te krijgen:**

De core functionaliteit bij deze like interactie is het liken van een playlist. Als enhancement heb je bijvoorbeeld de client-side fetch, view transitions en een pleasurable like melding.

## 2. Schets/breakdown 

![332778173-2d50f811-d60b-47e0-b8ec-0fae4ae8635a](https://github.com/Annevd/progressive-enhancement/assets/144004647/bc26d338-01bf-4373-90fd-675fd7c1dd70)

## 3. HTML
**Laag 1: Onderzoek welke HTML je voor de core functionaliteit nodig hebt, maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse):**

De oude HTML die ik al had voor de like interactie bestond gewoon uit een `<form>` met een `<button>` met `type=submit`.
De HTML van de pleasurable like interactie bestaat uit een `<svg>` in de menu knop.

**HTML:**
```HTML
<button class="menu-button home hamburger">
    <svg class="heart" width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
        <!-- Heart svg -->
    </svg>

    <svg viewBox="0 0 100 80" width="40" height="40" class="hamburger">
        <!-- Hamburger svg -->
    </svg>
</button>
```

## 4. HTML test
**Test deze HTML versie op verschillende browsers en devices:**

Ik heb de HTML getest in Firefox en Chrome en dit werkt zoals het zou moeten. Zonder CSS staat het hartje er nog voor niets, dus dat is wat minder.

## 5. CSS
**Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en @supports:**

De CSS voor de playlists en like button had ik al. 

**Het hartje heb ik absoluut gepositioneerd ten opzichte van de menu knop:**
```CSS
.heart {
  position: absolute;
  right: -0.2rem;
  bottom: 2.5rem;
  pointer-events: none; /* Zodat je er niet op kan klikken */
  z-index: 101;
}
```

## 6. CSS test
**Test deze “enhanced” versie op verschillende browsers en devices:**

Ik heb deze versie getest op Firefox en Chrome en het werkt zoals het zou moeten. Je kan via de server een playlist liken en unliken. De like melding is de pleasurable laag, en heeft dus pas functie bij de 3de laag waar Javascript bij komt kijken.

## 7. Extra CSS & Js
**Laag 3 en verder: Voeg eventueel meer CSS & JS toe, aan de hand van MDN, CanIUse, @supports en feature detection:**

Naast de client-side fetch en de view transition van vorige sprint heb ik nu dus ook de like melding zodra je een playlist liked.

Ook ben ik bezig met custom view transitions op de playlist items.

**Ik heb met GSAP het hartje zo geanimeerd dat het in het menu valt:**
```JS
const tlAlert = gsap.timeline({ paused: true });

 tlAlert
  .from(heart, { // Het hartje gaat vanaf...
    duration:.6,
    opacity:0,
  })
  .from(heart, { // Het hartje gaat vanaf...
    duration:.8,
    y:"-8em",
    scale:3,
    ease: "power2.in",
  }, "<") // Het hartje animeert naar de originele positie die ik eerder met CSS heb aangegeven
  .to(menuBtn, { // Het knopje animeert naar...
    duration:.1,
    y:"0.3em",
  }, "-=.2")
  .to(menuBtn, { // Het knopje animeert naar...
    duration:1.5,
    y:"0em",
    ease: "elastic.out(1,0.3)",
  });
});
```
**Tot slot geef ik in de client-side fetch aan om de animatie te starten en de melding te weergeven zodra er een playlist geliked wordt:**
```JS
 forms.forEach(function (form) {
    form.addEventListener("submit", function (event) {
      loader.classList.add("show");

      let data = new FormData(this);
      data.append("enhanced", true);

      const playlistItem = this.closest(".playlist"); // Om het eerste element met die class te vinden die het submit event getriggered heeft
      const isLikeAction = playlistItem.classList.contains("unliked"); // Om te checken of het playlist de class "unliked" bevat, 
// zodat de animatie alleen gebeurd als er een playlist geliked wordt, en niet ge-unliked

      fetch(this.action, {
        method: this.method,
        body: new URLSearchParams(data),
      })
        .then(function (response) {
          return response.text();
        })
        .then(function (responseHTML) {
          if (document.startViewTransition) { // Dit is de basic view transition
            document.startViewTransition(function () {
              document.querySelector(".liked-playlists > div").innerHTML = responseHTML;
            });
          } else {
            document.querySelector(".liked-playlists > div").innerHTML = responseHTML;
          }

          loader.classList.remove("show");

          if (isLikeAction) { // Als een playlist die nog nietgeliked is het submit event getriggered heeft...
            playlistItem.classList.remove("unliked"); // Haal dan de class "unliked" weg, omdat deze nu wél geliked is
          } else {
            playlistItem.classList.add("unliked"); // Voeg anders de class weer toe
          }
        });

      if (isLikeAction) { // Als een playlist die nog nietgeliked is het submit event getriggered heeft...
        tlAlert.restart(); // Speel dan de animatie af
        heartAlert.classList.add("heart-alert") // En voeg de melding toe aan het profiel
      }

      event.preventDefault();
    });
  });
```
## 8. Enhanced test
**Test deze “enhanced” versie(s) op verschillende browsers en devices:**

Ik heb deze versie getest op Chrome en Firefox en het werkt zoals het zou moeten. Je kan liken via de server én client, er zit een custom view transition op het eerste playlist item, en je krijgt een melding bij het menu zodra een playlist geliked is.

**Dit is het eindresultaat:**

![TuMiMundo-GoogleChrome2024-05-2311-22-22-Trim-ezgif com-video-to-gif-converter](https://github.com/Annevd/pleasurable-ui/assets/144004647/4b602810-1ddd-4c21-a96a-5210ffaa4690)

**Bronnen:**
- [GSAP](https://gsap.com/)
- [View transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/::view-transition)

