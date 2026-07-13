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
  - Waarde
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

```angular-ts {9}
const model = signal({ name: "" });

const form = form(model);

const field = form.name;

const state = field();

const value = state.value();
```

```angular-ts {9-14}
const model = signal({ name: "" });

const form = form(model);

const field = form.name;

const state = field();

const value = state.value();

const isValid = state.valid();
const isInvalid = state.invalid();
const errors = state.errors();
const isPending = state.pending();
```

```angular-ts {9-17}
const model = signal({ name: "" });

const form = form(model);

const field = form.name;

const state = field();

const value = state.value();

const isValid = state.valid();
const isInvalid = state.invalid();
const errors = state.errors();
const isPending = state.pending();

const isTouched = state.touched();
const isDirty = state.dirty();
```

```angular-ts {9-21}
const model = signal({ name: "" });

const form = form(model);

const field = form.name;

const state = field();

const value = state.value();

const isValid = state.valid();
const isInvalid = state.invalid();
const errors = state.errors();
const isPending = state.pending();

const isTouched = state.touched();
const isDirty = state.dirty();

const isDisabled = state.disabled();
const isHidden = state.hidden();
const isReadonly = state.readonly();
```
````
