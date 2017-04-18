---My project will be a Twitter bot that takes the famous boombox scene from Say Anything and will overwrite the video with new audio

## DETAILED DESCRIPTION  
The Twitter bot will be called @SayAnythingBot or something to that effect. It will take footage and audio from the famous boombox scene in Say Anything and will play a new song on top. An important part of the bot will be how it will keep the beginning audio from the scene and will add a new song to it. The music’s volume and frequency response will be attenuated to account for changes of perspective within the video.

Obviously the bot will be very dependent on the original source footage but will triumph when it is paired with a juxtaposing clip of audio. The original uses “In Your Eyes” by Peter Gabriel. It’s easy to imagine how changing the audio to something like Chief Keef or Death Grips will change the tone from romantic to comical. This will work especially well if the input audio is treated to mirror the source footage’s change in perspective (from inside the bedroom to outside).


## TECHNICAL NEEDS  
This bot will use a Python API to crawl the web and download popular songs. I will most likely put in some criteria depending on what type of song is best for the video. I also intend to an assortment of songs I think would be funny for the bot to use. In order for the bot to take up less disk space, I think it would be a good idea for the bot to delete songs after they are used. It could then write the song name to a database to ensure they’re not used again.

Once establishing a timeline and roadmap, I hope to restrict audio editing to Python. The two audio files (source and auxiliary input) would have effects applied (volume automation, filtering, clip trim) at a predetermined time. I will use Ableton to audition filtering techniques to be used within Python. If there is preexisting code I can use to simulate listening at a farther distance that would be even better. I want to use strictly Python as to streamline the process so that it runs efficiently and without multiple files having to run in succession. 

Last of all is the Python-Twitter API that will post a video tweet every so often. I have not checked if this API supports video or not. Tweepy is another Twitter API I have heard about which may be worth considering for this project. I plan to build this bot in 3 stages with this one being the last. I am least concerned about this process as I am the act of creating automated downloading and editing of audio.


## WHY?  
I looked at a couple different Twitter bots that use image/video successfully. I think that this source video will create for humor when audio is juxtaposed against the videos’ original context/meaning. I’ve never seen Say Anything but I know of the scene and the emotion behind it which speaks to its relevance. 

## INSPIRATION IMAGES  
![](https://uproxx.files.wordpress.com/2015/02/say-anything-main-review.jpg?quality=100&w=650)
![](http://sadmoment.com/wp-content/uploads/2013/12/John-Cusacks-Boombox-Scene-In-Say-Anything-With-The-Classy-Music-Of-Our-Generation_408x408.jpg)  

These two images are the source image and someone juxtaposing a modern song over the original footage. This show’s the same type of irony used within the same template although with a very different execution. I believe this template will produce similar results with many different song choices. I think a song where it doesn’t even have to play in order for the joke to be funny is extremely effective. Depending on what criteria I look for in my auxiliary audio could be very important in this regard. 


![](http://i.imgur.com/HcacCiL.png)  

This bot is good inspiration for my idea as it is a Twitter bot that involves automatically downloading source material on the Internet and then adding juxtaposing audio. While it is backwards in that the bot searches for video rather than audio, the two systems (@freezeframebot and my own) would have parallel structures. 


 ![](http://i.imgur.com/Mq1Y9ub.jpg) 

This is a post from @ShitpostBot5000. This bot uses user submitted images and meme templates to post ridiculous photos. This is a good example of how a strong community can all have input on a bot’s success. It is related in that it uses an image template to generate tweets. 
