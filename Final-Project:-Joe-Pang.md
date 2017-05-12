## BEAT BOUNCE

The goal of this project was to create a game that intensifies the music listening experience by providing interactivity and unique visualizations that are generated based on the song of choice.

## DETAILED DESCRIPTION  
Listening to music engages just one of the five senses. This project attempts to capture more than what traditional music listening can offer. Visualization and interactivity (via mouse & keyboard) add elements that can be enjoyed through sight and touch. My idea was to create a music visualization game that generates elements of the game based on characteristics of a chosen song.  The project has been a success. 

Instructions:

The game is similar to a brick-breaker style game in operation.  The user operates a bar at the bottom of the screen.  

Balls are dropped from the top of the screen and the player is responsible for ensuring that the balls do not cross past the bottom of the screen. If a ball cross the bottom of the screen a health point is deducted from the user.  

As the music intensifies, ball generation becomes more rapid and the player bar shrinks in size.  

Orange balls represent the standard obstacles that must be blocked by the player.  
Red balls give the player +2 health points (each player starts with 3 health).  
Yellow balls cause the player bar to shrink to its smallest size at just 50px wide for ~5 seconds.  
Green balls cause the player bar to slow down to 25% speed for ~5 seconds.
 
Orange balls are the only ones that deduct from player health.  

The player wins when the song ends and they have health remaining. The player loses when they run out of health. 

## TECHNICAL NEEDS  
This project required frequency domain analysis of each input song. Frequency domain analysis is achieved through fourier transforms and can be used to analyze pitches (identified by discrete frequencies) and their intensities at a given time in the song. Frequency analysis can also be used to identify beats to synchronize various game elements to.  One difficulty may be performing FFTs of an input song in real time vs. pre-generating FFT data and elements of the game before run-time.  

Using Minim and a pre-existing framework from a music visualizer that I found online, I was able to break up the music into 4 elements that are used elsewhere in the song. Music is analyzed upon each display() iteration and broken up into scores based on low, mid and high frequencies.  For example, a bass-heavy song would yield a very high low-frequency score.  The low, mid, and high frequency scores are then combined to create a global score.  These parameters alone are used in color generation, ball generation, player bar elements, and more.

One interesting element that I included in the creation of this project is to make my own moving average filter array class.  The array's constructor takes in a size (represents a lag value for the average) and initial value for all elements in the array.  The classes' public method is push(), which takes in an input value to add to the moving average. Upon each push the last element in the array is shifted out of the array and the value being pushed enters at the front.  The average is then re-calculated and stored in the classes' avg attribute. 

## WHY?  
This project is interesting to me because I am an avid music listener and have some experience with signal processing from an EE perspective. I feel that applying signal processing algorithms that I have learned in my EE coursework to the frequency domain analysis of various song has yielded a unique and fun game.  One of my favorite things about our previous Processing work was when I ended up with a result far beyond what I had initially imagined; during this project I kept coming up with new ideas and features during the build process and it was exciting to see the game take shape.   


## INSPIRATION IMAGES  

![](http://cdn.akamai.steamstatic.com/steam/apps/12900/0000007989.600x338.jpg?t=1478101211)

Audiosurf (Available on Steam)

![](http://i.imgur.com/YCzx99J.jpg)

Another project done in Processing (not a game, just a visualizer)

![](http://a1.mzstatic.com/us/r30/Purple/v4/63/0a/bc/630abcc8-7d2c-c67d-74cc-8a7d6d15b484/screen568x568.jpeg)

Music Visualizer

## ANYTHING ELSE  

![](http://img.huffingtonpost.com/asset/,scalefit_970_noupscale/580e671d1b0000582cef9053.jpeg)

## BEAT BOUNCE: OPERATION SCREEN SHOTS

![](http://i.imgur.com/rC4p5EH.png)

![](http://i.imgur.com/mFgWeQQ.png)

![](http://i.imgur.com/QerZcGR.png)
