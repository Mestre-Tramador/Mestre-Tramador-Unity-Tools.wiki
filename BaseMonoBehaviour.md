# BaseMonoBehaviour

- **Project:** `Runtime\Main`
- **Type:** `Class`
- **Namespace:** `MestreTramador`
- **Inherits:** [`MonoBehaviour`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)
- **Implements:** -
- **Since:** `0.1.0.1`

## Description

BaseMonoBehaviour is a class which extends Unity's [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)
and add abstractions to guarantee certain triggers.

Basically all major classes on the `MestreTramador` namespace inherit from this one.

### Abstract Methods

| Method     | Accessibility | Return | Description                                                                          |
|------------|---------------|--------|--------------------------------------------------------------------------------------|
| `OnAwake`  | `protected`   | `void` | What shall occur on the Awake method, ran on the start of the script.                |
| `OnUpdate` | `protected`   | `void` | What shall occur on the Update method, ran continuosly on the script runtime.        |
| `OnReset`  | `protected`   | `void` | What shall occur on the Reset method, ran on the addition or resetion of the script. |

### Messages

- [Awake](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html)
- [Update](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html)
- [Reset](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Reset.html)
