- [repo](https://github.com/audrrrrrrrey/molab-2025-09-audrrrrrrrey)
# MoLab Weekly Documentation

## 13 bubble bounce

after feeling overwhelmed by the nebulous documentation that exists for arkit, i decided to forget ar for the final project and shift my attention to haptics. i had always planned to use haptics in my final project, but they were originally going to be just the fun thing i sprinkled on at the end. however, given that i was excited about trying them, and not so excited about the ar documentation that seemed to only take the form of ai-voiceovered videos and outdated swift frameworks, i decided to make them the main thing i toyed with until something interesting emerged.

haptics are interesting to me because they are native to apple and super tactile. i've been interested in touch interactions lately and creating games that are more like toys than being goal-oriented, so this seemed like a perfect opportunity to dive into those things.

the first week, i created three buttons that linked to three different functions. the first returned the built-in "error" haptic. the second two were custom haptics using the core haptics library, which gives you full control over each haptic's feel and duration.

the second week, i tested out different gestures -- tapping, pressing, pinching, rotating, and dragging -- in the same vein.

for the final app, i created a ball-bouncing toy that employs the iphone's accelerometer, physics, draw functions, gestures, and haptics. the ball can be interacted with by tilting the phone to make it move, dragged, and pinched to enlarge or shrink it. it can also collide with four walls no matter the size. finally, each of these gestures is mapped to haptics feedback to make it feel tactile.

overall, i imagine the app being used as a sort of sensory toy, something mesmerizing to play with, something to relieve boredom. learning swift was a challenge for me, but i'm satisfied with what i was able to make with limited time. 

here is a full list of references:
- https://www.hackingwithswift.com/books/ios-swiftui/adding-haptic-effects for an intro to haptics
- https://www.hackingwithswift.com/books/ios-swiftui/how-to-use-gestures-in-swiftui for an intro to gestures
- https://www.hackingwithswift.com/forums/swiftui/playing-sound/4921 for sound
- built off existing code from https://github.com/NDCSwift/SensorExample/blob/main/SensorExample/ContentView.swift for motionmanager
- https://github.com/molab-itp/05-BubbleLevel as a reference for motionmanager
- apple's hapticricochet demo app https://developer.apple.com/videos/play/wwdc2021/10278/
- apple docs for looking up syntax and features
- chatgpt as a helper for physics, some shapes drawing, some errors

## 10 Final Project Proposal
My final proposal is creating a satisfying haptic toy that can be interacted with using various gestures. To make it satisfying, the load will be on creating beautiful visuals and haptics that feel good. I'll likely be skipping on sound, since I imagine this app being used in public, where the device would often be muted anyway. I'll split the work up like this...

* Week 10 - Learn haptics, research
* Week 11 - Learn sensors, build sensor tilt with ball
* Week 12 - Create custom haptics, combine sensor with haptics
* Week 13 - Create draggable visuals, polish, debug

...with the bulk of the work being on the final week. The first two weeks will be focused on learning and experimenting, since I felt that during my attempts towards an AR app that I had not learned enough about Swift's structure before attempting a large project.

## 10 hand gesture detection
after feeling overwhelmed by the nebulous documentation that exists for arkit, i decided to forget ar for the final project (at least for now) and focus on playing with haptics. i was always planning to use haptics in my final project, but they were going to be just the fun thing i sprinkled on at the end. however, given that i was excited about trying them, and not so excited about the ar documentation that existed in ai-voiceovered youtube videos and outdated swift frameworks, i decided to make them the main thing i toy with until something interesting emerges.

haptics are interesting to me because they are native to apple and super tactile. i've been interested in touch interactions lately and creating games that are more like toys than being goal-oriented, so this seemed like a perfect opportunity to dive into those things.

here i've just created three buttons that link to three different functions. the first returns the built-in "error" haptic. the second two are custom haptics using the core haptics library, which give you full control over the haptics feel and duration.

my big reference for this week was [this hacking with swift article](https://www.hackingwithswift.com/books/ios-swiftui/adding-haptic-effects) that served as a great introduction to haptics. 

## 8+ From Here On...
Since I'm done with the grindy part of learning swift, weekly documentation will hereby exist solely in the READMEs of each weekly folder.

## 7 Started AR Drawing App Project
With lots to learn in the process. Skimmed over gestures, DrawingKit, ARKit (just the camera), and got more familiar with nested views.

## 6 SwiftUI Learning Through Project
Last week I got to a point where the 100 Days of SwiftUI tutorials were no longer directly applicable to class, so this week I didn't continue 100 Days of Swift. Instead, I started with the homework to manipulate the data saving demo and learned more about SwiftUI along the way as I ran into issues or curiosities.

## 5 SwiftUI Learning Continues
This week I covered days 23-25 of 100 Days of SwiftUI, learning about how order affects modifiers, how to split up a view into multiple views, and how to use ViewModifiers for efficient coding. I also did a quick review of what has been covered so far.

I felt after going though these videos that I would benefit from just reading through the SwiftUI documentation and seeing what's possible beyond what's covered in these tutorials. Doing this helped solidify my sense of the general structure of SwiftUI (for example, realizing why "Core" was attached to some specific components of the framework), as well as showed me the possibilities for my final project. In particular, I'm interested in learning more about Core Animation and Metal, which is used for creating 2D and 3D graphics for games.

## 4 SwiftUI Learning Begins

This week I covered days 16 to 22 of 100 Days of SwiftUI, building projects 1, 2, and the challenge between them. My notes, building from the weeks before, are [here](https://github.com/user-attachments/files/22670182/Swift.and.Swift.UI.Learning.pdf).

I built an app called WeSplit to split money between multiple people, a challenge project that applied concepts from WeSplit to do length conversion, and a simple trivia game called Guess The Flag.

I feel much better using Hacking with Swift than I did following LinkedIn Learning; I find the pacing to be much better and the challenges more directly applicable. I feel like I have a basic grasp of SwiftUI's structure (forms, navigation views, stacks) and UI elements (colors, buttons, alerts) now.


## 3 Swift Learning Completed
This week I completed modules 1 through 7 on LinkedIn Learning. My notes are recorded [here](https://github.com/user-attachments/files/22552050/Swift.Learning.Documentation.pdf).

I had trouble grasping some of the more complex data structures, and I find it difficult to imagine actual use cases for them. I realized that my grasp of optionals is particularly weak as they were roped into some of the explanations of the other data structures. I think next week I'll try to use 100 Days of Swift as a refresher, especially since I plan on learning SwiftUI through that site as well.


## 2 Swift Learning Continued

I've continued following the LinkedIn Learning tutorials and have started module 5 out of 7, on functions. So far I've covered Swift basics, variables, collections, and control flow, as well as completed challenge exercises on each one. I'll post my Notes on Swift learning, on Github next week.


## 1 Swift Learning Plan

I plan to use LinkedIn Learning to learn Swift since I learn best by watching videos. My plan is:

Week 1 (this week): Finish two modules (1 hr)
Week 2: Finish the rest of the modules (3 hr) + Playground (1 hr)

I also spent a lot of time this week fixing my iCloud / Xcode situation.