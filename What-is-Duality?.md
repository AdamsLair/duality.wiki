<img class="alignright size-full wp-image-194" style="background-color: transparent; border: none;" title="Duality" alt="" src="http://www.fetzenet.de/blog/wp-content/uploads/DualityIcon256.png" width="256" height="256" />

Developing games is a rewarding endeavour - but also a difficult one. It really takes time to do most of the programming, create lots of game content and finally stitch it all together. This holds true especially when there are no tools for content integration and testing - or you're the only one maintaining them.
Duality is a flexible 2D game framework written entirely in C# - and it's here to make things a little easier for you. It provides both an extensible game engine and a visual editor to match. There will be no need for a level editor, testing environment or content manager because Duality is all that by itself. And best of all: _It's free._

#Game Engine

<img class="alignleft size-medium wp-image-180" title="Duality Framework Design" alt="" src="http://www.fetzenet.de/blog/wp-content/uploads/DualityArchitecture-271x300.png" width="271" height="300" />

The main goal of Duality is to help you developing your game - not biasing it by limiting you to use predefined elements. Duality is not a game maker. Its an engine that delivers basics for you to expand.
To allow you to do that, Duality is designed based on a plugin concept and able to load and reload plugins dynamically - even while the editor is still running! Notice some strange behavior? Just pause the game, tweak the source code, recompile and resume.
The **Core Plugin** contains your actual game logic. It's the place where scripting happens and game rules live. Since Duality is a [component-based game object system](https://www.google.com/search?btnG=1&amp;pws=0&amp;q=component-based+game+object+system), this is usually done by writing your own Component types which can then be used in game and editor.
An **Editor Plugin** on the other hand is there to help you extend the user interface you'll use when not writing source code. This is the place for custom content importers, preview generators, editor forms and whatever else you might need to improve your workflow.

#Visual Editor

<a href="http://www.fetzenet.de/blog/wp-content/uploads/dualitor4.jpg"><img class="alignright size-medium wp-image-596" title="Visual Editor" alt="" src="http://www.fetzenet.de/blog/wp-content/uploads/dualitor4-300x230.jpg" width="300" height="230" /></a>
When using Duality's visual editor, what you see is what you get. It's not only some GUI that emulates what your game might look like - there is actually an instance of your game running inside the editor and you are directly manipulating its state. You can even switch to Game Mode and play it while being able to use full editing functionality at the same time! <del>Cheating</del> Playtesting has never been easier.
Editor layout and composition are fully configurable and can easily be adjusted to fit your personal workflow and preferences - all based on an intuitive docking behavior similar to the one you might know from Visual Studio.
<a href="http://www.fetzenet.de/blog/wp-content/uploads/dualitor3.jpg"><img class="alignleft size-thumbnail wp-image-595" title="Visual Editor" alt="" src="http://www.fetzenet.de/blog/wp-content/uploads/dualitor3-150x150.jpg" width="150" height="150" /></a>Duality's editor does its best to integrate itself into your development environment and is designed to interact with Visual Studio or [Visual C# Express](http://www.microsoft.com/visualstudio/en-us/products/2010-editions/visual-csharp-express). A single mouse click generates a suitable Visual Studio solution containing a new game- or editor-plugin ready to be extended by your own source code. The editor is able to detect each recompile and automatically reloads plugins whenever necessary. When modifying content files externally, Duality will reload all related resources, allowing you to directly see the result of your adjustments.
If some parts of the editor are insufficient for your needs, Duality won't be a roadblock. Just extend it via your own plugin or use your own external tool. Duality's visual editor is designed to contribute to your workflow - not prevent you from optimizing it.

#Key Features (Engine)

<a href="http://www.fetzenet.de/blog/wp-content/uploads/Smooth_Anim.jpg"><img class="alignright size-medium wp-image-530" title="Smooth Animations" alt="" src="http://www.fetzenet.de/blog/wp-content/uploads/Smooth_Anim-300x234.jpg" width="300" height="234" /></a>

<ul>
	<li style="text-align: justify;">Duality is based on [OpenGL / OpenAL](http://www.opentk.com/) and [C# / DotNet 4.0](http://www.microsoft.com/en-us/download/details.aspx?id=17851)</li>
	<li style="text-align: justify;">Its **plugin architecture** easily allows you to extend Duality - both engine and editor are designed to flexibly interact with whatever you might add.</li>
	<li style="text-align: justify;">**Component-based GameObjects** provide a clear structure for game logic and allow your own additions to blend in seamlessly</li>
	<li style="text-align: justify;">Duality already covers most of **rendering**, **sound**, **user input** and **rigid body physics** - just waiting to be used.</li>
	<li style="text-align: justify;">An integrated **content management system** keeps track of the resources that are requested and assures nothing is loaded twice.</li>
	<li style="text-align: justify;">For any kind of data, there is **semi-<strong>a**utomatic **XML or** binary serialization</strong>. In most cases, you don't need to spend a single thought about how to load, save or clone even your own custom objects - but if you insist, you can still do it yourself.</li>
	<li style="text-align: justify;">**Lots of helper classes** for logging, profiling, debugging, randomization, math, user data, transformed 2d rendering, text formatting, file paths, ...</li>
</ul>

#Key Features (Editor)<a href="http://www.fetzenet.de/blog/wp-content/uploads/physics6.png"><img class="alignright size-medium wp-image-689" title="RigidBody Physics" alt="" src="http://www.fetzenet.de/blog/wp-content/uploads/physics6-300x230.png" width="300" height="230" /></a>
<ul>
	<li style="text-align: justify;">The Duality editor (or 'Dualitor') is based on [Winforms](http://en.wikipedia.org/wiki/Windows_Forms) and WeifenLuo's [DockPanel Suite](http://sourceforge.net/projects/dockpanelsuite/).</li>
	<li style="text-align: justify;">It is designed to realize the **WYSIWYG** concept: Edit anything you see and see everything you edit. You can even do your playtests inside the editor while still having full access to all its editing capabilities.</li>
	<li style="text-align: justify;">Using its **plugin architecture**, it is possible to extend the editor in every way - from simple user actions to whole new sub-editors.</li>
	<li style="text-align: justify;">Don't like how the interface is structured? Good thing it's a **fully customizable interface**. Just re-arrange, add and remove editing elements until you're comfortable.</li>
	<li style="text-align: justify;">A lot of editing actions can be done in an intuitive way using **intelligent dragdrop**. You pick _this thing_ and drop it _over there _- and the editor will try to figure out what you're doing.</li>
	<li style="text-align: justify;">The **integrated help system** knows where your mouse cursor points to and provides useful information whenever possible.</li>
	<li style="text-align: justify;">To integrate itself into your development environment, Dualitor **monitors its content- and plugin directories**. Whenever files are modified externally, the editor automatically reloads the affected content.</li>
</ul>

#Can I use it?

Yes! Absolutely.
<a href="http://www.fetzenet.de/blog/wp-content/uploads/physics4.png"><img class="size-medium wp-image-687 alignright" title="Physics Landscape" alt="" src="http://www.fetzenet.de/blog/wp-content/uploads/physics4-300x232.png" width="300" height="232" /></a>A very good point to start is the [GitHub page](https://github.com/AdamsLair/duality) of Duality where you can find Wiki articles and Downloads like techdemos or the latest binary release. If you want to actually start developing your first Duality project, you're going to need a few simple things:

<ol style="text-align: justify;">
	<li>Check whether you've already installed .Net 4.0. This is usually the case, so you could just skip this and come back here if you're getting funny error messages. Otherwise, [install it](https://www.google.com/search?btnG=1&amp;pws=0&amp;q=dotnet+4.0).</li>
	<li>You're going to need some version of Visual Studio. If you have access to a professional version of Visual Studio, install it and assure the C#-Checkbox is checked when the respective dialog pops up. If you do not have access to a professional version, you can get an [express version for free](https://www.google.com/search?btnG=1&amp;pws=0&amp;q=visual+c%23+2010+express).</li>
	<li>That's it! Now grab the [latest Binary Package](http://dualitybin.fetzenet.de/) and start developing! In case you'd like to access the engines source code, you can check out the [latest source revision](https://github.com/AdamsLair/duality) and build the framework yourself - but that's purely optional. For a more detailed guide on how to get started with Duality as well as more documentation, you might want to visit the google code project page as mentioned above.</li>
</ol>
<a href="http://www.fetzenet.de/blog/wp-content/uploads/physics5.png"><img class=" wp-image-688 alignleft" title="Physics Joints" alt="" src="http://www.fetzenet.de/blog/wp-content/uploads/physics5-300x232.png" width="300" height="232" /></a>
Please keep in mind that Duality is still in development. Many things aren't perfect yet - and many things may still change. You are encouraged to actively participate in the process of making Duality a reliable, comfortable game development framework. There are a lot of ways you can contribute - even if only by exploring Duality and giving feedback. Probably the best place to do that are the [Community Forums](http://forum.fetzenet.de). See you there! And have fun :)

#How can I help?

First of all: Keep your eye open for bugs and [report them](https://github.com/AdamsLair/duality/issues). In a project of this size, it's simply unlikely that I will find all the bugs by myself - there'll always be some slipping through my test cases, but you can help me track them down. If you have any feature requests, the issue tracker will gladly accept them too! Even if you just want to note that something is counter-intuitive or is less-than-optimal regarding your workflow, just file an issue and I'll take a look at that.
<a href="http://www.fetzenet.de/blog/wp-content/uploads/nullpunkt_screenshot_1.jpg"><img class="alignright size-medium wp-image-39" title="Nullpunkt Screenshot 1" alt="" src="http://www.fetzenet.de/blog/wp-content/uploads/nullpunkt_screenshot_1-300x225.jpg" width="300" height="225" /></a>If you decide to build and release a game, I'm always glad to be credited for contributing Duality to your development progress. In case you want to do it the fancy way, here are [some](http://www.fetzenet.de/blog/wp-content/uploads/DualityLogo3_large.png) [logo](http://www.fetzenet.de/blog/wp-content/uploads/DualityLogo3_medium.png) [images](http://www.fetzenet.de/blog/wp-content/uploads/DualityLogo3_small.png) [you](http://www.fetzenet.de/blog/wp-content/uploads/DualityLogo3_tiny.png) [can](http://www.fetzenet.de/blog/wp-content/uploads/DualityLogo3_ultratiny.png) [use](http://www.fetzenet.de/blog/wp-content/uploads/DualityIcon256.png).