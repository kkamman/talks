---
layout: two-cols
---

# Schema definiëren

Formlogica delen

- Inline of herbruikbaar via de `schema`-functie

<v-click at=1>

- Toepasbaar op subsecties van een form via de `apply`-functie, conditioneel via `applyWhen`

</v-click>

<v-click at=2>

- Toepasbaar op arrays van velden via `applyEach`

</v-click>

::right::

```angular-ts
// Inline
const form = form(model, (schemaPath) => {
    // Specifieke regels voor één form
});
```

````md magic-move
```angular-ts 
// Herbruikbaar schema
const identitySchema = schema<Identity>((schemaPath) => {
    // Herbruikbare regels
});

// Schema toepassen
const formA = form(model, identitySchema);
```

```angular-ts {1-13}
// Herbruikbaar schema
const identitySchema = schema<Identity>((schemaPath) => {
    // Herbruikbare regels
});

// Schema conditioneel toepassen op een subsectie
const formB = form(model, (schemaPath) => {
    applyWhen(
        schemaPath.identity, 
        ({ valueOf }) => valueOf(schemaPath.country) === 'NL',
        identitySchema
    );
});

// Schema toepassen
const formA = form(model, identitySchema);
```

```angular-ts {1-9}
// Herbruikbaar schema
const identitySchema = schema<Identity>((schemaPath) => {
    // Herbruikbare regels
});

// Schema toepassen op een array
const formC = form(model, (schemaPath) => {
    applyEach(schemaPath.identities, identitySchema);
});

// Schema conditioneel toepassen op een subsectie
const formB = form(model, (schemaPath) => {
    applyWhen(
        schemaPath.identity, 
        ({ valueOf }) => valueOf(schemaPath.country) === 'NL',
        identitySchema
    );
});

// Schema toepassen
const formA = form(model, identitySchema);
```
````
<style>
.slidev-layout.two-columns {
  grid-template-columns: 40% 60%;
  gap: 3rem;
}
</style>