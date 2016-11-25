This article will provide a quick overview on how to retrieve and simulate user input in Duality.

# Getting User Input

In Duality, user input comes in one of four different forms, depending on the input device you're querying: Mouse, keyboard, gamepad and joystick input are supported.

## Basics

All the input devices are accessible using public, static `DualityApp` API and are identified by a description string that they provide. They may become available or unavailable at runtime.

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
// ToDo: Button sample
```

ToDo: State change events

## Keyboard

ToDo: Querying the current state
ToDo: Querying changes in state
ToDo: State change events
ToDo: Setting state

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