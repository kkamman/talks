---
layout: default
---

# Voorbeeld - Eerste veld met een fout focussen

Een actie uitvoeren wanneer niet aan alle validatieregels is voldaan

````md magic-move
```angular-ts
  protected readonly form = form(
    this.model,
    {
      submission: {
        action: async (field) => {
          const identity = field().value();
          await firstValueFrom(this.identityApi.saveIdentity(identity));
        }
      },
    },
  );
```

```angular-ts {9-12}
  protected readonly form = form(
    this.model,
    {
      submission: {
        action: async (field) => {
          const identity = field().value();
          await firstValueFrom(this.identityApi.saveIdentity(identity));
        },
        onInvalid: (field) => {
            const firstError = field().errorSummary()[0];
            firstError?.fieldTree().focusBoundControl();
        },
      },
    },
  );
```
````
