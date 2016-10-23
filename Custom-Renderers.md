This article will introduce you to writing custom renderer Components.

# What is a "Renderer Component"?

When you run your game, the things you see on screen are a visual representation of the objects you defined and created both in the editor and code. While Duality provides the facilities to talk to the render pipeline and ultimately draw things on the screen, it is the job of a renderer Component to _use_ those facilities and actually draw something. 

Depending on how you implement a renderer Component, it can display just about anything: A sprite, geometric shapes, a particle system, a whole tilemap, and so on. It may render in world space or screen space and it is not restricted to the concept of a single GameObject, or object at all.

# Defining a Renderer Component

The bottom line of creating a custom renderer is implementing the `ICmpRenderer` interface. Alternatively, for the most usual kind of renderer, you can derive from `Renderer`, which is an abstract Component type.

## Option A: Implementing `ICmpRenderer`

ToDo

## Option B: Deriving From `Renderer`

ToDo

# Implementing a Renderer

ToDo

## Using the `Canvas` Class

ToDo

## Using the `IDrawDevice` Interface

ToDo

# Example: A Custum HUD Renderer

ToDo