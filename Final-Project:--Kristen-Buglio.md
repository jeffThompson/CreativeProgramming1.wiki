# ENVIROGINE
[This program simulates the interactions of the pieces within a simple environment using object oriented programming.  The purpose of this engine is to create a foundation which can be built off of to create programs with a wide range of possible user experiences, be it education, games, novel writing software, graphical art, etc.  As such, the project goal is to include at least one such sample frame to show some of it's capabilities.]

## DETAILED DESCRIPTION  
 This program writes to the console with each interaction made followed by the updated state of the environment at the end of each turn, which signifies an instance of time past in the current environment, and updates the idle state of the environment and implements any outside changes enacted to it(IE by the user)
The purpose of this engine is to create a foundation which can be built off of to create programs with a wide range of possible user experiences, be it education, games, novel writing software, graphical art, etc.
The sample implementation planned is a twitter-bot based experience called "twitter Plays God" in which any user who tweets at the bot using a given language of commands will effect the state of an instance of this environment.

Behind the scenes, the "map" is separated into a grid of "space" objects which include the contents of that space, and the states of that space(This includes things like the biome type, weather, and the current creature(s)/resource(s) that occupy the space).  These spaces are generated with strategic RNG, using their neighboring spaces to influence and ensure a more natural transition(Weather clusters are generated similarly).
Occupying each space are flora and fauna, each with their own unique set of stats based on their species with an RNG aspect.
Each turn fauna will take one action based on their current state and what they need to survive based on priorities, and plants will either spread or stay idle depending on the conditions of their environment.

**Process**
* Research
* Structural Design
* Programming Skeleton
* Detail and Polish


[Sample Frame: "Twitter Plays God"
people tweet commands which alter an instance of this universe/ecosystem, the current state of the universe is tweeted in response [--> increase land temp x1] or [--> add Gray Wolf x7 in Dark Swamp] command variants change effect, ie [--> add Gray Wolf x7] would choose a random place to put the wolves, [--> add Gray Wolves in Dark Swamp] would add small random number of wolves.  Capitol letters imply specifics, while anything in lower case is general.  ie[--> add Gray Wolf x7 in swamp] 

## TECHNICAL NEEDS  
1. Java programming language
2. Java twitter library
3. Twitter

## WHY?  
I've always had an unruly inspiration towards "investment" type creations.  In other words, those which upon putting forth that initial work towards creating, would not only allow for but encourage by design a whole new world of opportunities.  A base, or foundation which could be taken into any direction.  A rarity, as I see it.  Sure, there exist things like game engines that provide a foundation for a wide range of creations, but they are done specifically for that purpose.  They are a creation of their function alone.  My true inspiration comes from those things which have a context of their own.  Those which are a completed piece but are structured so meticulously vague that they can encompass ideas outside their own parameters seamlessly.
  I find that in the few cases I see fragments of this kind of malleability, it seems to be done merely by accident.  And within the assignments of less open-ended coding classes I've found that there is little space for this way of thinking.  When questioning peers about a hypothetical concept I often get the response "well what are you using it for?", and am chastised for only giving hypotheticals.  Perhaps it is due to the sometimes inefficient nature of expanding on something past necessity, to create options which don't necessarily seem useful to the context at that point, but being aware of your opportunities and able to maximize the potential of a creation or concept always felt to me like something to strive for.
Thus I create Envirogine.  A project exploring a way of going about encapsulating both the innate investment-style functionality of a game engine and the vagueness of function that allow it to be easily repurposed while still holding its own as an interesting creation.

## INSPIRATION IMAGES  
Find three or more images that inspire your project, and include them here. These can be artworks we looked at in class, other things you've found, historical images, even non-art things that you just think are visually or conceptually relevant to your project. Be sure to include a short description of each, and if possible, how it relates to your project.

You can also link to videos and interactive projects, and optionally include a screenshot here so we can quickly see it.


***

![](http://everyware.kr/portfolio/contents/09_oasis/imgs/2_3.jpg)
http://everyware.kr/portfolio/contents/09_oasis/#3

OASIS: creature objects with intriguing simulated behaviors which interact with objects in the physical world

![](http://i.dawn.com/primary/2017/03/58bfe9ea66adc.jpg)

Organic interactions

https://www.openprocessing.org/sketch/3101#

