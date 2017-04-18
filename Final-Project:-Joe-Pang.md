The goal of this project is to create a game that intensifies the music listening experience by providing interactivity and unique visualizations that are generated based on the song of choice.

## DETAILED DESCRIPTION  
Listening to music engages just one of the five senses. This project attempts to capture more than what traditional music listening can offer. Visualization and interactivity (via mouse & keyboard) add elements that can be enjoyed through sight and touch. My idea is to create a music visualization game that generates elements of the game based on characteristics of a chosen song.  This will likely be done with Processing, though it is possible in python if roadblocks come up.  The game will draw from elements such as tempo, pitch, mood, etc. in a way such that the user has a unique gaming experience for each song.  The details of the game are in flux at this point, however initial ideas include a tetris-like puzzle games that get more difficult as songs increase in intensity, or an obstacle-avoidance game that generates obstacles dynamically. 

## TECHNICAL NEEDS  
This project will certainly require time and frequency domain analysis of each input song. Frequency domain analysis is achieved through fourier transforms and can be used to analyze pitches (identified by discrete frequencies) and their intensities at a given time in the song. Frequency analysis can also be used to identify beats to synchronize various game elements to.  One difficulty may be performing FFTs of an input song in real time vs. pre-generating FFT data and elements of the game before run-time.  

## WHY?  
This project is interesting to me because I am an avid music listener and have some experience with signal processing from an EE perspective. I feel that applying signal processing algorithms that I have learned in my EE coursework to the frequency domain analysis of various song can achieve a unique and fun game.  One of my favorite things about our previous Processing work was when I ended up with a result far beyond what I had initially imagined; I hope that this will be no different! 


## INSPIRATION IMAGES  

![](http://cdn.akamai.steamstatic.com/steam/apps/12900/0000007989.600x338.jpg?t=1478101211)

Audiosurf (Available on Steam)

![](http://i.imgur.com/YCzx99J.jpg)

Another project done in Processing (not a game, just a visualizer)

![](http://a1.mzstatic.com/us/r30/Purple/v4/63/0a/bc/630abcc8-7d2c-c67d-74cc-8a7d6d15b484/screen568x568.jpeg)

Music Visualizer

## ANYTHING ELSE  

![](http://img.huffingtonpost.com/asset/,scalefit_970_noupscale/580e671d1b0000582cef9053.jpeg)
