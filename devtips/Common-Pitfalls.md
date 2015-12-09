The following is a list of best practices and common pitfalls for working with Duality. New users are advised to read this, advanced users are invited to edit and extend it.

# Best Practices

Ways to keep your code and workflow as clean, error-free and forward-compatible as possible.

## Coding

### Getting references to other objects

Say, you're developing the `FooComponent` and need to access a `GameObject` that is not its parent. But how do you get a reference to your target object? Here are some basic options; know their merits and flaws and use them wisely:

##### Finding objects by name

An easy, but fragile way that **should be avoided** in almost all cases. 

```C# 
GameObject obj = this.GameObj.ParentScene.FindGameObject("TheObjectImLookingFor");
obj.DoSomething();
```

* :x: Breaks when the object is renamed.
* :x: Tight coupling between source and target object.
* :x: Not reusable. You will need to change your code on a case-by-case basis.
* :x: Object is searched for in each call, which may or may not affect performance.

##### Finding objects using hierarchical relations

Asking for the current object's parent's second child's child. This approach **should be avoided** unless you know exactly what you're doing and why you're doing it. Not recommended in general.

```C# 
GameObject obj = this.GameObj.Parent.ChildAtIndex(1).ChildAtIndex(0);
obj.DoSomething();
```

* :x: Breaks when the Component is used in a different context than originally intended.
* :x: Tight coupling between the source object and the hierarchy surrounding it.
* :x: Not reusable, unless the same hierarchy is recreated.
* :x: Object graph is queried in each call, which may or may not affect performance.

##### Finding objects by Component

Find an object based on the Components that are attached to it. Either use a semantically matching existing Component, or create a new, empty "tag" Component you can attach to the object(s) in question.

```C# 
GameObject obj = this.GameObj.ParentScene.FindGameObject<BarComponent>();
obj.DoSomething();
```

* :four_leaf_clover: Dynamically retrieves objects based on their traits and behavior.
* :four_leaf_clover: No direct coupling between source and target object.
* :four_leaf_clover: Limited reusability, depending on the context.
* :four_leaf_clover: Works great for groups of Components, or even just Components implementing a certain interface.
* :x: Doesn't really work for a single, specific object.
* :x: Object is searched for in each call, which may or may not affect performance.

##### Assigning objects in the editor

Defining a public property in your source Component, which can be assigned by the user in the editor.

```C# 
public class FooComponent
{
    // Also works fine with Components of any type, or lists of objects.
    private GameObject target;
    public GameObject TargetObject
    {
        get { return this.target; }
        set { this.target= value; }
    }
}
```

* :four_leaf_clover: The reference is already there - no need to search objects at all. Fast!
* :four_leaf_clover: No direct (source code) coupling between source and target object.
* :four_leaf_clover: Really good reusability, the user can assign what is needed and adapt.
* :x: Not a good match in dynamic situations where the target object(s) isn't known until the game runs.

### Use `ContentRef<T>` properly

This is already described [[in the article about Resources|Resource]], but it's mirrored here because it's so important.

### Deal with null

When retrieving other GameObjects, external or non-required Components, Resources and object instances in general, always assume that they may be `null` and deal with the case gracefully. Letting a null reference Exception occur may be a viable option under certain circumstances, but doing so inadvertently may have a negative impact on your workflow in the editor, where this may lead to unexpected behavior.

## Workflow

### Learn to use your Debugger

This might be obvious for some of you, but if you are new to programming and learn it with Duality, this might be the single most important lesson to learn when trying to figure out why something isn't working as expected: Use your debugger. This section can only provide a very limited introduction, but you'll quickly figure out the rest by yourself once you've passed that initial threshold.

* **Starting a Debug session** can be done by either clicking the `Debug Game` button in the Duality editor, or by clicking `Start Debugging` (The "play" button) in your plugin project in Visual Studio.
* **Attaching the Debugger** is a way to debug an application that is already running. This is done automatically when starting a debug session, but if you want to debug your plugin code while it's running in the editor, this is what you need: In Visual Studio, click `Debug / Attach to process...` and select `DualityEditor.exe` to enter debug mode within the Duality editor.
* **Setting a Breakpoint** will allow you to pause the running program at a specific point in your own source code. In Visual Studio, click on the leftmost vertical bar next to your code and a red dot will appear. When in a debug session, this is where the program will now halt.
* **Stepping through code** is what you usually do after hitting a breakpoint. You can step through your code line by line using `Step Over`, or run into a method call using `Step Into`. Wherever you are while you're stepping around, you can hover your cursor over variables to see their value and examine the state of each object.

Of course there's a lot more to is, but this will hopefully get you started.

# Common Pitfalls

Typical errors that can be easily avoided.

## Coding

### Not checking `InitContext` in `OnInit`

The `ICmpInitializable` interface defines an `OnInit` method, which you can override to equip your `Component` with custom initialization behavior. However, many users forget to check for the `context` parameter that is provided! `OnInit` being called tells you nothing about _what_ kind of initialization is happening: Is the Component being activated? Loaded? Has it just been added to its GameObject for the first time? If you're doing something regardless of context, you will react to **all** of these contexts, which is almost certainly now what you wanted. In most cases reacting to `InitContext.Activate` is what's actually needed.

## Workflow

### Ignoring Logged Errors

Duality has a logging system that knows three basic types of logs: Infos, Warnings and Errors. While developing and testing games with Duality, you should always keep an eye on the **Log View** in the editor, or the console window in your test runs.

* **Info** messages can safely be ignored, they're usually just providing context and tell you what happens.
* **Warning** messages are a reason for concern, but some of them are fine. They want you to look at them an investigate.
* **Error** messages in the log are **never** a good sign. Something is seriously wrong, and you should investigate immediately before continuing to work on your game. Even if the editor is able to recover from certain errors, others may lead to data loss or unexpected / erratic behavior when ignored. (_Hint:_ If you lost something, take a look at the `Backups` folder!)