---
title: Anatomie van een signal form
layout: two-cols
routerMode: hash
---

# Anatomie van een signal form

<v-click at=1>

- **Model** - het achterliggende datamodel van je form, de source of truth

</v-click>

<v-click at=2>

- **Form** - een laag rond je model die formulier functionaliteit toevoegt

</v-click>

<v-click at=3>

- **Schema** - het gedrag van je form, bevat regels voor validatie, beschikbaarheid en metadata

</v-click>

<v-click at=4>

- **Submit Options** - opties voor het versturen van het formulier

</v-click>

::right::

````md magic-move
```angular-ts
@Component({
  selector: "app-identity-form",
  template: ``,
})
export class IdentityForm {}
```

```angular-ts {6-9}
@Component({
  selector: "app-identity-form",
  template: ``,
})
export class IdentityForm {
  private readonly model = signal({
    username: "",
    email: "",
  });
}
```

```angular-ts {11}
@Component({
  selector: "app-identity-form",
  template: ``,
})
export class IdentityForm {
  private readonly model = signal({
    username: "",
    email: "",
  });

  protected readonly form = form(this.model);
}
```

```angular-ts {13-16}
@Component({
  selector: "app-identity-form",
  template: ``,
})
export class IdentityForm {
  private readonly model = signal({
    username: "",
    email: "",
  });

  protected readonly form = form(
    this.model,
    (schemaPath) => {
      required(schemaPath.username);
      email(schemaPath.email);
    },
  );
}
```

```angular-ts {19-28|all}
@Component({
  selector: "app-identity-form",
  template: ``,
})
export class IdentityForm {
  private readonly identityApi = inject(IdentityApi);

  private readonly model = signal({
    username: "",
    email: "",
  });

  protected readonly form = form(
    this.model,
    (schemaPath) => {
      required(schemaPath.username);
      email(schemaPath.email);
    },
    {
      submission: {
        action: async (field) => {
          const identity = field().value();
          await firstValueFrom(
            this.identityApi.saveIdentity(identity),
          );
        },
      },
    },
  );
}
```
````
