All beginnings are difficult. Taking first steps in the realms of a new software library can be pretty rough, especially when you're new to programming or your development environment. This tutorial is here to make things a little bit easier and guide you through your first project setup using the Duality framework.

<h1>What is Duality?</h1>

Answering this question extensively isn't really in the scope of this tutorial - but you probably should know what we're dealing with. You can read all about it on the <a href="http://duality.fetzenet.de/">official website</a>, here's a short version however:
<ul>
    <li>It's an extensible 2D game engine.</li>
    <li>It comes with a visual editor.</li>
    <li>Free and Open Source.</li>
    <li>Based on C# and OpenTK.</li>
    <li>Built around a plugin system.</li>
    <li>Allows fast prototyping.</li>
</ul>
Enough with the feature circus. Let's begin.

<h1>Installing Duality</h1>

Your first steps should be to check whether your system meets all the requirements for developing using Duality. Don't worry. There aren't many:
[list=1]
*  Make sure that the **.Net Framework 4.0** (or higher) is installed on your system. It usually is, since it comes with Windows Update and is a requirement for a lot of modern applications. If you're not sure whether to get it or not, you may just [download it](https://www.google.de/#hl=en&q=.net+framework+4.0) and let the installer decide.
*  Next, you're going to need **Visual Studio**, which will be your main tool for writing source code. If you happen to have a professional version of it laying around, you can use that one. Otherwise, you can get a free version from Microsoft, just look for [Visual C# Express](https://www.google.de/#hl=en&q=Visual+Studio+C%23+Express). Download it and install it.
*  Now get the [latest binary package](http://dualitybin.fetzenet.de/) of Duality. It should be a .zip file. Extract it and run **[tt]DualityEditor.exe[/tt]**. You should see a splash screen followed by the Duality environment.

That's it! You have successfully installed Duality.

[center][attachment=16613:DualitorSplash.png][/center]

<h1>Setting up a Project</h1>

Each application handles its files and projects differently, but most of them detach project from application. Duality doesn't do that. Each project you set up comes with its own version of engine and editor and there is no central location in which the "Duality Editor Application" resides.

While this approach may sound ridiculous at first, there is a practical reason for it: Duality is still under development and backwards compatibility can not always be guaranteed. Looking at long term development, it can't be entirely ruled out that there are updates that will break projects set up in previous versions of Duality. By carrying its own version of engine and editor, each project will remain safely play- end editable. Although you can still update them manually, old projects can live on without issues.

<p>A Duality project spans the folder in which editor and engine application are located, as well as all of its subfolders. Thus, the folder to which you've extracted the binary package during installation already **is** a Duality project! It hasn't been set up specifically, but still: Nothing prevents you from developing your game right there. While setting up a new project can be as easy as copying a folder, Duality also has a [tt]New Project[/tt] dialog that allows you to do some more advanced setup. Select [tt]File / New Project...[/tt] to create a new project:</p>

[center][attachment=16632:NewProjectMenu.png][/center]

You will see the following dialog. Select [tt]Empty Project[/tt] as project template, select a destination folder and enter a name for your new project. It will be used for several purposes such as the name of your project folder, the default namespace of source code, etc.

[center][attachment=16631:NewProjectDialog.png][/center]

After clicking the Ok button, Duality will configure the new project and launch the project-local editor application.

<h1>Editor Layout</h1>

There you are, sitting in front of your computer screen and staring at some grey-ish thing named Dualitor. What next? Where is the game content going to be? When do you get to write some code? What are all these areas and why are they [i]all empty?[/i] Well. May I Introduce?

[center][attachment=16623:DualitorViews.png][/center]
[list=1]
* **Project View:** This area is essentially a filtered file system browser rooted at your project's Data folder. In other words: This is where all your game content goes. It shows all the Resources your project has and the ones that are embedded in Duality itself. The latter ones are called [tt]Default[/tt] and are always available.
* **Scene View:** While the Project View deals with Resources, the Scene View deals with Gameobjects and Components. It shows the contents of the currently active Scene as a hierarchial scene graph.
* **Camera View:** Shows the currently active Scene from a camera objects viewport. You can navigate by turning the Mouse Wheel or holding Middle or Right Mouse Button. Try it! If you don't quite get a feel for this kind of navigation, there is also an alternative set of camera controls: When holding the Space Bar, you can drag and turn the scene around using both Mouse Wheel and Left / Right Mouse Buttons. In the upper right of the Camera View, you can select a single Editing State and multiple View Layers. By default, the Scene Editor should be active, as well as the Grid Layer. Note that you can open as many Camera Views as you like, just select [tt]View / Camera View[/tt].
* **Object Inspector:** As in most other applications, you will occasionally select objects. The Object Inspectors job is to show their properties and allow you to edit them. If you open multiple Object Inspectors using [tt]View / Object Inspector[/tt], selection changes will be split among them.
* **Advisor:** Especially useful for beginners, the Advisors job is to provide helpful information about whatever your Mouse Cursor is currently hovering over. If you want to know what a specific Button, Property or Object does, try hovering over it and take a look at what the Advisor tells you. For more detailed information, press F1 while hovering over something - it will open an external help file whenever such topic is available. If you accidently close the Advisor, you'll find it under [tt]Help / Advisor[/tt].
* **Log View:** Logging is a powerful debugging device and the Log View provides a clean look at what your game, engine and editor are writing to their logs. If expected errors occur, they will be logged. If unexpected errors occur, they will be logged as well. Ideally, both shouldn't happen - but you know how it is. The Log View helps you keep an eye on problems.


<h1>Building a Scene</h1>

Time to get your hands on actual development. Let's start with something simple, a space shooter maybe. Space has the advantage of being completely empty, which naturally ressembles the state of a new project, so we're authentic right from the beginning. All we need to do now is fill the void with [i]stuff[/i]. Here's a background and a space ship. Download them:

[center][attachment=16637:SpaceBg.png][/center]
[center][attachment=16636:ShipOne.png][/center]

Grab the image files you downloaded, drag them onto the Dualitor and drop them at the Project View. Two new **Pixmap** Resources will appear; Pixmap is short for [i]pixel map[/i] and represents an image as it has been imported into Duality's Resource file format. Resources are project-global data that represent your game's content. Note that, once imported, Resources are quite self-sufficient and never rely on external files to get their data from. You can safely delete the two files you downloaded and those Pixmaps just don't mind.

[center][attachment=16627:ImportResources.png][/center]

However, Resources are just some static data and space certainly isn't filled with [i]data[/i]. It's filled with objects, so let's construct some. Select the two Pixmaps in the Project View and dragdrop them onto the Camera View or Scene View. You will see two objects appear: A space ship and the background. You can move, rotate or scale them around in the Camera View.

[center][attachment=16619:CreateObjects.png][/center]

Before proceeding we should take a closer look at what just happened. It was a single dragdrop action to create two Gameobjects from two Pixmaps, but Dualitor did a lot of things in the background to make that possible. First, look at the Project View: You'll notice that there now are six Resources instead of two! The thing is, plain, raw pixel data isn't sufficient for being used during the rendering process. It needs to be configured and transferred to the graphics card, which is what a **Texture** Resource represents. But a single Texture isn't enough either, since one might use multiple textures and additional data to display a single object. Describing how to display a single object is the job of **Material** Resources.

[center][attachment=16616:AutoGenResources.png][/center]

When you dragged your newly created Pixmaps into the Scene or Camera View, Duality recognized that you were about to create some objects using them - so it quickly provided the appropriate Textures and Materials as well. You could have created them yourself beforehand, but since you didn't, Duality did. 

<h2>Editing Gameobjects</h2>

Now take a look at the Gameobjects that have been created by your dragdrop action. They are displayed as yellow boxes in the Scene View. Expand them and you will see that each of those objects in fact seems to consist of two pieces: Transform and SpriteRenderer. 

[center][attachment=16615:AutoGenGameObjects.png][/center]

These pieces are called Components and they are what all Gameobjects get their behavior and properties from. Each Component carries one single bit of functionality and cares for nothing else: **Transform** provides Position, Rotation and Scale properties to locate an object in space. **SpriteRenderer** displays an object as a sprite. A Gameobjects job is to take a group of distinct Components and pack them together into one entity, so the resulting objects are both located in space and rendered as a sprite. Since each Gameobject is composed dynamically, adding or removing functionality to existing objects is easy, as it purely depends on what Components it carries.

If you navigate through the current Scene (Remember: Mouse Wheel / Right Mouse Button) you will notice that both ship and background are placed on the same layer: The background doesn't really seem far away and it might even show up in front of the ship! That's not how it should look like, so let's change it. Select the [tt]SpaceBg[/tt] Gameobject and the Object Inspector will display its properties, tabbed by Component. Open the Transform tab by clicking the plus sign on its left. Set the **Position** property to (0, 0, 9500). These coordinates describe the object's location in X (left to right), Y (top to bottom) and Z (near to far).

[center][attachment=16630:MoveSpaceBg.png][/center]

When moving the Camera View now, the background has the appropriate distance but is far too small to cover our view. Set the **Scale** property to 25 in order to compensate. Move again to see if it looks good and adjust Position and Scale until you're content.

[center][attachment=16635:ScaleSpaceBg.png][/center]

To prevent us from accidently selecting, moving or scaling the background object from now on, right-click on it in the Scene View and select [tt]Lock / Hide[/tt] object. This is a pure editor setting that will have no effect on the actual game environment. Locked objects will appear greyed out in the Scene View and cannot be selected by hovering or clicking inside the Camera View.

[center][attachment=16629:LockSpaceBg.png][/center]

<h2>Physics and Collision Detection</h2>

After configuring the background, we should do the same for the player ship. Right now, it isn't different from the background object at all: A sprite located somewhere in space, not able to do anything useful. Our goal is to make it fly around based on user input. There are at least two methods to achieve that - both require some programming, but are based on different concepts:
[list=1]
* In the first approach, we might just listen for user input and directly interfere with the Transform properties Position and Rotation, which is very easy to handle and allows us direct control over all the math behind player movement. This is good if we don't require physically "correct" behavior and don't want physics to interfere with the game code.
* On the other hand, there is the physics-driven approach. Instead of doing the math ourselves, we can just define the object's physical shape and apply forces to it like a thruster would. The main advantage is flexibility towards physical object interaction and a believable collision response right from the beginning.
For this tutorial, we'll use the second approach. Right-click on the player ship Gameobject and select [tt]New / Physics / RigidBody[/tt]. A RigidBody defines an object's shape and other physical properties like mass, friction or restitution. Rigid bodies can collide and interact with each other. Note that Duality physics is purely two-dimensional. An object's Z value is simply ignored during simulation.

[center][attachment=16614:AddRigidBody.png][/center]

By default, RigidBody Components assume a circular shape. Since our space ship isn't a ball, we should fix that. Click on the Camera View combobox that says [tt]Scene Editor[/tt] and switch it to [tt]RigidBody Editor[/tt].

[center][attachment=16638:SwitchToRigidBodyEditor.png][/center]

You should see the ship object and an overlay that shows its physical shape - a circle. Select and delete it to make way for a more accurate representation. Now use the shape tools in the toolbar above to define a new shape. (Keep in mind that you can always zoom in using the Mouse Wheel.) It doesn't matter how many primitives you add or how you configure them - as long as they belong to a single RigidBody, they will act as one physical object.

However, there are two things to keep in mind:
[list=1]
* By default, an object's mass is calculated based on the total area occupied by all of the primitive shapes. Overlapping shapes might make an object appear unusually heavy - you might want to avoid (or use) that. If you aren't content with the automatic mass calculation, you can always enter an explicit value in the respective RigidBody property.
* Each shape adds a little complexity to the physical simulation. For performance reasons, you should always use the simplest shape that you can get away with. When defining polygons, each edge adds complexity. Circles are generally easiest to calculate but aren't always suitable.

[center][attachment=16622:DefineShipShape.png][/center]

<h2>Testing the Scene Setup</h2>

After defining the ship's shape, be sure to switch back to the Scene Editor mode. Let's see what happens when we run the game. In Duality, you don't need to actually run the game to see that: The editing environment has a built-in testing mode called **Sandbox**, which allows you to see the game in action while at the same time being able to use full editing functionality. The current Scene's state is saved when entering the Sandbox and restored after exiting it. However, the current Scene has never been saved anywhere, so we better do it now. Click on the [tt]Save Scene[/tt] button in the Scene View and a new Scene Resource will appear in the Project View. Enter a suitable name and hit return to accept.

[center][attachment=16634:SaveScene.png][/center]

The current Scene is now safely stored in the Resource file that you've just named. A **Scene** Resource represents a single level or stage of your game. When double-clicking a Scene Resource in the Project View, it will be opened for editing. You don't need to do that now, because the Scene you just saved is still open. Let's see what happens when entering the Sandbox. Click [tt]Enter Sandbox mode[/tt] in the toolbar and watch. [i]Here's a hint: Zoom out a little before you do it.[/i]

[center][attachment=16625:EnterSandboxMode.png][/center]

As you will notice, the ship falls down. Why? Because by default, Duality applies gravity to all physical objects. In space, however, there shouldn't be any gravity. To fix that, exit the Sandbox mode (This is important - otherwise, your changes will be reset after doing so later on), select the Scene Resource in the Project View and adjust its **GlobalGravity** property to (0, 0). When you hit Play again, the space ship will no longer fall down. 

The Sandbox is a good way to test how certain things behave when running the game, and you can use all of Dualitor's editing functionality during debug sessions. You can even go one step further and actually play the game inside the editor. The Camera View has a special mode for that. It's called [tt]Game View[/tt] and can be selected the same way you selected the [tt]RigidBody Editor[/tt] before. However, we don't want to lose the Scene Editor so it'll be best to open a second Camera View. Click on [tt]View / Camera[/tt]. 

[center][attachment=16618:CreateCamView.png][/center]

A new Camera View will open tabbed to the existing one. Grab the tab and and drag it onto the bottom of the screen to lay them out next to each other.

[center][attachment=16628:LayoutCamView.png][/center]

Now that we have both views aligned vertically, switch the new one from [tt]Scene Editor[/tt] to [tt]Game View[/tt]. It will now show you the current Scene view the same way it would when running the game. But why is it [i]all black?[/i] Did we miss something?

Yes, we actually did: While each Camera View provides its own internal Camera object to observe the Scene for editing purposes, we never created an actual Camera object for the game itself. When using the [tt]Game View[/tt] mode, we see the Scene through the eyes of its observer - but there is none! Only the two Gameobjects for player ship and background, but neither of them carries a Camera Component. So let's create a Camera object for our Scene.

[center][attachment=16617:CreateCamera.png][/center]

Right-click on an empty spot in the Scene View and select [tt]New / Graphics / Camera[/tt]. You will notice that the Game View now shows our background image, but not the space ship. That's because it is too near to be seen. Select the newly created Camera object and set its Position to (0, 0, -500). You should now see both background and space ship in the Game View. 

[center][attachment=16626:GameViewWithCamera.png][/center]

To be complete, right-click on the Camera Gameobject in the Scene View and select [tt]New / Sound / SoundListener[/tt]. This will allow our Camera object to not only receive visuals, but also audio of any kind. 

[center][attachment=16620:CreateSoundListener.png][/center]

<h1>Writing Code</h1>

Enough with all the preparations. Time to write some code! Click on the [tt]Open Sourcecode[/tt] button in the upper left to bring up Visual Studio (or Visual C# Express) with the game plugin project open. While other game frameworks are referenced and used by your own code, Duality does the reverse: In a Duality game, it's not your code that is using the engine - the engine is using your code! Every custom Component, each and every feature you implement is compiled to a Plugin .dll file, which Duality will load and use as it sees fit. The Visual Studio solution that is opened using that button contains a new project that is a fully configured Duality Plugin - ready to be filled with your code.

[center][attachment=16633:OpenSourcecode.png][/center]

In the Solution Explorer you will see two code files are already part of the project: [tt]CorePlugin.cs[/tt] and [tt]YourCustomComponentType.cs[/tt]. The first one identifies your Duality plugin and provides an interface for global logic. For now, leave it alone. Instead, rename [tt]YourCustomComponentType.cs[/tt] to [tt]Player.cs[/tt] and do the same to the class that is defined within this file. Open it and you should see the following code:

[code]
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

using Duality;

namespace YourFirstProject
{
    [Serializable]
    public class Player : Component
    {

    }
}
[/code]

It defines a class named Player that derives from the Component base class. This is the primary way to introduce new logic to Duality: By defining custom Components that can then be added to Gameobjects in the editor. Let's implement some basic player ship logic step by step:
[list=1]
* First add [tt]using[/tt] directives for the namespaces [tt]Duality.Components.Physics[/tt], [tt]OpenTK[/tt] and [tt]OpenTK.Input[/tt]. That way we won't have to call all those classes we'll be using by their full name.
* Right after the [tt][Serializable][/tt] attribute, add a new [tt][RequiredComponent(typeof(RigidBody))][/tt] attribute. This will tell engine and editor that our player logic will always require its Gameobject to also have a RigidBody. We'll need it to apply user input forces to it.
* Let Player not only derive from [tt]Component[/tt], but also implement the [tt]ICmpUpdatable[/tt] interface. It will allow us to do one update per frame cycle by providing a suitable method definition. Your class definition line should look like this: [tt]public class Player : Component, ICmpUpdatable[/tt].
* Click on [tt]ICmpUpdatable[/tt] and a tiny blue square will appear to its left. When hovering over it, a context menu will appear. Open it and select [tt]Implement interface explicitly[/tt]. Visual Studio will add some lines of code for you. Remove [tt]throw new NotImplementedException();[/tt] from its body so we can insert our own implementation.
* Before checking user input or applying forces, we'll need to retrieve the RigidBody Component to work on. The best way to obtain a reference to it is to ask our Gameobject: [tt]RigidBody body = this.GameObj.RigidBody;[/tt].
* Now that we are prepared, we can check for user input. [tt]if (DualityApp.Keyboard[Key.Left])[/tt] (If the player presses the left key), [tt]body.ApplyLocalForce(-0.0001f);[/tt] (apply a small counter-clockwise rotation force).
* Implement the same for the right key and a small clockwise rotation force.
* If neither the left nor the right key is pressed, we want the ongoing rotation to stop: [tt]body.AngularVelocity -= body.AngularVelocity * 0.1f * Time.TimeMult;[/tt]. Each frame, a tenth of the current velocity is subtracted. We'll need to multiply that value by [tt]Time.TimeMult[/tt] to account for Duality's variable time step: Not all frames take the same amount of time. A game might run fast on one machine (many frames per second) and slow on the next (few frames per second). To be sure that the underlying logic always executes at the same speed, there is [tt]Time.TimeMult[/tt] to compensate: At 60 FPS, it will equal exactly [tt]1.0f[/tt], leaving all calculations as they are. If we run at 120 FPS (i.e. twice as fast), it becomes [tt]0.5f[/tt] so each frame is doing half the work and everything adds up roughly the same it does at 60 FPS. When running at 30 FPS (half as fast), it will be [tt]2.0f[/tt] to compensate in the other direction. You get the idea.
* Check for more user input! [tt]if (DualityApp.Keyboard[Key.Up])[/tt] (If the player presses the up key), [tt]body.ApplyLocalForce(Vector2.UnitY * -0.2f * body.Mass);[/tt] (apply a small local upward force). By multiplying that force with the bodies mass, we prevent the movement from behaving different for differently weighted objects: For heavier object we simply apply more force, for lighter ones less.
* Implement the same for the down key and a small local downward force.

By now, your custom Player Component should look something like this:

[code]
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

using Duality;
using Duality.Components.Physics;

using OpenTK;
using OpenTK.Input;

namespace YourFirstProject
{
    [Serializable]
    [RequiredComponent(typeof(RigidBody))]
    public class Player : Component, ICmpUpdatable
    {
        void ICmpUpdatable.OnUpdate()
        {
            RigidBody body = this.GameObj.RigidBody;

            if (DualityApp.Keyboard[Key.Left])
                body.ApplyLocalForce(-0.0001f);
            else if (DualityApp.Keyboard[Key.Right])
                body.ApplyLocalForce(0.0001f);
            else
                body.AngularVelocity -= body.AngularVelocity * 0.1f * Time.TimeMult;

            if (DualityApp.Keyboard[Key.Up])
                body.ApplyLocalForce(Vector2.UnitY * -0.2f * body.Mass);
            else if (DualityApp.Keyboard[Key.Down])
                body.ApplyLocalForce(Vector2.UnitY * 0.2f * body.Mass);
        }
    }
}
[/code]

That's all we need for now. Right-click on the [tt]CorePlugin[/tt] project (not the .cs file) in the Solution Explorer and select [tt]Build[/tt] to compile the Plugin. Now switch back to the Dualitor - it will notice that you recompiled and automatically reload the Plugin. Now right-click on the player ship Gameobject in the Scene View and select [tt]New / YourFirstProject / Player[/tt]. Enter the Sandbox mode. Fly using the arrow keys.

<h1>Run, Debug and Publish</h1>

Running your game in the editor is fine as a first test - but sooner or later, you'll want to publish your game, or run it as a standalone application. That application is called **[tt]DualityLauncher.exe[/tt]** and is also available through the editor UI. Click on the [tt]Run Game[/tt] button in the toolbar.

[center][attachment=16639:RunGameButton.png][/center]

You will see a Console window popping up (this won't show up when running outside the editor), followed by your game (it runs windowed). After a few moments of tense anticipation, you will see.. nothing. Black emptiness. Why doesn't it show the Scene we just tested in the editor? Easy: Because we never told it to do so. In general, Duality applications can be configured in various ways: While [tt]UserData[/tt] holds anything you'd expect to appear in a games Options or Setup menu, there is also the so called [tt]AppData[/tt] which carries everything else: Version numbers, author names, universal constants - and the starting Scene. To assign our new Scene as starting Scene, click on [tt]Settings / Application Data[/tt].

[center][attachment=16624:EditAppData.png][/center]

Then, grab our test Scene Resource from the Project View and drag it onto the [tt]StartScene[/tt] property in the Object Inspector. When clicking [tt]Run Game[/tt] again (or running [tt]DualityLauncher.exe[/tt] manually), you should see the test Scene and be able to fly around using your space ship. In case you want to do it in fullscreen mode, click on [tt]Settings / Default User Data[/tt] and set the [tt]GfxMode[/tt] property to [tt]Native[/tt]. [i]Beware: We didn't yet implement any way to end the game, so you'll probably need the task manager to shut down the game from fullscreen.[/i]

There is also a third way to run the game and it is especially useful for debugging: Switch to Visual Studio and click [tt]Start Debugging[/tt] or press [tt]F5[/tt]. Not only will it run the game as standalone application, it will also attach the debugger. Try it! Set a breakpoint in your custom Player Component code and step through it.

[center][attachment=16621:DebugGameBreak.png][/center]

If you happen to use a professional version of Visual Studio, you can also attach the debugger manually - to both the standalone app and the editor. However, the express version might not support this, so you'll only be able to debug as described above.

Publishing your game is as easy as cloning your project folder and deleting a couple of unnecessary files, depending on what you want the end user to have access to. The following files can be safely deleted before packing a Release version of your game:

* [tt]logfile.txt[/tt]: The launcher application's log file. Will be rewritten after each start.
* [tt]logfile_editor.txt[/tt]: The editor's log file. Will be rewritten after each start.
* [tt]perflog.txt[/tt]: The launcher application's performance report file. Will be rewritten after each start.
* [tt]perflog_editor.txt[/tt]: The editor's performance report file. Will be rewritten after each start.
* [tt]Backup[/tt]: An automatically generated backup folder while editing project Resources. Never accessed.
* [tt]Source/Media[/tt]: A temporary folder that holds source media files while editing them. Can be safely deleted without losing any data.
* [tt]Source/Code[/tt]: Holds the project's source code. It's your choice whether you deliver it or not.

In case you don't want to deliver the editor application with your game, you can also remove the following:

* [tt]DualityEditor.exe[/tt]: The editor.
* [tt]DualityEditor.exe.config[/tt]: Some runtime configuration for the editor app.
* [tt]DualityEditor.pdb[/tt]: Debug symbols for the editor.
* [tt]DualityEditor.xml[/tt]: XML documentation for Visual Studio Intellisense.
* [tt]Duality.xml[/tt]: More XML documentation.
* [tt]OpenTK.xml[/tt]: Even more XML documentation.
* [tt]DDoc.chm[/tt]: API reference for Duality.
* [tt]editoruserdata.xml[/tt]: Editor layout and settings.
* [tt]designtimedata.dat[/tt]: Design-time data for GameObjects such as their locked / hidden state.
* [tt]Aga.Controls.dll[/tt]: Some Editor user interface library.
* [tt]CustomPropertyGrid.dll[/tt]: Some Editor user interface library.
* [tt]VistaBridgeLibrary.dll[/tt]: Some Editor user interface library.
* [tt]WeifenLuo.WinFormsUI.Docking.dll[/tt]: Some Editor user interface library.
* [tt]Windows7.DesktopIntegration.dll[/tt]: Some Editor user interface library.
* [tt]Plugins/*.editor.dll[/tt]: Duality editor plugins.
* [tt]Plugins/*.xml[/tt]: XML documentation of Duality plugins.

Although it might be tempting to hide your precious source code and game Resources from public access, delivering both editor and source code is highly encouraged! Everyone who plays your game will be able to create mods using the same tools you had - which will be a great contribution to your game's community.

<h1>What next?</h1>

If you're reading this, you've probably completed this tutorial. So far so good - but what you've got is hardly a game. There may be a lot of open questions, more than a quick intro article like this can cover. How to proceed? First of all, there is the integrated help system (called "Advisor", as you may recall) and the API reference you can invoke via F1 or by opening [tt]DDoc.chm[/tt] from the Duality installation package. It explains a lot of vital concepts and may prove to be a helpful source of information. When encountering problems that you can't seem to solve by yourself or just want to ask some questions, a visit to the <a href="http://forum.fetzenet.de/">Duality forums</a> might pay off. There are also some <a href="http://blog.fetzenet.de/">blog entries</a> that might prove helpful.

Other than that - learning by doing is a really powerful concept and Duality does its best to nudge you in the right direction. Explore the possibilities. Click all the buttons and use all the API methods. Create a game prototype. Even better: Create a lot of game prototypes. And most importantly: Have fun! :)

**2 Jul 2013**: Initial release