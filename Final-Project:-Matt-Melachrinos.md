Rap lyrics are incredible works of poetry. Rap often gets a bad, erm, rap because it is often very difficult to keep track of everything going on in a track while using only your ears. I want to make an application that visually shows the value in the words of a track.

Mock up of Final project
![Mock Up of Final Product](http://i.imgur.com/XxvLbnl.png)

Current Status of the project
![](http://i.imgur.com/EnsbjzX.png)
## DETAILED DESCRIPTION  
There are three main things that go into the words of a hip-hop song: timing, rhyming, and the lyrics themselves. My application at its current state shows 2.5 of these well. The annotations are still not working correctly.

*Timing*
Rap lyrics are normally broken down into 4 beat bars. Rappers have played with how the lyrics fall on these bars in a myriad of different ways. Everything from saying words between beats, to having the beat happen on the part of the word that is traditionally not emphasized, to spreading a word out over multiple beats. This is totally lost when looking at lyrics though as they just show the words themselves. I want to visually show where the beats are in the lyrics.

*Rhyming*
Everyone knows rhyming is a huge part of raps. Hip-hop artists do crazy things in their lyrics getting things with rhymes. Multiple syllable rhymes, rhymes that overlap each other, and making words that don't actually rhyme are all common. This is another piece of a track that is often lost when looking at lyrics. It is much easier to hear a rhyme than it is to see it in the text. Because of this, I would love to see lyrics with rhymes highlighted.

*Lyrics*
Hip-hop lyrics are often not literal. They make lots of references to other parts of the culture or other raps. They can also be cryptic or difficult to understand what is really being said. Sometimes rappers even do this intentionally like Kendrick Lamar did with "Swimming Pools (Drank)". On first listen it just sounds like another party anthem about getting drunk and having a good time. When you listen closer though or look at the lyrics, you begin to see that it's actually a heart-wrenching story of the artist's history with alcohol from when he was a boy and saw his grandfather abusing it, to become the abuser of the substance himself. With Genius's annotations, I want to help make the lyrics clear to the reader.


## TECHNICAL NEEDS  
TOOLS USED:

For this project, I used Sketch 3 to build my wireframes and to create my assets. I used Audacity to trim my audio files to only play the first verse. I used processing obviously to build my application. I used the Minim library to play the audio file.

FUTURE WORK:

The real goal of this project, which remains unrealized, was to create an application that could do the heavy lifting of dissecting hip-hop for you. Right now we have a proof of concept where I, the developer, have done those things for you. I think the value has been proven. It is much easier to appreciate Hip-hop and see it's beauty when using my application. 

So, to get it to the next level, the first thing we need to incorporate is some voice recognition so the application can match timestamps of the audio file with the lyrics downloaded from Genius. This will be easier than regular voice recognition since we already know what the rapper is saying, we just need to find out what time he says it. The next step is to use minim's beat detection to find out the time stamps of the beat. Then, since we know the timestamps of the lyrics and of the beats it's trivial to place the icons above the words the beat falls on. Finally, and most difficultly, it's time to find the rhymes. Doing this algorithmically is borderline impossible. Hip-hop artists often rhyme words that don't really rhyme by saying them with an accent or something, so I really struggle to imagine an algorithm that could find them from the written lyrics. The other option would be using voice recognition to find similar patterns in the waveform. This feels a little more possible, although still very difficult. Ultimately, my gut says this would produce a lot of false positives. So, my proposed solution is to allow rhyme annotations and crowdsource the rhymes from users. It feels like not far of a stretch for Genius to allow this, and then you have it packed nicely into the JSON object so it's easy to display. It'll also prove to be the most accurate since it's curated by human hands.



## WHY?  
I remember speaking with the father of one of my friends when I was a tween about rap music. He told me that most people don't actually know how to spell the word rap because there is a silent "c" in front. I laughed it off at the time but as I've gotten older and my affinity for hip-hop has grown, it kinda breaks my heart. He really just didn't get it. He couldn't see the poetry in the lyrics, he didn't get the story being told, and he didn't see the references being made. Without that, all he saw was technically less challenging music with lots of curse words that was written by people he had prejudices against. 

In a sentence, I want to make hip-hop more accessible to dumb white people.

## INSPIRATION IMAGES  
[The video that inspired the project](https://www.youtube.com/watch?v=QWveXdj6oZU)
![](http://i.imgur.com/QFQt3lF.png)
![](https://i.ytimg.com/vi/9gJyC5hTpWI/hqdefault.jpg)

## ANYTHING ELSE
[Text Info](http://usabilitynews.org/a-comparison-of-popular-online-fonts-which-size-and-type-is-best/)