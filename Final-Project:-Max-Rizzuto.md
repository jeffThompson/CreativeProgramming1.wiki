# RETRO TELEVISION GRAPHICS PROJECT
Not too long ago I sourced a 36 year old Zenith travel television from a Goodwill in Journal Square. I plugged it in at the store and bought it after the screen sprung to life with static. The idea: return the analog television to its former glory and have it play interesting video and animations. I didn’t want the TV to be a focal point in whatever space I put it in, rather I liked the idea of it being a peripheral, like a painting – a novelty item that speaks for itself and doesn’t interfere with conversation like a television does normally. It would be mute and autonomous, doing its own thing. 
The original idea was to attach a Raspberry Pi to the screen and create a “television” of sorts that would play videos mimicking channels. I would assemble a library of video that would be played but ran into a number of road blocks, chief of which being the memory capacity of the Raspberry Pi. As I was assembling a library of videos I quickly grew tired of the idea of a finite number of videos the television could play; I began to think about the possibility of playing looping gifs or animated executables that could take up considerably less space and could stay simple and last longer before getting old. And this is where I am now…
![](http://i.imgur.com/lKNsnA8.jpg) ![](http://i.imgur.com/aP6tBEo.jpg)

# DESCRIPTION 
SO! The revised plan is to use processing to make executables – or rather, bash files – of processing animations to be executed by the television on start up. I aim to emphasize the role of the television in a space as a periphery, rather than a central point of focus. To work towards this point I would like for the television to not make any noise. Furthermore, I would like for the animations to be simple, white on black, which is great considering the television is black and white. My vision for the finished product would entail transition between animations separated by a split second of static. I would like for observers to have little to no interaction with the piece, and for the entire project to be low profile either within the television or in an enclosure. Furthermore I would like for the entire unit to run off a single power source as to minimize the footprint.
 
# TECHNICAL NEEDS
At the back of the Television there are posts for an “ANT INPUT” I believe this is for an alternate antenna to be connected to provide a better signal than the built in telescoping antenna. I believe that the “ANT INPUT” is my way in, but this raises a number of questions. Assuming I will be using the Composite Video Out of the Raspberry Pi, the image to the right is a piece of equipment that I think might bridge the gap. 


![](http://i.imgur.com/i0ECIHK.png)
	
If I am correct, this will allow me to send composite and two channels of audio to the coaxial cable. I do not know for sure if the signal from the coaxial out - “TO TV” connection - is the correct signal but I believe it may be, albeit on a hunch. Now to attach a female coaxial to the two screw posts on the back of the television.
I found these two components on amazon. The First, a male to male coax connection to bridge the RF Modulator to the second, a female coax to - what I interpret as - “ANT INPUT,” the connection seen on the back of the television. 

![](http://i.imgur.com/EO5aWxP.png)

Additionally, I am trying to contain all the components in a project box affixed to the back of the television. I understand that, with all the components being quite large this will be difficult but I believe it will pay off. It looks like the RF modulator needs its own power supply; It would be great if the television, RF Modulator, and Raspberry Pi were all powered by the same plug, however the television cautions users to use only Zenith AC adapter to power the box. So, in the name of not starting an electrical fire, I am leaning towards the television will get its own wall wart and I will look into powering both the Raspberry Pi and RF Modulator from the same plug. 

I’ve already got a Pi Zero which, with its small form factor, would be great. However, it has come to my attention that running processing sketches on the Pi might be a bit ambitious for the poor little processor. I’ve opted to play it by ear and see how it works out, if the Pi can’t in fact run the sketches, perhaps I will save them as looping gifs and have a python script play the gifs in succession. 

Here is a mockup of what the wiring will end up looking like:

![](http://i.imgur.com/EsT9YwK.png)

Notice the 3.5 to RCA connection from the Pi, I’m entertaining the possibility of integrating audio but have some reservations, perhaps I will make an audio out jack to attach an external speaker as to avoid the tinny 36 year old built in driver. 


As for software needs, I plan on using python as I already know a thing or two about it, and it would be a hell of a lot easier coding it on my laptop rather than on the Pi’s Linux terminal. Furthermore, I plan on using processing to generate retro graphics to be played on the television. I don’t exactly know how I will execute this but, like the Pi, I will play it by ear. 

# WHY?
Much of my interest in this project started with my interest in vintage technology at large, however it became a real possibility the moment I saw the CRT television in Goodwill. I really like the idea of giving the vintage tech new life. With no means of playing video as ‘they’ stopped broadcasting over the air years ago, I find myself with a fully functional piece of kit that has out lived the infrastructure that supported it. This of course saddened me, so I thought up a way to revive the old television. I like idea of the static and the glitches and the cheap vintage plastics, I like the idea of it being appreciated for what it was and what it continues to be. I like the form factor and space it takes up, and I really like the idea of it taking on a new role in a space, no longer as a means of viewing content, but as a holistic ‘piece’ unto its self – a medium that is just as much the subject as the media it plays. I like the idea of the television taking the place of a painting, or a statue - silently contributing to the space, a topic of conversation.

# INSPIRING IMAGES
Here is a Viceland promo featuring a CRT. I’ve seen a couple of these and I always thought it was really cool. 
 
![](http://i.imgur.com/kpNaKdD.jpg)

An image of an oscilloscope playing ‘oscilloscope music’ – tones that when run through an oscilloscope are visualized into recognizable… things, in this case, the earth. 

![](http://i.imgur.com/NZscuQ6.jpg)

Here is a video of the oscilloscope music being played, I personally find it exceedingly irritating but it’s cool nevertheless: https://youtu.be/ZaTuFB5QXHo?t=364

Here are some screen shots from a vintage computer graphics video. Its pretty cool, pretty simple, along the lines of what I am aiming for…

![](http://i.imgur.com/ooQeWu8.png)   
  
Video Link: https://www.youtube.com/watch?v=LaarVR1AOvs

# ANYTHING ELSE
Okay, so bear with me. You have made it this far so here is some other content that inspired the project, albeit indirectly…

I think it’s only fair if I flag the following links as absolute B A N G E R S... 
Start with a classic:  リサフランク420 / 現代のコンピュー
https://www.youtube.com/watch?v=cU8HrO7XuiE

Followed by the obligatory S I M P S O N S  W A V E ... https://www.youtube.com/watch?v=rTfa-9aCTYg

And finally a NSFW inspo tribute: it’s just Yung Lean, but he’s pretty wild so I’m still going to flag it N S F W WORK...
 
![](http://i.imgur.com/IDTi9E1.png)

Video Link: https://www.youtube.com/watch?v=stgrSjynPKs


 S o R e m e b e r T o S t a y C h i l l M y D u d e s ,,, 
 T h e A E S T H E T I C !!!!!111 
コンピュ! リサフランク420!!  ~ ~ ~ ~ … … … … 




I would like to apologize in advance for the above. I couldn’t resist. 
