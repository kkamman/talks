---
layout: two-cols
---

# Form koppelen aan template

<v-click at=1>

- **FormRoot**
  - Zet standaard browser validatie uit
  - Stopt standaard navigatie door de browser bij verzenden
  - Roept de verzend logica aan van je signal form

</v-click>

<v-click at=2>

- **FormField**
  - Verbind een veld uit je signal form met een UI element

</v-click>

::right::

````md magic-move
```angular-ts {3}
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

```angular-ts {5,16-17}
@Component({
  selector: "app-identity-form",
  imports: [FormRoot, FormField],
  template: `
    <form [formRoot]="form">
      <label>
        Username
        <input [formField]="form.username" />
      </label>

      <label>
        Email
        <input type="email" [formField]="form.email" />
      </label>

      <button type="submit">Send</button>
    </form>
  `,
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

```angular-ts {6-14}
@Component({
  selector: "app-identity-form",
  imports: [FormRoot, FormField],
  template: `
    <form [formRoot]="form">
      <label>
        Username
        <input [formField]="form.username" />
      </label>

      <label>
        Email
        <input type="email" [formField]="form.email" />
      </label>

      <button type="submit">Send</button>
    </form>
  `,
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

<style>
.slidev-layout.two-columns {
  grid-template-columns: 53% 47%;
  gap: 1rem;
}
</style>