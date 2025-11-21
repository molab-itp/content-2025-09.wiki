- [repo](https://github.com/jerryisjenny/molab-2025-09-jerry)
# Weekly
Week1: Day 1-7
In the first week, I familiarized myself with Swift by following Days 1 to 14 of the "100 Days of SwiftUI" tutorial, spending approximately three hours in total. This time I studied Days 1-6 and part of Day 7. I plan to study Days 7-11 in the second week and complete the remaining content in the third week. 
For the content in Days 1-6, since I had already encountered most of it in my Python class, I spent most of my time adapting to Swift's syntax and restructuring my knowledge framework while following the tutorial. Enums and Type annotations were completely new concepts to me, so I initially struggled with learning them and couldn't quite understand where they should be used - this was one of the difficulties I encountered. 
Additionally, another challenge I'm currently experiencing is the disconnect between what I've learned and practical application. With some code, if given clear instructions I can write it, but I'm unable to analyze and break down all the necessary steps needed to achieve a target outcome based on a goal alone.

Week2: Day 7-10

This week I studied Day 7 to Day 10. Since I spent too much time on the closure section, I postponed Day 11 to next week. Because I had already been exposed to many similar concepts before, the closure part was where I spent the most time. For me, it was a completely unfamiliar concept, so I had to spend a long time understanding it.
The points that confused me the most were:
1. Its form is sometimes too long, which makes me prone to errors when reading or writing code.
2. Its function is still relatively abstract to me—I often don’t understand in what situations I should use it.
To deepen my understanding, I plan to let AI give me some hypothetical scenarios so I can try writing corresponding code. Although I’ve already started doing this, I think the amount of practice is not enough to achieve the results I want, so I’ve decided to keep pushing forward with more exercises.

Week3: Day 11-14

I spent about eight hours in total studying the content from Day 11 to Day 14. When learning about structs, I relied on my prior understanding of classes to make sense of them, so this time I first spent quite a bit of time understanding the differences between the two. Since my previous knowledge of classes was not systematic, I focused mainly on two questions in the class module: How to add initializers for classes and How to create a deinitializer for a class.
The content in Day 13 and Day 14 was also a completely new area for me, so I spent extra time trying to understand them. I made use of AI to generate practical examples and analyze the functions of these concepts, but perhaps because my current understanding of code is still limited to relatively shallow, visual feedback, I still find the aspects related to data processing rather abstract. Next week, I will focus on summarizing the knowledge points that I’m still not familiar with and organize them into a separate document to serve as supplementary material.

Week4

For this project, I mainly followed the audio state demo file provided by the professor. I imitated part of the Apple Music UI style, trying to make the interface as simple as possible, and used SF Symbols to make it look more visually appealing. Since I needed to create two different screens, I was inspired by DJs and wanted to implement a feature that mimics DJ scratching sound effects. To achieve this, I used AI tools to learn how to process this effect. Through this process, I learned how to make greater use of AVFoundation’s capabilities.

However, I still have an unresolved issue: when I switch back from one page to the main page, white corner animations appear on the four edges of the screen. I tried changing the background color in both the ContentView and at the App level, but it didn’t solve the problem.

Week5

This week, based on last week’s music player project, I added an adjustable playback progress bar. I used the timer example to achieve this feature. I applied the onReceive function from the example to record the progress, but at first, when I wrote the line
let timer = Timer.publish(every: 0.5, on: .main, in: .common).autoconnect()
an error appeared. With the help of AI, I learned that I needed to import Combine, which solved the problem.

This week, I also reviewed some of the previous Swift lessons and started learning SwiftUI Project 1, because I realized I had forgotten some earlier content. Due to a heavy workload during midterm season, I only managed to complete one project this week.

Week6

This week, I followed the chipssave project to learn about JSON saving and loading. During this process, I encountered several issues.

The first problem was that my data contained a date type, so I needed to set a specific encoding strategy to make it human-readable. To solve this, I asked Claude, who taught me to use .iso8601 to convert numbers into the standard date format.

The second problem was related to music playback. Initially, I set the music to play upon clicking, but I noticed that whenever I entered a new page whether it was MediaPlayerView or ContentView the song would automatically play for half a second. Claude suggested preloading the audio into memory and adding a short loading delay before resuming playback at the previous position. This way, the progress bar and other UI elements would display correctly.

This week, I also started learning about animation-related code, and I plan to continue next week, as I intend to include a startup animation in my final project software.

Week7

This week’s assignment was based on the example project, Instafilter. I modified it by adding different visual effects, and the whole process didn’t present any major difficulties. This week, I continued studying animations and started exploring how to turn images into 3D models. For my final project, I want to create a system where users can first edit an image and then generate a 3D model based on it. I think this will be a big challenge for me, but I’ve decided to start learning about it now.

Week 8
Still stuck

Week 9
I go through the whole tutorial and follow the instructions on it, but it still makes me a little bit confused. I think I should spend more time to totally understand it, and I don't know why even i follow each step and promise the code are same, it still can not run.

Week10

This week, I start my final project and make the first demo for it. In this week, I learned how to detect the faces in the picture user upload. 

My final project is an app which can add glitch effects on the face in the image and makes a 3d model based on the edited image. When people open this app, they should upload an image which has only one face on it or take a photo instantly. After detect the face sucessfully, they can add different effects on it, the ideal result is the effect only influences the face part in the photo. After finishing edition, they can choose to save the edited image or produce the 3d model based on the photo.

And here is my plan for my final project: 1. Nov 14-Nov 21: Start to learn the code of make 3d model from image and try to find the minimum number of photos it needs. And also finish the glitch filter part(include allow user take photo instantly). 2. Nov 21-Nov 26: Keep learning on making 3d model from image cause I think it will take me a lot of time. 3. Nov 26-Dec 05: Combine all the parts together. If time is enough, maybe make an easy animation at the start of the app?

Week11

This week I finished the edition part. I asked claude to help me to write the code of detecting the face area and accurately change the size of sense organs. Rightnow, I need more time to understand it and there are some details of the code needed be adjusted. Anyway, next week I still need to work on the generate 3d model stuff.