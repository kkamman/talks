---
layout: default
---

# Voorbeeld - Samenvatting fouten tonen

````md magic-move
```angular-html
<form [formRoot]="form">
  <label>
    Name
    <input [formField]="form.username" />
  </label>

  <label>
    Email
    <input type="email" [formField]="form.email" />
  </label>

  <button type="submit" [disabled]="form().submitting()">
    Send
  </button>
</form>
```

```angular-html {2-9}
<form [formRoot]="form">
  <ul>
    @for (
      error of form().errorSummary();
      track error.kind
    ) {
      <li>{{ error.message }}</li>
    }
  </ul>

  <label>
    Name
    <input [formField]="form.username" />
  </label>

  <label>
    Email
    <input type="email" [formField]="form.email" />
  </label>

  <button type="submit" [disabled]="form().submitting()">
    Send
  </button>
</form>
```
````
