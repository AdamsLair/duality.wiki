This article will introduce you to writing custom renderer Components.

# What is a "Renderer Component"?

When you run your game, the things you see on screen are a visual representation of the objects you defined and created both in the editor and code. While Duality provides the facilities to talk to the render pipeline and ultimately draw things on the screen, it is the job of a renderer Component to _use_ those facilities and actually draw something. 

Depending on how you implement a renderer Component, it can display just about anything: A sprite, geometric shapes, a particle system, a whole tilemap, and so on. It may render in world space or screen space and it is not restricted to the concept of a single GameObject, or object at all.

# Defining a Renderer Component

The bottom line of creating a custom renderer is implementing the `ICmpRenderer` interface. Alternatively, you can derive from `Renderer`, which is an abstract Component type that implements some of the boilerplate code you need for your usual world-space object rendering.

In both cases, you will have to talk to the `IDrawDevice` interface - it's the API that Duality provides to let you draw things.

## Option A: Implementing `ICmpRenderer`

Choosing the bottom line approach, implementing the `ICmpRenderer` interface means you will have to provide the code for three members:

```C#
// A getter-only property that will tell Duality approximately how big the 
// object is, so it knows when the Camera is far enough to just skip rendering 
// this object entirely.
// Based on Transform.Pos, what is the radius of the smallest circle that
// includes the entire visual representation of the object?
float BoundRadius { get; }

// A method that checks whether this renderer is visible to the specified
// drawing device. This is where you will check if your renderer is near
// enough, and also if the device should see it at all.
bool IsVisible(IDrawDevice device);

// A method that uses the drawing device to actually draw the object.
void Draw(IDrawDevice device);
```

Let's say you're implementing a very simple renderer that draws a circle object with a fixed radius. It would look something like this:

```C#
public class SimpleCircleRenderer : Component, ICmpRenderer
{
	private const float TheBestCircleRadius = 50.0f;
	
	float ICmpRenderer.BoundRadius
	{
		get { return TheBestCircleRadius; }
	}

	bool ICmpRenderer.IsVisible(IDrawDevice device)
	{
		bool anyGroupFlag = 
			(device.VisibilityMask & VisibilityFlag.AllGroups) 
			!= VisibilityFlag.None;
		bool screenOverlayFlag = 
			(device.VisibilityMask & VisibilityFlag.ScreenOverlay)
			!= VisibilityFlag.None;
		
		if (!anyGroupFlag) return false;
		if (screenOverlayFlag) return false;
		
		Vector3 myWorldPos = this.gameobj.Transform.Pos;
		return device.IsCoordInView(myWorldPos, TheBestCircleRadius);
	}
	void ICmpRenderer.Draw(IDrawDevice device)
	{
		// Draw things!
	}
}
```

Now the `IsVisible` isn't as trivial as you thought it would be, right? Let me explain how it works.

First of all, it is important to keep in mind that any renderer could get drawn multiple times per frame - if there is more than one Camera, for example, the same object might appear in different views and be seen from different points in space. Naturally, every Camera will ask all renderers if it can or should see them. The same is true if a Camera has multiple rendering passes where one pass might see an object and another might not: `IsVisible` will be called for each pass that _might_ see it.

Every Camera and rendering pass can specify a bitmask that specifies which groups of objects it can see. These groups are for the most part user-defined and by default, all the objects belong to the first group and all Cameras and passes can see all groups. Each group has its own `VisibilityFlag` item that is set or not set in the `device.VisibilityMask` bitmask, depending on whether a Camera or rendering pass can see it.

```C#
bool anyGroupFlag = 
	(device.VisibilityMask & VisibilityFlag.AllGroups)
	!= VisibilityFlag.None;
// ...
if (!anyGroupFlag) return false;
```

There are up to 31 visibility groups and for our sample above, our renderer will belong to all of them. Thus, it will be fine with any of the group flags being set, but return `false` if the drawing device can't see any of them.

```C#
bool screenOverlayFlag = 
	(device.VisibilityMask & VisibilityFlag.ScreenOverlay) 
	!= VisibilityFlag.None;
// ...
if (screenOverlayFlag) return false;
```

One of those flags is not a group flag and has a special role though. In Duality, a Camera can render an object either in world space, or in screen space. A world space rendering will not follow the Camera and remain in the same spot on- or off screen while the Camera moves around. On the other hand, a screen space rendering is like drawing directly on the Camera lens - it doesn't matter where the Camera is or what it is looking at, that drawing will always be in the same spot on the recording.

By default, a Camera has two rendering passes: One that draws all world space objects and one that draws all screen space objects on top of them. Depending on what you want, `IsVisible` needs to return true for one of them and false for the other. The `VisiblityFlag.ScreenOverlay` is dedicated to identifying a rendering pass that renders in screen space: You renderer can simply check if the flag is either set or not set and decide in which of the two cases to be visible.

```C#
Vector3 myWorldPos = this.gameobj.Transform.Pos;
return device.IsCoordInView(myWorldPos, TheBestCircleRadius);
```

Last, there is a simple visibility check: Assuming a circle with our bounding radius, could any of it be inside the viewing volume of the Camera that is asking? If yes, the object should be rendered. Otherwise, we can return `false` to avoid rendering it entirely for this frame and improve performance.

## Option B: Deriving From `Renderer`

When writing a custom renderer that does the usual and simply renders a world space object, we can avoid duplicating some of the code that you saw in the `ICmpRenderer` version above. Instead of implementing the interface directly, derive your Component class from the abstract `Renderer` Component that [does some of the boilerplate things](https://github.com/AdamsLair/duality/blob/master/Duality/Components/Renderer.cs) for you. Our simplified implementation of the circle renderer would look like this:

```C#
public class SimpleCircleRenderer : Renderer
{
	private const float TheBestCircleRadius = 50.0f;
	
	public override float BoundRadius
	{
		get { return TheBestCircleRadius; }
	}

	public override void Draw(IDrawDevice device)
	{
		// Draw things!
	}
}
```

As a bonus, the base class also allows to assign your custom renderer to any of the visibility groups in the editor. Simple, isn't it?

# Implementing Drawing Code

In a somewhat similar way, we have two approaches for implementing our drawing code: A very high-level one using the `Canvas` helper class, and the bottom-line by talking to `IDrawDevice` directly.

## Using the `Canvas` Class

The `Canvas` class allows us to draw geometric shapes easily without worrying too much about the details. Our circle renderer could look like this:

```C#
public override void Draw(IDrawDevice device)
{
	// Prepare a Canvas object to make drawing easier
	Canvas canvas = new Canvas(device);
	
	// Where are we in world space?
	Vector3 pos = this.GameObj.Transform.Pos;
	
	// Draw things!
	canvas.State.ColorTint = ColorRgba.Green;
	canvas.FillCircle(pos.X, pos.Y, pos.Z, TheBestCircleRadius);
}
```

If you want to slap a texture on that circle, render it additively or with a special shader, use `canvas.State.SetMaterial`. You'll also find some other properties that will allow you to specify additional parameters, like depth offset, the applied region of the texture, Font to use for text rendering and so on.

## Using the `IDrawDevice` Interface

ToDo

# Example: A Custum HUD Renderer

ToDo