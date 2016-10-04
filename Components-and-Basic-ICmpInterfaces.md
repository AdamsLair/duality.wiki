# The Beginning
A **`Component`** is how one would primarily drive logic in a Duality-based game. But what is a Component, really? Just some magical black box you derive from in order to be able to attach your custom code to a GameObject? Or something more?

# Magical Black Box
Okay, so maybe it is a kind of a black box.

A Component provides the basic facilities that you'd expect from something of the moniker; it can be attached to a GameObject, it can run code (more on how later), you can get a reference to it from a Scene, and so on. It is not possible to add more than one Component of the same type to a GameObject, in order to avoid ambiguity, and a single Component may not belong to multiple GameObjects.

To make a custom component, you must derive (inherit) from it:
```cs
using Duality;

namespace MyNamespace
{
	public class MyCustomComponent : Component
	{
	}
}
```
There! Now we have a shiny new custom component, ready for action!

# Contents of the Box
A Component has a few properties and functions that you might find handy when writing a game in Duality:

##### Properties:
* `bool` `Component.Active`: Whether the component and its parent GameObject is currently active in the scene.
* `bool` `Component.Disposed`: Whether the component has been disposed (deleted/removed). Disposed components should be treated as effectively null references.
* `bool` `Component.ActiveSingle`: Whether the component is currently active in the scene; ignores the parent GameObject's activation status.
* `GameObject` `Component.GameObj`: The GameObject this Component belongs to; its parent.

##### Functions:
* `void` `Component.DisposeLater()`: Schedule the Component for disposal (deletion/removal) at the end of the current update cycle.
* `Component` `Component.Clone()`: Create a deep copy of the Component.

Note that these aren't *all* the members of Component, just the ones you're most likely to be working with.

# Ready for Action
...and how do we get Components to "act", exactly?

Components in Duality do not have any basic initialization, shutdown, or update functions associated with them. Actually, the custom component in the example above won't even be considered as a Component that *can* initialize, shut down, or update!  
Why is this, you ask? This is because Duality classifies and gives functionality to components based on what ***interfaces*** they implement.

There are two basic interfaces you should be aware of: `ICmpInitializable` and `ICmpUpdatable`.

# ICmpInitializable
As the name suggests, ICmpInitializable is the interface to implement if you want your custom component to initialize, **and/or** shut down.

There are a few "contexts" in which a Duality component can be initialized or shut down in. Your code must check for the context and act accordingly.

Let's extend our earlier example:
```cs
using Duality;

namespace MyNamespace
{
	public class MyCustomComponent : Component, ICmpInitializable
	{
        private int _magicNumber = 0;

        void ICmpInitializable.OnInit(Component.InitContext context)
        {
            if (context == InitContext.Activate)
            {
                this._magicNumber = 42;
            }
        }

        void ICmpInitializable.OnShutdown(Component.ShutdownContext context)
        {
            if (context == ShutdownContext.Deactivate)
            {
                this._magicNumber = 0;
            }
        }
	}
}
```
I admit, not the best example. So, what did we just add?  
Anything implementing ICmpInitializable interface must implement two functions, `ICmpInitializable.OnInit(Component.InitContext)` and `ICmpInitializable.OnShutdown(Component.ShutdownContext)`. The context provided to each function will be different based on where and when it is called by Duality. Let's look at these contexts and what they mean:

#### InitContexts
* `InitContext.Activate`: The Component is being activated, which can be the result of activating it, its parent GameObject, or adding it or its parent GameObject to the current Scene, *or* entering a Scene where this Component is registered.
* `InitContext.AddToGameObject`: The Component has just been added to a GameObject.
* `InitContext.Loaded`: The Component has been fully loaded.
* `InitContext.Saved`: The saving process for this Component has finished.

Out of these, the one you are most likely to be using most frequently is `InitContext.Activate`, since it is where most initialization logic makes sense to be in.

#### ShutdownContexts
* `ShutdownContext.Deactivate`: The flip side of `InitContext.Activate`. The Component is being deactivated, which can be a result of deactivating it, its parent GameObject, or removing it or its parent GameObject from the current Scene, *or* leaving a Scene where this Component is registered.
* `ShutdownContext.RemovingFromGameObject`: The Component is being removed from its parent GameObject.
* `ShutdownContext.Saving`: The saving process for this Component is about to start.

Again, the context you are most likely to be using most frequently is `ShutdownContext.Deactivate`, since that's where most shutdown logic would probably go.

So, with that out of the way, the earlier example hopefully makes sense. We change the value of `_magicNumber` to `42` whenever the Component is initialized, and we change it back to `0` whenever the Component is shut down.

# ICmpUpdatable
This is probably the interface you will be seeing the most of when working with Duality. Any Component implementing this interface will be able to run its own per-frame logic. This is also probably the easiest one to implement; no checking for context, no bureaucracy. Just a function and its code:
```cs
using Duality;

namespace MyNamespace
{
    public class MyCustomComponent : Component, ICmpUpdatable
    {
        private int _magicNumber = 0;

        void ICmpUpdatable.OnUpdate()
        {
            this._magicNumber++;
        }
    }
}
```
Again, not a very useful example, but see? It's even easier to implement than ICmpInitializable!

# The End
A Component is the basic building block of logic in your Duality-powered game, and it's criminally trivial to add functionality to it.  
Composition over inheritance is a principle that is supported by Duality's Component system (though by no means are you locked into it), and it can be used to great effect to power GameObjects in your game. For example, make any GameObject able to take damage with a `Damageable` component, or make it a damage dealer with a `Damager` component.  
The only limit is your imagination (also CPU clock cycles and memory).