This article will provide a quick overview on how to manage user input in Duality.

# Getting User Input

In Duality, user input comes in one of four different forms, depending on the input device you're querying: Mouse, keyboard, gamepad and joystick input are supported. All the input devices are accessible using public, static `DualityApp` API and are identified by a description string that they provide. They may become available or unavailable at runtime.

## Mouse

Mouse input is available via `DualityApp.Mouse` and provides the usual information with its `X`, `Y` and `Wheel` properties. For each of them, you can also query a `*Speed` value that represents the difference of the value since last frame. For position, there is also `Pos` and `Vel` as a vector-based shorthand.

```C#
// Drawing the cursor using a screen space renderer Component
Vector2 cursorPos = DualityApp.Mouse.Pos;
canvas.DrawCircle(cursorPos.X, cursorPos.Y, 3);
```

All positions that are provided are relative to the game window, so `(0, 0)` will always be the window's upper left, regardless of the game window's position on screen. Note that the `X` and `Y` properties are assignable as well, which can be used to trap the mouse cursor and provide continuous mouse movement as long as the game window has input focus. You can also check whether the cursor is currently hovering the game window using the `IsAvailable` property.

To check whether a mouse button is currently pressed, either use the `MouseButton` indexer, or the `ButtonPressed` method. When you're interested in a one-time hit of a button, use the `ButtonHit` method instead.

```C#
bool isPressed = DualityApp.Mouse[MouseButton.Left];
```

```C#
bool isPressed = DualityApp.Mouse.ButtonPressed(MouseButton.Left);
bool justHit   = DualityApp.Mouse.ButtonHit(MouseButton.Left);
```

Besides polling mouse state every frame, you can also subscribe to events to be notified when mouse state changes. Note that you will have to unsubscribe your event handlers again when using events. There is no significant performance advantage of one way or another, so use whatever fits your design best.

## Keyboard

Keyboard input is available via `DualityApp.Keyboard` and it provides information about two things: Pressing keys, and entering text. While the two might seem very identical on a surface level, they do differ quite a bit when it comes to keyboard layout schemes and special character mapping.

Checking whether a certain key is pressed works the same as with retrieving mouse button input:

```C#
bool isPressed = DualityApp.Keyboard[Key.Escape];
```

```C#
bool isPressed = DualityApp.Keyboard.KeyPressed(Key.Escape);
bool justHit   = DualityApp.Keyboard.KeyHit(Key.Escape);
```

State change events for keys being pressed or released are available as well, with the same rules applying.

Retrieving text that was entered by the user can be done by checking the `CharInput` property for a non-empty string, and joining it with previously entered text. The user's operating system settings and keyboard layout schemes are applied in the background, so you don't have to care about any of this when retrieving text.

Key checks, on the other hand, are based on what is also known as [Scan Codes](https://en.wikipedia.org/wiki/Scancode) and thus are tied to an approximate physical location on the keyboard, rather than the symbol that is written on it. Based on a standard american [QWERTY keyboard](https://en.wikipedia.org/wiki/QWERTY), `Key.Y` for example will always be the one "next to T", regardless of whether it's actually a Y, Z, or something else. As a consequence, your "WASD" input will work in any typical keyboard layout, while looking like "WASD" on a QWERTY keyboard and "ZQSD" on an AZERTY keyboard. _If you're interested, you can read more about the reasoning behind this [here](https://github.com/opentk/opentk/pull/269#issuecomment-184367936)._

## Gamepads

ToDo: Querying the current state
ToDo: Querying changes in state
ToDo: State change events
ToDo: Setting state

## Joysticks

ToDo: Querying the current state
ToDo: Querying changes in state
ToDo: State change events

# Input Management

ToDo: Overview

## State Managers

ToDo: What is a state manager?

## Input Sources

ToDo: What is an input source?

# Custom Input Devices

ToDo: Implementing custom input sources
ToDo: Registering and unregistering custom input sources