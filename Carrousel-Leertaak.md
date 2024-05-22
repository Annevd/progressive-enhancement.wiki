## 1. Bescrhijving

**Beschrijf in eigen woorden wat dit component is, en wat de core functionaliteit is. Gebruik de demo video om een idee te krijgen:**

De core funtionaliteit bij deze carrousel is het scrollen door een rij van articles of andere elementen. Als enhancements heb je bijvoorbeeld de scroll snap, de knoppen om de carrousel daarmee te besturen en een animatie bij de paginatie.

## 2. Schets

![image_50364929](https://github.com/Annevd/progressive-enhancement/assets/144004647/a593c6dd-9ae6-43e5-a058-0dffdca666c7)

## 3. HTML

**Laag 1: Onderzoek welke HTML je voor de core functionaliteit nodig hebt, maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse):**

**Breakdownschets:**

![image_50392577](https://github.com/Annevd/progressive-enhancement/assets/144004647/2277aea2-02f6-4956-b856-9dde17b51b33)

De HTML bestaat uit 2 `buttons` met daarin `svg`'s, en 3 verschillende `div` groepen om de bolletjes te maken.

**Dit is de HTML:**
```HTML
<div class="pagination-wrapper">
                    <button title="previous">
                        <svg width="25" height="24" viewBox="0 0 25 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <path fill-rule="evenodd" clip-rule="evenodd"
                                d="M16.3357 5.10128C16.7796 5.54525 16.7796 6.26506 16.3357 6.70902L11.0764 11.9683L16.3357 17.2276C16.7796 17.6716 16.7796 18.3914 16.3357 18.8353C15.8917 19.2793 15.1719 19.2793 14.7279 18.8353L8.66476 12.7722C8.2208 12.3282 8.2208 11.6084 8.66476 11.1644L14.7279 5.10128C15.1719 4.65732 15.8917 4.65732 16.3357 5.10128Z"
                                fill="white" />
                        </svg>
                    </button>

                    <div class="pagination-container">
                        <div class="little-dot  little-dot-first"></div>
                        <div class="little-dot">
                            <div class="big-dot-container">
                                <div class="big-dot"></div>
                            </div>
                        </div>
                        <div class="little-dot  little-dot-last"></div>
                    </div>

                    <button title="next">
                        <svg width="25" height="24" viewBox="0 0 25 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <path fill-rule="evenodd" clip-rule="evenodd"
                                d="M8.66476 18.8358C8.2208 18.3919 8.2208 17.6721 8.66476 17.2281L13.924 11.9688L8.66476 6.70951C8.2208 6.26555 8.2208 5.54574 8.66476 5.10177C9.10873 4.65781 9.82853 4.65781 10.2725 5.10177L16.3357 11.1649C16.7796 11.6089 16.7796 12.3287 16.3357 12.7727L10.2725 18.8358C9.82853 19.2798 9.10872 19.2798 8.66476 18.8358Z"
                                fill="white" />
                        </svg>
                    </button>
                </div>
```

## 4. HTML test

**Test deze HTML versie op verschillende browsers en devices:**

Ik heb de HTML getest in Firefox en Chrome en dit zag er uit zoals het zou moeten. Zonder CSS zie je de bolletjes niet, maar omdat het geen echte getallen zijn vanuit data is het geen waardevolle informatie voor de gebruiker. 

## 5. CSS

**Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en @supports:**

Ik heb alle basic CSS toegevoegd aan de elementen en de `div`'s. De bolletjes hebben nu een mooie vormgeving aan de hand van een `height` en `width`, een `background` en een `border-radius` om ze rond te maken.

**Bijvoorbeeld:**
```CSS
.little-dot {
    width: 6px;
    height: 6px;
    background: #fff;
    border-radius: 100%;
    display: inline-block;
    vertical-align: middle;
    margin: 0 4px;
    position: relative;
    z-index: 10;
  }
```

## 6. CSS test

**Test deze “enhanced” versie op verschillende browsers en devices:**

Ik heb deze versie getest op Firefox en Chrome en het werkt zoals het zou moeten. Je kan scrollen door te swipen en de scroll snap werkt ook. De paginatie werkt zonder Javascript natuurlijk nog niet. De vormgeving van de bolletjes ziet er wel al goed uit.

## 7. Extra CSS & Js

**Laag 3 en verder: Voeg eventueel meer CSS & JS toe, aan de hand van MDN, CanIUse, @supports en feature detection:**

Om ervoor te zorgen dat de carrousel ook de besturen is met de pijltjes knoppen op je toetsenbord, en dat de paginatie animeert wanneer je dit doet, heb ik gebruik gemaakt van Javascript.

Om ervoor te zorgen dat de carroussel ook bestuurbaar is met de pijltjes op je toetsenbord, heb ik gebruik gemaakt van 2 extra `eventListeners` met de `event keys` `arrowLeft` en `arrowRight`. Daarin zit dezelfde functionaliteit van de carrousel als in het `click` event. 

Om te checken of het om `arrowLeft` of `arrowRight` gaat, heb ik gebruik gemaakt van een `switch` statement.  Dit is een manier om een variabele te vergelijken met verschillende waarden en op basis daarvan verschillende blokken code uit te voeren. Het is een alternatief voor meerdere `if...else if...else` statements.

**Code met uitleg:**
```JS
document.addEventListener("keydown", function (event) {
      switch(event.key) {
          case 'ArrowLeft': //Als het pijltje naar links wordt ingedrukt, voer dan onderstaande code uit
              if (carrousel.scrollLeft > 0) { //Als er nog content links is buiten je view, voer dan onderstaande code uit
                  carrousel.scrollBy({ //Voorgaande carrousel logica
                      left: -storyWidth.offsetWidth,
                      behavior: "smooth",
                  });
              }
              break;
          case 'ArrowRight': //Als het pijltje naar rechts wordt ingedrukt, voer dan onderstaande code uit
              if (carrousel.scrollLeft + carrousel.clientWidth < carrousel.scrollWidth) { //Als de huidige horizontale scrollpositie van de carrousel (carrousel.scrollLeft) plus de zichtbare breedte van de carousel (carrousel.clientWidth) kleiner is dan de totale breedte van alle inhoud binnen de carousel (carrousel.scrollWidth),
//voer dan onderstaande code uit
                  carrousel.scrollBy({ //Voorgaande carrousel logica
                      left: storyWidth.offsetWidth,
                      behavior: "smooth",
                  });
              }
              break;
      }
  });
```

Om de paginatie te animeren heb ik gebruik gemaakt van verschillende classes en keyframe animaties. 

Tot slot heb ik ervoor gezorgd dat de animatie niet gebeurd als er geen content meer links of rechts is om te scrollen.

Voor een uitgebreide uitleg van de code verwijs ik je door naar de [wiki van mijn leertaak](https://github.com/Annevd/pleasurable-ui/wiki/%F0%9F%93%82-Werklog#pleasurable-carrousel-progressive-enhancement).

## 8. Enhanced test

**Test deze “enhanced” versie(s) op verschillende browsers en devices:**

Ik heb deze versie getest op Chrome en Firefox en het werkt zoals het zou moeten. Je kan swipen en klikken op de knoppen om door de carrousel heen te gaan. Ook kan je nu de pijltjes knoppen op je toetsen bord gebruiken en heeft de paginatie een leuke animatie.

**Dit is het eindresultaat:**

![TuMiMundo-GoogleChrome2024-05-2112-36-27-Trim-ezgif com-resize](https://github.com/Annevd/pleasurable-ui/assets/144004647/16c23268-3db3-48c2-8f56-813416e7fd24)