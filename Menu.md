# 1. Beschrijving
**Beschrijf in eigen woorden wat dit component is, en wat de _core functionaliteit_ is. Gebruik de demo video om een idee te krijgen:**

De _core functionaliteit_ van dit component is het in en uit kunnen klappen van een simpel hamburger menu.

# 2. Schets
**Schets het component en de interactie:**

![IMG_9413](https://github.com/Annevd/progressive-enhancement/assets/144004647/dc417d7d-cc8a-40f3-9893-958fde266022)

# 3. HTML
**Laag 1: Onderzoek welke HTML je voor de core functionaliteit nodig hebt, maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse):**

De `<nav>` voor dit menu was al gegeven. Het enige wat ik heb toegevoegd is een link om het menu te openen met een `href = "#menu"` en een `id = "menu"` op de nav.

# 4. HTML test

De HTML werkt in Chrome én Firefox.

![image](https://github.com/Annevd/progressive-enhancement/assets/144004647/1991f03d-04b9-40fc-8918-d276a814c46d)


# 5. CSS
**Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en @supports:**

Ik heb basic CSS toegevoegd aan de `<nav>` zoals `position: fixed;`, een `background`, etc. Ook hebben de links alvast wat `padding`, `margin` en een hover.

# 6. CSS test
**Test deze “enhanced” versie op verschillende browsers en devices.:**

Dit werkt op Chrome én Firefox.

![image](https://github.com/Annevd/progressive-enhancement/assets/144004647/ab56dabe-9376-4422-a5c9-715ecd9c6fec)

# 7. Extra CSS & Js
**Laag 3 en verder: Voeg eventueel meer CSS & JS toe, aan de hand van MDN, CanIUse, @supports en feature detection:**

Als laatste laag heb ik hovers en focus states toegevoegd, en heb ik via `transform: translateX(-100%)` de nav weggeschoven naar links. Als je vervolgens op de "open menu" knop klikt schuift het menu open door `:target` `transform: translateX(0)` in de CSS. Met een transition op de nav schuift het op een mooiere manier binnen je view. Ook krijgt de `<main>` een donkere overlay als het menu open staat.

# 8. Enhanced test

Ook dit werkt in Firefox én in Chrome

![image](https://github.com/Annevd/progressive-enhancement/assets/144004647/e9dae560-b0f9-47f1-8fa3-b42a184499d3)


# Bronnen

- [:target](https://developer.mozilla.org/en-US/docs/Web/CSS/:target)