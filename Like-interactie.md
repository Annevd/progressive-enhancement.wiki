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

Ik heb deze versie getest op Firefox en Chrome en het werkt zoals het zou moeten. Je kan scrollen door te swipen en de scroll snap werkt ook. De paginatie werkt zonder Javascript natuurlijk nog niet. De vormgeving van de bolletjes ziet er wel al goed uit.