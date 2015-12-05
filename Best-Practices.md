The following is a list of best practices and common pitfalls for working with Duality. New users are advised to read this, advanced users are invited to edit and extend it.

## Best Practices

Ways to keep your code and workflow as clean, error-free and forward-compatible as possible.

### Coding

#### Use `ContentRef<T>` properly

This is already described [[in the article about Resources|Resource]], but it's mirrored here because it's so important.

### Workflow

#### Learn to use your Debugger

This might be obvious for some of you, but if you are new to programming and learn it with Duality, this might be the single most important lesson to learn when trying to figure out why something isn't working as expected: Use your debugger. This section can only provide a very limited introduction, but you'll quickly figure out the rest by yourself once you've passed that initial threshold.

* **Starting a Debug session** can be done by either clicking the `Debug Game` button in the Duality editor, or by clicking `Start Debugging` (The "play" button) in your plugin project in Visual Studio.
* **Attaching the Debugger** is a way to debug an application that is already running. This is done automatically when starting a debug session, but if you want to debug your plugin code while it's running in the editor, this is what you need: In Visual Studio, click `Debug / Attach to process...` and select `DualityEditor.exe` to enter debug mode within the Duality editor.
* **Setting a Breakpoint** will allow you to pause the running program at a specific point in your own source code. In Visual Studio, click on the leftmost vertical bar next to your code and a red dot will appear. When in a debug session, this is where the program will now halt.
* **Stepping through code** is what you usually do after hitting a breakpoint. You can step through your code line by line using `Step Over`, or run into a method call using `Step Into`. Wherever you are while you're stepping around, you can hover your cursor over variables to see their value and examine the state of each object.

Of course there's a lot more to is, but this will hopefully get you started.

## Common Pitfalls

Typical errors that can be easily avoided.

### Coding

#### Not checking `InitContext` in `OnInit`

The `ICmpInitializable` interface defines an `OnInit` method, which you can override to equip your `Component` with custom initialization behavior. However, many users forget to check for the `context` parameter that is provided! `OnInit` being called tells you nothing about _what_ kind of initialization is happening: Is the Component being activated? Loaded? Has it just been added to its GameObject for the first time? If you're doing something regardless of context, you will react to **all** of these contexts, which is almost certainly now what you wanted. In most cases reacting to `InitContext.Activate` is what's actually needed.

### Workflow

#### Ignoring Logged Errors

Duality has a logging system that knows three basic types of logs: Infos, Warnings and Errors. While developing and testing games with Duality, you should always keep an eye on the **Log View** in the editor, or the console window in your test runs.

* **Info** messages can safely be ignored, they're usually just providing context and tell you what happens.
* **Warning** messages are a reason for concern, but some of them are fine. They want you to look at them an investigate.
* **Error** messages in the log are **never** a good sign. Something is seriously wrong, and you should investigate immediately before continuing to work on your game. Even if the editor is able to recover from certain errors, others may lead to data loss or unexpected / erratic behavior when ignored. (_Hint:_ If you lost something, take a look at the `Backups` folder!)