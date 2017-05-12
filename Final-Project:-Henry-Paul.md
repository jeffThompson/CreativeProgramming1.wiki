## BEACHSAVER  
For my final, I made a screensaver application, which consists of a beachy, vaporwave-esque scene, with different colors depending on the time of day, and a washing wave animation to keep the screen going, along with a randomly occurring animation of a seagull flying across the screen.

## DETAILED DESCRIPTION  
Imagine it's 1989. Pink is everywhere, people are obsessed with the beach subcultures of cities like Miami, and, most notably, personal computers have arrived on the scene--completely changing not only the whole computing industry, but American culture as a whole. The software industry is becoming an enormous asset to the American economy, tools like Lotus 1-2-3 are becoming essentials to the business world, while companies like Nintendo represent anew generation of kids comfortable in his new digital era.

What image lies at the confluence of this fun and interesting moment in pop culture? A scene at the beach, dreamy and colorful, rendered in a sort of 8-bit graphical style. There's palm trees, bright colors, the sea rolling, and seagulls flying. That's the screensaver.

## TECHNICAL NEEDS  
Everything was done in Processing. Most of the work involved around drawing the images, which was all done in GIMP, an open source image editor akin to Photoshop. I had to do a lot of frame by frame animation which was a new thing for me. Drawing each animation, the beach scenes and the seagull, and then applying 3 different color palettes to each, ended up taking some time. Getting the colors right also took some time. In Processing, I made a class that handled animation, code that handled when to display which animation depending on the computer's clock, routines to load all the images, code to randomly trigger some animations, and code to scale the images to the resolution of the screen and center it properly. The animations are designed for a screen resolution of 1920x1080, but it should work pretty well on any screen with a 16:9 ratio or close, and will work on all display sizes and ratios. But most of the work was in making the images.

## WHY?  
I love paying tribute to the earlier history of computing and understanding the historical context for how we got to where we are today. Screensavers are a really interesting reflection of a specific era of computing. It arose because of a technical concern--the need to prevent CRT burn-in--but went into all sorts of crazy, fun directions. Many of them are ingrained in our memory, gracing the screens of inactive computer displays everywhere and for a time becoming one of the most common visual elements of a computer. I think paying tribute to the mighty screensaver is a great way to express creativity through a medium that is truly of the personal computer age.

## INSPIRATION IMAGES  

![](https://upload.wikimedia.org/wikipedia/en/d/d8/After_Dark_Flying_Toasters.png)

The flying toasters from _After Dark_, one of the most popular screensavers ever made.

![](https://lh3.ggpht.com/GNNkXHbXgPg4HxhHRNXUTZlR1l51rK-5cw25gWB3xWcogwOyNzigbkTRMVOVpM7kQ3hn8HyBvVFkhzwpm6CgY2xXWQ2DjtwdrsQO1g)

_Starfield_, my dad's old screensaver and probably my favorite.

![](https://s-media-cache-ak0.pinimg.com/originals/3b/17/b0/3b17b0006f7e22786418c011697750b2.gif)

The sort of beachy, dreamy look I want to achieve.

## PROJECT SCREENSHOTS

![](http://i.imgur.com/9qxPBpy.png)

A bright daytime beach.

![](http://i.imgur.com/xgApEoh.png)

The beach at sunset; very vaporwave, man.

![](http://i.imgur.com/ClwL6S6.png)

The dark night; notice the shadow of the tree has disappeared. A seagull has made an appearance too.

## PROJECT FEATURES
Scales to any display size.

The cursor is hidden.

Seamlessly transitions between 4 different phases of the day with their own color schemes; sunrise, daytime, sunset, and nighttime, based on the computer's clock.

Seagulls fly across the top of the screen at random intervals. 

Can hit 'Esc' to quit.

## FEATURES I WOULD HAVE LIKED TO IMPLEMENT
Unfortunately, the standard Windows file format for screensaver, .scr, is heavily deprecated. Although little more than an .exe wrapper (creating major security problems), to use it, you need to write a program in C that can accept certain specific command line arguments. Processing cannot export an application this way, and so it would have needed some kind of wrapper, a feature beyond the scope of this project. 

I would have liked to add additional animations, but the way I designed the Animation class made it very difficult to use transparency in animations, making new additions very tedious and difficult. I think I should have either written the class differently, or used a language other than Processing; I am not sure whether it was really Processing that limited me or not. Namely, the fact that when you use image(), you can't 'delete' the image from the screen without drawing on top made things difficult. 

I could have added some kind of menu to adjust variables with the display; how often the seagull flies, the speed of the animation, what times the colors change, a way to test the different times without changing the computer's clock over and over, etc. I wasn't sure how one would access this menu though; and I don't think it would have really changed much for the end user.

## COOL CODE

    void display(float xpos, float ypos) {
      if (count == framerate) {
        if (isOneTime) {
          if (frame < imageCount - 1) {
            frame+=1;
          }
        } else {
          frame = (frame+1) % imageCount;
        }
        image(images[frame], xpos, ypos);
        count = 0;
      } else {
        count +=1;
      }
    }

The code that drives the animations. Called inside the draw() loop. Takes frame rate and whether an animation is to be looped or not into account.
