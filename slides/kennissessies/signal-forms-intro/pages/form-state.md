---
layout: two-cols
---

# FieldTree

<v-click at=1>

- Maak een `FieldTree` op basis van je model via de `form()` functie

</v-click>

<v-click at=2>

- De `FieldTree` bevat een veld voor iedere property in je model

</v-click>

<v-click at=3>

- Lees de status van het veld of het form uit via de getterfunctie
  - Validatie
  - Interactie
  - Beschikbaarheid

</v-click>

::right::

````md magic-move
```angular-ts
const model = signal({ name: "" });
```

```angular-ts {3}
const model = signal({ name: "" });

const form = form(model);
```

```angular-ts {5}
const model = signal({ name: "" });

const form = form(model);

const field = form.name;
```

```angular-ts {5-7}
const model = signal({ name: "" });

const form = form(model);

const field = form.name;

const state = field();
```

```angular-ts {7-10}
const model = signal({ name: "" });

const form = form(model);

const field = form.name;

const state = field();

const isValid = state.valid();
const isInvalid = state.invalid();
```

```angular-ts {7-13}
const model = signal({ name: "" });

const form = form(model);

const field = form.name;

const state = field();

const isValid = state.valid();
const isInvalid = state.invalid();

const isTouched = state.touched();
const isDirty = state.dirty();
```

```angular-ts {7-17}
const model = signal({ name: "" });

const form = form(model);

const field = form.name;

const state = field();

const isValid = state.valid();
const isInvalid = state.invalid();

const isTouched = state.touched();
const isDirty = state.dirty();

const isDisabled = state.disabled();
const isHidden = state.hidden();
const isReadonly = state.readonly();
```
````
