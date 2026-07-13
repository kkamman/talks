---
layout: default
---

# Migreren

<v-clicks>

- **Top-down migratie**  
  Gebruik `compatForm` in plaats van `form`. Dit maakt het mogelijk om een `FormControl` te gebruiken in het onderliggende model van het signal form.

- **Bottom-up migratie**  
  Gebruik `SignalFormControl` om een signal form als `FormControl` te gebruiken in een reactive `FormGroup`.

</v-clicks>
