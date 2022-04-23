# [CharacterControls](https://github.com/Mestre-Tramador/Mestre-Tramador-Unity-Tools/wiki/CharacterControls).CanJump

## Declaration

```cs
public bool CanJump;
```

## Description

This Control usually is called to determine if an Jump Event can occur, as follows:

```cs
using UnityEngine;
using MestreTramador;

public class ExampleJumpEvent : JumpEvent
{
  private void Jump(Character2D character)
  {
    if(character.CanJump && Input.GetKeyDown(KeyCode.Space))
    {
      player.Body.AddForce(Vector2.up);
    }
  }
}
```
