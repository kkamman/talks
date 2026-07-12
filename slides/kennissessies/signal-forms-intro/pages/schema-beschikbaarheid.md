---
layout: two-cols
---

# Schema beschikbaarheid

Bepaal of een veld beschikbaar is

- **Hidden**  
Niet zichtbaar.  
Verberg het veld via een `@if` in de template.

- **Disabled**  
Zichtbaar, niet invulbaar.  
Wordt **niet** meegestuurd bij het verzenden.

- **Readonly**  
Zichtbaar, niet invulbaar.  
Wordt **wel** meegestuurd bij het verzenden.

::right::

```angular-ts
const orderSchema = schema<Order>((schemaPath) => {
    hidden(schemaPath.instructions, {
        when: ({ valueOf }) => 
            !valueOf(schemaPath.expressDelivery),
    });

    readonly(schemaPath.orderNumber);

    disabled(schemaPath.expressDelivery, {
        when: () => eligibleForExpressDelivery(),
    });
});
```

<style>
.slidev-layout.two-columns {
  grid-template-columns: 53% 47%;
  gap: 1rem;
}
</style>