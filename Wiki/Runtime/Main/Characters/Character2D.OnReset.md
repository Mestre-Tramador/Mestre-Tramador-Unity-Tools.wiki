# [Character2D](https://github.com/Mestre-Tramador/Mestre-Tramador-Unity-Tools/wiki/Character2D).OnReset

## Declaration

```csharp
protected void OnReset();
```

## Description

When the script is added or reset, a [`RigidBody2D`](https://docs.unity3d.com/ScriptReference/Rigidbody2D.html)
and a `Character2DCollider` components are attached, if not already, to the
current Game Object. Both are hidden with the [`HideFlags`](https://docs.unity3d.com/ScriptReference/HideFlags.html).[`HideInInspector`](https://docs.unity3d.com/ScriptReference/HideFlags.HideInInspector.html),
so the inspector keeps clean.

The [`RigidBody2D`](https://docs.unity3d.com/ScriptReference/Rigidbody2D.html).[`constraints`](https://docs.unity3d.com/ScriptReference/Rigidbody2D-constraints.html)
is set to [`RigidbodyConstraints2D`](https://docs.unity3d.com/ScriptReference/RigidbodyConstraints2D.html).[`FreezeRotation`](https://docs.unity3d.com/ScriptReference/RigidbodyConstraints2D.FreezeRotation.html),
so it does not *slip* on walking or colliding with anything.

Initially, the `JumpMode` is also set to `JumpModes`.`NoJump` to prevent any
missing references.
