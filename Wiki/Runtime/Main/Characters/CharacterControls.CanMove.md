# [CharacterControls](https://github.com/Mestre-Tramador/Mestre-Tramador-Unity-Tools/wiki/CharacterControls).CanMove

## Declaration

```cs
public bool CanMove;
```

## Description

This Control usually is called to determine if an Move Event can occur, as follows:

```cs
using UnityEngine;
using MestreTramador;

public class ExampleMoveEvent : MoveEvent
{
  private void MoveRight(Character2D character)
  {
    if(character.CanMove && Input.GetKeyDown(KeyCode.D))
    {
      character.transform.Translate(Vector3.right);
    }
  }
}
```
