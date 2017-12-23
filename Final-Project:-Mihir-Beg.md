# Brief 

I want to use Pure Data and Processing to visualize any kind of sounds and music heard by the computer. I want the moving images to reflect characteristics of the music, but I also want there to be complex artistry so it seems more complex than just a colorful frequency spectrum analyzer. There is a lot of interaction between the programs and the audio input, as well as interaction with the user.


# Detail
The Processing code uses Minim's FFT analysis, data from PD, and user input to graphically display any sound heard on your full screen. The FFT data that is parsed was challenging to use, but I got it to present input data as accurately as possible by splitting them into bands, scaling logarithmically, and weighing line stroke so that it is a dynamic representation of frequency and amplitude. This data can be seen in the the 4 diagonal lines, of which the fft grows and fades down the z axis. The more accurate EQ graph can be seen horizontally in the middle mirrored on both sides. Both opacity and color are controlled by dynamics and where the Fundamental frequency is. On top of this, the fundamental frequency is more obviously represented through the white circles that appear on the horizontal axis by the users mouse input, and vertically corresponding to how high the note heard is.  Many delayed black shapes reset the screen by fading away what was drawn if no data is picked up. The User can Mouse click the screen to reset immediately. 

 
# PD Patch
<img width="521" alt="screen shot 2017-12-22 at 6 30 46 pm" src="https://user-images.githubusercontent.com/25471915/34315296-b52f9258-e74b-11e7-8273-eb5e246b9e14.png">


# TECHNICAL NEEDS
   Processing - Full screen display 
   Pure Data - with an Audio Input device & DSP enabled
   Open Sound Control - Send PD music data to Processing
   External Music



# Why?
This was not only my first coding class, but my first art class. I learned how Processing can easily and beautifully create moving images, and got I my first creative visual practice. I want to leave this class with something personal and useful to me, which would be a beautiful Processing display for my music. I am constantly in a work mindset because I am trying to learn about many aspects of a song, but the process of listening itself should be enjoyed; not feel like work. I hate losing the creative aspect behind music, and wanted to make a visualizer that would feel the song in it’s own way and express another way to experience the art. Processing can generate images that dance and I wanted to utilize it's randomness to make something beautiful. After hearing a song a certain way for a long time, aspects hide themselves. I'd like to use this program to re-inspire my love for songs by showing me the energy in it's frequency spectrum. 


# Results

<img width="1440" alt="screen shot 2017-12-22 at 4 11 49 pm" src="https://user-images.githubusercontent.com/25471915/34315569-839867e8-e74f-11e7-8be2-ba60cea62726.png">
<img width="1440" alt="screen shot 2017-12-22 at 4 17 14 pm" src="https://user-images.githubusercontent.com/25471915/34315579-b201f824-e74f-11e7-9baf-062e3905947a.png">
<img width="1440" alt="screen shot 2017-12-22 at 4 17 21 pm" src="https://user-images.githubusercontent.com/25471915/34315581-b6943b4a-e74f-11e7-9429-d5fbbd727f27.png">

https://www.dropbox.com/s/hh24zvxb2c4pw8o/SteelDrumProcessing.mp4?dl=0

https://www.dropbox.com/s/mof4eb2laxeicxe/RapVideoProcessing.mp4?dl=0

# Inspiration 
https://www.ee.columbia.edu/~dpwe/resources/Processing/LiveSpectrum.png
![](https://www.youtube.com/watch?v=gHpxRv4MBBA&t=159s)
https://i.ytimg.com/vi/LaarVR1AOvs/maxresdefault.jpg
cdn-ak.f.st-hatena.com/images/fotolife/P/P5Aholic/20150711/20150711204416.jpg

