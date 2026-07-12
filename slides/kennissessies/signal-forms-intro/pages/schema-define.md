---
layout: two-cols
---

# Schema definiëren

Form logica delen

- Inline, of herbruikbaar via de `schema` functie

- Toepasbaar op subsecties van een form via de `apply` functie, conditioneel via `applyWhen`

- Toepasbaar op arrays van velden via `applyEach`

::right::

```angular-ts
// Inline definitie
const form = form(model, (schemaPath) => {
    // Specifieke regels voor één form
});
```

```angular-ts
// Herbruikbare definitie
const identitySchema = schema<Identity>((schemaPath) => {
    // Regels herbruikbaar voor meerdere forms
});

// Toepassen op volledige form
const formA = form(model, identitySchema);

// Conditioneel toepassen op subsectie van form
const formB = form(model, (schemaPath) => {
    applyWhen(
        schemaPath.identity, 
        ({ valueOf }) => valueOf(schemaPath.country) === 'NL',
        identitySchema
    );
});

// Toepassen op een array
const formC = form(model, (schemaPath) => {
    applyEach(schemaPath.identities, identitySchema);
});
```

<style>
.slidev-layout.two-columns {
  grid-template-columns: 40% 60%;
  gap: 3rem;
}
</style>