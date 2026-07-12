---
layout: two-cols
---

# Schema validatie

Gecentraliseerde validatieregels

- **Ingebouwde validatieregels**
  - `Required`, `min`, `max`, `minLength`, `maxLength`, `email` en `pattern`
  - Message voor de gebruiker
  - Conditioneel op basis van andere velden

<v-click at=1>

- **Custom validatieregels**
  - Custom validatie via de `validate` functie
  - Herbruikbaar door de validatieregels te wrappen in een functie

</v-click>

::right::

<v-switch>

<template #0>

```angular-ts
const identitySchema = schema<Identity>((schemaPath) => {
    required(schemaPath.username, {
        message: 'Username is required.',
        when: ({ valueOf }) => { 
            return valueOf(schemaPath.email) === '';
        },
    });
    maxLength(schemaPath.username, 20, {
        message: 'Username cannot exceed 20 characters.',
    });
});
```

</template>

<template #1>

```angular-ts
const emailWithDomain = (
    schemaPath: SchemaPath<string>,
    domain: string,
) => {
    email(schemaPath, { message: 'Email must be valid.' });

    validate(schemaPath, ({ value }) => {
        if (!value().endsWith(domain)) {
            return {
                kind: 'invalidEmailDomain',
                message: `Email must end with ${domain}.`,
            };
        }
        return null;
    });
};

const identitySchema = schema<Identity>((schemaPath) => {
    emailWithDomain(schemaPath.email, '@dataleaf.nl');
});
```
</template>

</v-switch>