---
layout: default
---

# Voorbeeld - Conceptversie opslaan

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

```angular-ts {9}
  protected readonly form = form(
    this.model,
    {
      submission: {
        action: async (field) => {
          const identity = field().value();
          await firstValueFrom(this.identityApi.saveIdentity(identity));
        },
        ignoreValidators: 'all'
      },
    },
  );
```
````
