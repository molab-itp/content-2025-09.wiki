- [repo](https://github.com/rvbylee/molab-2025-09-rvbylee)
# weekly 

## Week01
[Week01 Homework](https://github.com/rvbylee/molab-2025-09-rvbylee/tree/main/Week%201)
I focused on learning the fundamentals and spent about an hour experimenting with the text art playground. It was actually fun getting to play around with moon phase emojis and see how the code translated visually. 

## Week02
[Week02 Homework](https://github.com/rvbylee/molab-2025-09-rvbylee/tree/main/Week%202/Ascii-week-2.playground)
It was fun making ascii art as it was something that I’ve always been interested in doing. This assignment took around a bit longer than I expected though. I ended up making a butterfly! 

## Week03
[Week03 Homework](https://github.com/rvbylee/molab-2025-09-rvbylee/tree/main/Week%203)
This assignment definitely pushed me more than the previous ones. Most of my time went into understanding the fundamentals, which felt noticeably more complex compared to earlier weeks. Once I got a handle on that, I spent about two hours building my single-view app, referencing the example we were given to get started. I ended up creating an animation that generates circles of different colors and sizes that appear and fill the screen dynamically. I got a sense on how SwiftUI handles real time updates with TimelineView. I also learned that even small changes in variables (like line width or cell size) can completely shift the rhythm and feeling of the animation.

## Week04
[Week04 Homework](https://github.com/rvbylee/molab-2025-09-rvbylee/tree/main/Week%204/AnimalSoundApp)
I spent about 4 hours coding an app that plays different animal sounds using the demo provided as a reference. I got to experiment with SwiftUI’s layout and integrate audio playback using AVFoundation , which was something new for me. I learned how to connect user interactions (like button taps) to sound functions, and how to organize code so that everything stays readable and functional. I also got a better understanding of how @State works to store and manage dynamic data within a view, and how Swift handles importing and playing media files.


## Week05
[Week05 Homework](https://github.com/rvbylee/molab-2025-09-rvbylee/tree/main/Week%205/AnimalSoundApp)
This week’s assignment was mainly an expansion of my Week 4 Animal Sound App but this time with a new layout and added functionality for data storage. I used @AppStorage to save the user’s preferences such as the last animal sound played and whether the sound was muted even after the app was closed. It was definitely more challenging than the earlier version because I had to figure out how to make the data persist properly and interact smoothly with the rest of the app. I ran into an issue where the sound wouldn’t play after toggling the mute switch back off. I eventually realized it was due to how the isMuted state was being read before the sound function was called. After debugging and restructuring the logic inside the playSound function, I was able to fix it by adding a condition that checks the mute state before running the sound code.


## Week06
[Week06 Homework](https://github.com/rvbylee/molab-2025-09-rvbylee/tree/main/Week%206)
This week I built an app called bloom and I wanted it to be a task managing app where tasks “grow” with emojis. It was a step up from previous assignments because I wasn’t just wiring buttons to actions. I stored everything in UserDefaults using @AppStorage. The tasks kept disappearing every time I relaunched which I realized was due to a decoding failure from empty or malformed JSON. I fixed it by setting a default value for tasksJSON and adding a safe load path that falls back to an empty array when decoding fails. I also noticed that some tasks were showing up under the wrong day a “date drift” from inconsistent date handling so I created a single helper function, BloomTask.key(for:), to generate all date keys using the same calendar logic. Another difficulty I encountered was from deleting items in a filtered list since my main array stored all tasks but the view only showed today’s, the wrong items were being deleted.


## Week07
[Week07 Homework](https://github.com/rvbylee/molab-2025-09-rvbylee/tree/main/Week%207)
This week, I created an app that extracts and displays the dominant colors from any photo. The idea was to connect visual creativity with code that turns an image into a simple color palette. I spent most of my time learning how to work with PhotosPicker, UIImage and Core Graphics to process pixel data. It was challenging at first because I had to figure out how to analyze and cluster similar colors efficiently, but I eventually solved it by reducing color precision and counting pixel frequencies. I also added a feature to save the palette as a strip image to Photos, which taught me how to use ImageRenderer for exporting SwiftUI views.

## Week08
[Week08 Homework](https://github.com/rvbylee/molab-2025-09-rvbylee/tree/main/Week%208)
I built a simple photo manipulation app that lets you pick an image, tweak saturation, and apply basic filters (Sepia, Noir, Vignette), then save the result. For selection a small Core Image pipeline (CIColorControls and optional filter), and a single render pass with CIContext to produce both a SwiftUI Image (for display) and a UIImage (for saving). The UI stayed intentionally minimal a segmented control for filters, sliders for parameters. The hardest part was managing state so edits updated smoothly but once I separated the original image from the processed one, it worked!

## Week09
[Week09 Homework](https://www.notion.so/Final-Project-Proposal-2b2afa27474180d48706d5119673ac11?source=copy_link)  
So basically I’m turning my Scriblit website into a phone app. The original Scriblit was just a silly web thing I made where every day there’s a random funny prompt (like “grandma at a rave” or “fish in a suit”), and people upload their little drawings. I built that one with Node/Express/EJS, and it worked, but it always felt like a drawing project should live on a device where you can actually draw. With your hands. Or a pencil. Not just upload a PNG like homework.

## Week10 
[Week10 Homework]()

## Week11 
[Week11 Homework](https://github.com/rvbylee/molab-2025-09-rvbylee/tree/main/Scriblit)
I learned PKCanvasView and how it lives in the UIKit. And because swift doesnt have a native drawing surface yet, I had to create a bridge through UIViwRepresentable. I also built a small data model ScribEntry which contains all of my prompts. My next steps are refactoring. Next week I plan on connecting the app’s submissions to a persistent database so drawings are stored and retrievable across sessions and devices. I also want to make the canvas more customizable including adjustable pen width, color wheel for multiple colors and more nuanced tool options

