Ce wiki à pour but d'expliquer comment créer et utiliser une Machine à états finis (MEF, FSM en anglais) grâce au template C++ de l'ASTUPS.
## Créer un machine à état
### Créer les événements
La première étape de la création d'une machine à états est la définition des événements qui l'affecteront. Il est donc nécessaire de créer un énumération représentant ces événements `enum <NomDesEvenements> { <e1>, <e2>, ..., <en>};`