# [Character2D](https://github.com/Mestre-Tramador/Mestre-Tramador-Unity-Tools/wiki/Character2D).OnAwake

## Declaration

```csharp
protected void OnAwake();
```

## Description

All 2D Characters primarily set all their properties to a initial default value.

It follows this table:

| Property | Value                                                                                |
|----------|--------------------------------------------------------------------------------------|
| Body     | [`RigidBody2D` component](https://docs.unity3d.com/ScriptReference/Rigidbody2D.html) |
| Collider | `Character2DCollider` component                                                      |
| CanMove  | `true`                                                                               |
| CanJump  | `true`                                                                               |
| Force    | `0.0f`                                                                               |
| Speed    | `0.0f`                                                                               |
| Jumps    | `0`                                                                                  |
