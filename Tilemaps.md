This short article will give you a quick intro to using Tilemaps in Duality. It is assumed that you already know the basics. If not, head over to the [[Getting Started]] tutorial first!

# Installation

Tilemaps are great for a lot of reasons, but as neat as they are, not every game needs them and we don't want to clutter everyone's workspace with a feature that only some select people will use. That's why tilemaps are not part of the Duality core, but implemented in a plugin that you can install. As with most plugins, there are two ways to get them.

## Via Package Manager

_**Note:** This option will only be available after the official release of the Tilemaps plugin. Until this has happened, you will need to take the "Via source code" route._

This is certainly the easiest way and recommended for basically everyone. Open up the Package Manager by clicking the `File / Manage Packages...` menu item, switch the View to `Online Repository` and select the `Tilemaps (Editor)` package, which will install `Tilemaps (Core)` as a dependency as well. Click the `Install` button in the lower right of the dialog, wait for the progress bar to finish and hit `Apply` afterwards. The editor will restart and you will now have tilemaps at your disposal.

[[/img/Tilemaps/ManagePackages.png]]

You might have noticed that there is also a `Tilemaps Sample` package. Feel free to install it and take a look to get a preview on one of the potential tilemap setups! If you are a new user, please make sure to uninstall the sample again before proceeding with this tutorial so we have a clean slate to start with.

## Via source code

Of course, you can also clone the Duality repository and build everything yourself. This tutorial does not cover how to do a full Duality build, but it's really just opening up `Duality.sln` and hitting `Rebuild Solution` in Visual Studio. Afterwards, just copy the resulting `.dll` and `.xml` files into your game projects `Plugins` folder before firing up the editor. You should find the files in question here:

```
DualityPlugins/Tilemaps/bin/TheBuildConfigYouSelected/
DualityEditorPlugins/Tilemaps/bin/TheBuildConfigYouSelected/
```

# Quickstart

For our tutorial, we first need a tileset to start with. Our goal will be to set up a layered tilemap with [Oblique Projection](https://en.wikipedia.org/wiki/Axonometric_projection), i.e. the one you know from retro RPGs and the typical "Rpg Maker" game. Here's a [CC0 tileset from OpenGameArt](http://opengameart.org/content/mage-city-arcanos) (© Hyptosis, 2012) that we will use as an example for this tutorial. Just download the PNG file and import it as a Pixmap:

[[/img/Tilemaps/magecity.png]]

Okay, so you're all set and ready to go. Let's do this!

## Creating a single Tilemap

## Creating a layered Tilemap setup

# Editing Tilemaps

# Intermission: A basic custom ActorRenderer

# Editing Tilesets

[[/img/Misc/Dummy256.png]]