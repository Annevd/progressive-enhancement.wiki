# 1. Beschrijving
**Beschrijf in eigen woorden wat dit component is, en wat de _core functionaliteit_ is. Gebruik de demo video om een idee te krijgen:**

De _core functionaliteit_ van dit component is het in en uitklappen van een element om meer informatie te verkrijgen.

# 2. Schets
**Schets het component en de interactie:**

![IMG_9412](https://github.com/Annevd/progressive-enhancement/assets/144004647/1428d429-a75d-40e6-bb49-295c625663a5)

# 3. HTML
**Laag 1: Onderzoek welke HTML je voor de core functionaliteit nodig hebt, maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse):**

Voor de core HTML van dit component heb ik het `<details>` element gebruikt met daarin `<summary>` en de gegeven tekst.

# 4. HTML test

Ik heb mijn HTML in Chrome en Firefox getest en het ziet er in beide browser uit zoals het hoort.

![image](https://github.com/Annevd/progressive-enhancement/assets/144004647/cf4308db-3cb6-4e2a-abf4-a9c8147768f2)

# 5. CSS
**Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en @supports:**

Ik heb vervolgens basic CSS toegevoegd om de details `margin`, een `background`, een `border`, een `cursor: pointer`, etc. te geven.

# 6. CSS test
**Test deze “enhanced” versie op verschillende browsers en devices.:**

Ik heb deze versie met basic CSS getest in Chrome en Firefox en dit ziet er ook uit zoals het hoort.

![image](https://github.com/Annevd/progressive-enhancement/assets/144004647/ba2fdd55-3592-4747-8478-253fbb629b4f)

# 7. Extra CSS & Js
**Laag 3 en verder: Voeg eventueel meer CSS & JS toe, aan de hand van MDN, CanIUse, @supports en feature detection:**

Als extra _enhancement_ heb ik ervoor gezorgd dat de achtergrond van de summary zo breed blijft als de tekst.
Het plusje naar kruisje is helaas niet gelukt, maar omdat dit toch maar een _enhancement_ is maakt het verder niet uit voor de functionaliteit!

![image](https://github.com/Annevd/progressive-enhancement/assets/144004647/e945f90a-0551-46df-ac5e-1ac784b67869)

# 8. Enhanced test

Ik heb deze versie met _enhanced_ CSS getest in Chrome en Firefox en dit ziet er ook uit en werkt zoals het hoort.

# Bronnen

- [`<details>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details)