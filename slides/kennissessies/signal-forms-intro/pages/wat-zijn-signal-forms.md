---
layout: default
---

# Wat zijn signal forms?

Forms op basis van signals

- Beschikbaar sinds Angular v21

- Een nieuwe library voor het implementeren van forms op basis van signals, in plaats van template-driven of reactive forms.

- Wat is een signal?
  - Een wrapper voor een waarde; je leest de waarde uit via een getterfunctie.
  - Door calls naar de getterfunctie weet Angular wie afhankelijk is van een waarde.
  - Wanneer de waarde van een signal verandert, kan Angular code die ervan afhankelijk is opnieuw uitvoeren.