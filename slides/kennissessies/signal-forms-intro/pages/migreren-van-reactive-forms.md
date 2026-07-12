---
layout: default
---

# Migreren van reactive forms

- **Top-down migratie**  
Gebruik `compatForm` in plaats van `form`. Dit maakt het mogelijk om een `FormControl` te gebruiken in het onderliggende signal form model.

- **Bottom-up migratie**  
Gebruik `SignalFormControl` om een signal form te gebruiken als `FormControl` in een reactive `FormGroup`.