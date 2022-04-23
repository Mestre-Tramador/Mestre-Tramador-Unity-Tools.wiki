# Character2D

- **Project:** `Runtime\Main`
- **Type:** `Class`
- **Namespace:** `MestreTramador`
- **Inherits:** [`BaseMonoBehaviour`](https://github.com/Mestre-Tramador/Mestre-Tramador-Unity-Tools/wiki/BaseMonoBehaviour)
- **Implements:** `CharacterControls`, `HasBody2D`
- **Since:** `0.1.0.1`

## Description

All 2D Characters are extensions of this base class. It defines all the methods and properties to character of any type be implemented
on a 2D scene.

It is still an `abstract class` so it has not all base methods implemented.

### Inherited Members

<!-- #### Properties

... -->

#### Methods

| Method                                                                                               | Accessibility | Return | Description                                                                                                                       |
|------------------------------------------------------------------------------------------------------|---------------|--------|-----------------------------------------------------------------------------------------------------------------------------------|
| [`OnAwake`](https://github.com/Mestre-Tramador/Mestre-Tramador-Unity-Tools/wiki/Character2D.OnAwake) | `protected`   | `void` | On Awake, all properties are defined to default values.                                                                           |
| [`OnReset`](https://github.com/Mestre-Tramador/Mestre-Tramador-Unity-Tools/wiki/Character2D.OnReset) | `protected`   | `void` | On Reset, a Body and a Collider components are added by default (if not already present), and the basic constraints are also set. |
