---
layout: default
---

# Voorbeeld - Verzendknop uitschakelen tijdens verzenden

Status van het verzenden uitlezen via `submitting()` signal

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

  <button type="submit">Send</button>
</form>
```

```angular-html {12}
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
````
