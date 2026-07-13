---
layout: default
---

# Verzenden

<v-click at=1>

```angular-ts
const success = await submit(orderForm, async (field) => {
  const order = field().value();
  const result = await saveOrder(order);
  if (result.ok) return;

  return { kind: "serverError", message: "Failed to save" };
});
```

</v-click>

<v-clicks depth=2>

- Verzend het form via de `submit()` functie
  - Markeert invulbare velden als 'touched' zodat errors zichtbaar worden
  - Controleert validatieregels
  - Roept de verzendactie aan als aan alle validatieregels wordt voldaan
  - Verwerkt eventuele errors die voortkomen uit de verzendactie
- Voorkomt dubbel verzenden, doet niets als verzenden nog bezig is
- `submit()` wordt automatisch aangeroepen als je `FormRoot` gebruikt

</v-clicks>
