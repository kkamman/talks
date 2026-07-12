---
layout: default
---

# Wat zijn signal forms?

Forms op basis van signals

- Beschikbaar sinds Angular v21

- Een nieuwe library voor het implementeren van forms op basis van signals, in plaats van Template-driven of Reactive Forms.

- Wat is een signal?
  - Een wrapper voor een waarde, je leest de waarde uit via een getter functie.
  - Via calls naar de getter functie weet angular wie afhankelijk is van een waarde.
  - Wanneer de waarde van een signal veranderd kan Angular een seintje geven om code opnieuw uit te voeren.