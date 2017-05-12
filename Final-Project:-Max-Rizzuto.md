# RETRO TELEVISION GRAPHICS PROJECT
Not too long ago I sourced a 36 year old Zenith travel television from a Goodwill in Journal Square. I plugged it in at the store and bought it after the screen sprung to life with static. The idea: return the analog television to its former glory. I didn’t want the TV to be a focal point in whatever space I put it in, rather I liked the idea of it being a peripheral, like a painting – a novelty item that speaks for itself and doesn’t interfere with conversation, contrary to a television's traditional effect on a space. It would be mute and autonomous, doing its own thing.
 
In the name of keeping it retro and relatively smooth running, lightweight processing sketches would be projected on the screen. With simplicity, the final product could remain casual and the visuals could stay engaging longer before getting old - not to mention operate within the humble Pi's (...) hardware limitations. So that's what I did.
  
IMAGES HERE!!!

# DESCRIPTION
At this time, the television operates as intended. A singular power supply provides power for the entire unit and all of its components, the case remains unmodified at this time with the exception of a small piece of plastic cut away to accommodate the auxiliary antenna input. Upon being plugged in, the Raspberry Pi boots and the tube spring to life. After the Pi completes all of its necessary start-up procedures it auto-starts a bash script that selects one of the 10 sketches and executes it. The sketches are all very simple, white on black, and optimized for the Pi and the television screen. Between sketches, the Pi shows an undecorated terminal window that prints information on the current sketch. Without some serious hacking, the Raspberry Pi Zero lacks any audio output, this is fine because the television was never intended to be a focal point. So at this time, the television is mute... sort of, some of the sketches create (what I surmise to be) ambient interference with the RF modulator and generate some eerie sounds. Not explicitly my intention but an interesting outcome nevertheless. At this time, the television operates without almost any user input, which I consider a relative success. Below are some pictures of the television running. 

 
# TECHNICAL NEEDS
At the back of the television there are posts for an “ANT INPUT” which was my way in, I used a "Compact RF Modulator" ($6.00 off amazon) to convert the Pi's composite video output to a radio frequency and then, connected the antenna cable to the television's auxiliary antenna nodes. The RF Modulator said to have needed 9 volts to operate, while the Pi Zero needed 5 volts, and the television demanded 12 volts. I figured I could get away with running the RF Modulator on 5 volts so I got a 3 amp power converter (I know, 3 amp) and soldered it straight to the television's board. I knew that I would need a new power supply so I bought one off amazon and planned to solder the television's existing power cable plug to the new power cord... but the one I bought fit just perfectly out of the box so that's cool. The RF Modulator worked just fine running on a lower voltage and although the circuitry wasn't ideal, it worked as planned. I had a good time worrying about the unit shorting and catching fire so I taped up all the possible culprits and fashioned some dividers for the RF Modulator and the Pi for the back of the box.

Hardware aside 

![](http://i.imgur.com/i0ECIHK.png)
	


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