# BRIEF DESCRIPTION
I incorporated MIDI data into Processing to create MIDI data visualization, adding another dimension and emotion to listening to music. Each piece of music is unique, and no one experiences them the same way, therefore each midi file will produce a unique visual for the listener and view. Individualism in music is very inspiring, and has the ability to spark creativity in many mediums.  

# VISUALIZING MUSICAL EMOTION
I used Max MSP and Processing to take the note data from MIDI files to create a visualization in the form of a video. Introducing color, shapes, and lines into my art is the goal, since most people cannot describe what they see when listening to music. Moreover, I wanted to add another element to these pieces of music. For me, listening to music is an emotional experience. Each song has a specific memory in my brain. Therefore, when making these videos of these different songs I used colors that resonated with me for the piece. 

I used Max MSP to take in MIDI files and parse the data, giving me all of the note values in the pieces. Below is my patch. 

![](https://i.imgur.com/Db7P03i.png)

From here I took the data and exported it into a text file, and used Processing to input the file info into an array. Below are the two text files; you can see how different they are, so the way processing uses them is different. 

_Zelda_

![](https://i.imgur.com/uJVwTwt.png)

_Debussy_

![](https://i.imgur.com/vS4paKo.png)

I then used the array data to control the lines and circles in the drawing. I incorporated a few random variables for some different effects while watching & listening. The colors are in a specific range for each song. Ideally, if a user would to use this they could upload their MIDI file through Max, then upload that txt file into Processing and press play to see their data visualized. The different files can drastically change the output. The two pieces I chose were Zelda's Lullaby and Clair de Lune. Both pieces are at a different tempo, and have different amounts of data, and exude a different emotion. 

Zelda's Lullaby is a much smaller file, which makes the visualization much faster. I used the green colors because Link always wears green in the Zelda video games, so that nostalgia is something I wanted to emulate. At a certain point the colors shift to the original, which add a unique watching and listening experience because it is not expected. 

**ZELDA'S LULLABY MIDI DATA VISUALIZATION VIDEO:**
[Zelda's Lullaby MIDI Data Visualization](https://vimeo.com/248167549?activityReferer=1)

**_Here are some screenshots of the progression of visual effects:_**

![](https://i.imgur.com/sjKVdHU.jpg)
![](https://i.imgur.com/6RRN5mT.jpg)

Clair de Lune is a very popular piece and while researching I saw that it was a popular visualization too, so I wanted to create my own. The difference in mine is the use of only the note value. I did not want to sync up the rhythm, because I think to the common music listener rhythm is not visualized, it is felt. Therefore, in my visualization I wanted the viewer to experience the change in color as the song became more dissonant and dark, and then have a sense of relief at the end when the colors change and the screen becomes less busy. This is a much larger file, being a 5 minute piece, so this visualization is very slow in comparison. 

**CLAIR DE LUNE MIDI DATA VISUALIZATION VIDEO:**
[https://vimeo.com/248174247](Clair de Lune MIDI Data Visualization)

**_Here are some screenshots of the progression of visual effects:_**

![](https://i.imgur.com/oxkKQLI.jpg)
![](https://i.imgur.com/59eVVdb.jpg)

I love how these turned out because they are so different. Watch with headphones for the full experience.

# RESOURCES
1. Processing
2. Max MSP 
3. iMovie (for exporting the video)
4. Quicktime (for recording the screen)
5. Vimeo (for uploading the videos)

# ADDING ANOTHER DIMENSION TO MUSIC

As a musician I am always looking for ways to be inspired, and I find that art truly inspires the music that I write, which is why I want to take a song and see how it would paint a picture, or in my case code a piece of art. I also am very interested in data visualization, because data comes in many forms and can be described and experienced in so many ways. It is very intriguing, and I want to learn how to utilize it more in my projects. 

# INSPIRATION IMAGES
![](https://i.imgur.com/EJ8Ncfd.png)
Processing Audio Visualizer ([VIDEO](https://www.youtube.com/watch?v=b6wvse7SURw))

![](https://i.imgur.com/bgaPYuy.png)
![](https://i.imgur.com/MSaQ0dw.png)
Spectrum Visualizer ([VIDEO](https://www.youtube.com/watch?v=VDDnnVfy8nw))

![](https://i.imgur.com/OrB5K19.png)
![](https://i.imgur.com/TauWZui.png)

Clair de Lune Midi Visualization ([VIDEO](https://www.youtube.com/watch?v=pe8oU4JPNeU))

I really enjoyed how these turned out, and it achieved the goal of adding another emotional level to music for me and multiple viewers. 

MOENIKA CHOWDHURY // CREATIVE PROGRAMING FALL 2017 // 12/20/2017