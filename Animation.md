#Introduction

Very few games are made that don't need animations. Duality supports animations through a dedicated Component that quickly allows the creation of animations through spritesheets.

#Overview

So, what is needed for an animation?
A spritesheet. A spritesheet is nothing more than a sequence of images that when shown in sequence form an animation.
So, let's just use this one (Downloaded from OpenGameArt, character created by Bevouliin):
![](https://dl.dropboxusercontent.com/u/60029808/billy.png)

Save it somewhere on your computer...

And open Duality.

Drag and drop the spritesheet to the project view.

Looking to the right you see a few fields that relate to animation. In our example, you see Billy six times doing different things.
![](https://dl.dropboxusercontent.com/u/60029808/imagem1.PNG)
Insert 3 in the AnimCols and 2 in the AnimRows. AnimFrameBorder is only if you have borders between the frames.

Create a new GameObject by right-clicking in the scene view and give it a name: Billy (I call it that)
In Billy, add a new AnimSpriteRenderer Component.

![](https://dl.dropboxusercontent.com/u/60029808/imagem2.PNG)

You will Duality's logo appearing. That's ok. Drag Billy's Pixmap over AnimSpriteRenderer and you'll see Billy in your scene.

![](https://dl.dropboxusercontent.com/u/60029808/imagem3.PNG)

Pressing play, you will see the full animation running, slowly.

By tweaking the values in AnimSpriteRenderer, you can control the animation speed, when it starts, when it ends, if it starts automatically, etc.

#Controlling Animations
Next, this page will be updated with various ways to control an animation.