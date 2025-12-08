- [repo](https://github.com/anna-wynn/molab-2025-09-wynner)
# Wiki Page

week 1
-----
Day 1 Notes
- var = can change
   ex. var name = "Ted" // this would be discarded
           name = "Chris"
           name = "Fiona"
- let character = "Daphne" // cannot change
- variables can store temporary data
- Strings
  1. very case sensitive
  2. """ .... """ //line break, makes code easier to read, 3 final quotes must be on a line themselves to be valid

-----
Day 2 Notes
- Booleans // true or false
- ! = not // flips boolean value from false to true/ true to false 
- string interpolation = +
- + / += : operator overloading
- "blah blah \"word\" blah" // quote inside the string

- let name = "Taylor"
  let age = 26 
  "Hello, ..... \(name)...\(age)..."

- cannot add different data types together

-----
Day 3 Notes 
- start and end arrays using square brackets []
- position in the array is called index
- append() to add new items
- sorted() // sort in alphabetical ascending order
- reversed() // reverse array
- contains() // will give true/false 

- dictionaries let US decide where items should be stored
  ["name": "Taylor", "job": "Singer", ...]
   name and job: keys.    Taylor and Singer: Values

- Dictionaries let us choose a "key" that identifies the item we want to add, whereas arrays just adds each item sequentially
- Default: is a backup value, if there is no value then it will show default value

- dictionary has to have key and value
- must place colon after default when reading a defult value // ["m", default:"m"]

- Set: cannot add or duplicate things therefore does not store things in an order // use insert() instead of append()
- Set has to be Set([...]) // must pass in an array of items

- Enumeration //allows swift to recognize true or false (kinda like booleans)
  1. faster safer for more complex code
  2. sed when there is a set amount of things like suits in a deck of cards or days in a week

-----
Day 4 Notes

- Type annotations: let's us be more explicit about what data types we want
   - var score: Double = 0
   - String, Int, Double, Bool
- If you wanted to create and EMPTY array of strings, you would need to know the type
  - Var teams: [String] = [String]()
- Type inference: to figure out what data we're storing

-----
Day 5 Notes

- == -> equal to
- != -> not equal to 

- isEmpty -> is also a function very direct to checking whether there is content or not
- Else blocks
- Else if blocks
- && to combine 2 conditions together (logical operator: combines booleans to make a new boolean)
- || -> or
- && -> true if both subconditions are true. || -> true if either one is true

----------------------------------------------------------------------

Week 2 
--------

For this assignment, I created a Swift Playground that loads and displays ASCII art stored in external .txt files. Instead of hardcoding ASCII art directly into the Swift file, I learned how to use the Resources folder in the Playground to store plain text files. Using the function load(_:), I was able to reuse the same code to print different files like text.txt, coffeemug.txt, icecream.txt, teabag.txt, and teapot.txt. This taught me how to work with Bundle.main and file handling in Swift, which is something I hadn’t done before.I ran into some challenges while setting everything up. At first, I wasn’t sure where the .txt files were supposed to come from or how to add them into Xcode. I learned that in a Swift Playground, you have to add them into the Resources folder so that Bundle.main can actually find them. Once I figured out how to create .txt files in Xcode and paste ASCII art into them, the code finally worked. Another challenge was understanding how to put my project on GitHub. I used GitHub Desktop to move my Playground into my existing repository, commit the changes, and push them online.

100 Days of Fundamental Swift UI:
- I completed and took notes on paper from day 7 - day 14

----------------------------------------------------------------------

Week 3 
--------

When I first started this assignment, I struggled with understanding how to properly structure my SwiftUI files. I wasn’t sure if I needed multiple files or if I could keep everything in just two, so that part confused me at first. I also ran into simulator errors with strange log messages, which made me think something was wrong with my code when it actually wasn’t. Another challenge was figuring out how to set up my project with GitHub Desktop, since I kept getting the message about cloning only into empty folders. Through these challenges, I realized that a lot of the issues were more about workflow and setup rather than the actual Swift code. Once I got the basic Canvas code running, I enjoyed experimenting with arrays and random elements to create different outputs. I liked how simple changes, like adjusting the grid size, completely changed the look of my project. I also felt proud when I finally saw it working in the simulator after troubleshooting the errors. Overall, I learned that the process of debugging and fixing setup issues is just as important as writing the actual code, and it gave me more confidence working in Xcode.

100 Days of Swift UI:
- I completed another 7 days, however it was getting a little more confusing as all the functions came together. The quizzes were okay and I think it did help me solidify my understanding of the fundamentals.

---------------------------------------------------------------------

Week 4 
-------

I created a SwiftUI app with two different pages (and different functions) the first one is a live clock (knowledge from previous network media class). I also wanted to make it into a stopwatch, where I can do a countdown. I think one of the biggest challenges for me was to get the clock to work because I had a very similar project that I did in my networked media class with clocks and therefore I was trying to get the code to work, however, I realized that the set up was a lot different than doing it on VS Code, therefore, I asked ChatGPT if it could help me with merging my code using Swift. For errors, at first when I tried to simulate it, it mentioned an “auto connect” error which I figured out after it was because I did not import Combine.

----------------------------------------------------------------------

Week 5
-------

When I added the @AppStorage page to my app, one challenge I faced was figuring out how to integrate it with my existing navigation and environment setup without breaking the audio manager. I also realized that using the same storage keys from the example caused my data to overlap with older projects, so I changed them to unique names like "ta_username" and "ta_score". Another issue was that the live preview kept crashing until I ran the app directly on the simulator, since @AppStorage needs a proper runtime environment. I also had a small bug where my TextField didn’t update because I forgot to use the $ binding syntax. ChatGPT helped me understand how @AppStorage connects to UserDefaults and guided me through debugging these errors.

----------------------------------------------------------------------

Week 6
-------

For my TimeAudio app, I wanted to create something that combines both time-based interaction and audio playback. The app has three main pages: a live clock with a countdown timer, a soundboard for playing looping audio tracks, and a new settings page that uses @AppStorage to save data across sessions. I structured the app using multiple SwiftUI views and an AudioManager class that controls playback through environment injection. The clock page uses a timer that updates every second, while the soundboard lets me play, pause, and adjust volume. The new AppStorage page tracks things like username, score, and a sound toggle that persist even after closing the app.

Throughout the process, I learned a lot about how SwiftUI handles data flow and state management between views. Some of the main challenges included debugging missing imports, fixing environment scope issues, and understanding how @AppStorage interacts with UserDefaults. I also had help from ChatGPT while structuring the files and resolving syntax errors, which made the process less confusing. Overall, this project helped me strengthen my understanding of SwiftUI architecture and how to make an app feel cohesive across multiple features and pages.

----------------------------------------------------------------------


Week 7
--------
ExpressionFilter App Documentation
I started by studying how FaceMeshApp tracked facial features using ARSCNViewDelegate and how InstafilterApp processed images through CIFilter. I then combined these into a single structure:
1. ARFaceMeshView.swift: handles ARKit face tracking
2. ContentView.swift: manages photo imports and filters
3. ExpressionFilterApp.swift: app entry point
Using UIViewRepresentable, I bridged ARKit with SwiftUI so expression intensity could update live. Each expression (smile, cheek puff, brow raise) was turned into a numerical value that controlled filter parameters like intensity and scale.

I was happy with how smoothly the face mesh and filter system worked together once everything was linked. The facial expressions updated in real time, and the filters responded visually in both the AR view and photo mode. The integration of sharing and saving features also worked nicely.
Some issues I ran into:
1. Type Conversion Error: ARKit’s blend shapes returned Decimal values. I fixed it by switching to .doubleValue for safe conversion to CGFloat.
2. Simulator Limitations: ARKit requires a TrueDepth camera, so I had to test on my physical iPhone.
3. Deployment Target Error: Lowering the target to iOS 18.0 fixed version conflicts.
4. Privacy Crash: The app initially crashed because Info.plist lacked required keys. Adding the following solved it:
NSCameraUsageDescription
NSPhotoLibraryUsageDescription
NSPhotoLibraryAddUsageDescription
I liked how this project turned body movement into a design input. Instead of sliders or buttons, expression became the control. It also helped me understand the relationship between SwiftUI, UIKit, and ARKit better. Debugging felt like part of the creative process, and I learned how technical precision supports expressive interactivity.

----------------------------------------------------------------------



Week 8
-------
When I began this project, I wanted to make something more than a regular filter camera (the code example provided in class), so instead, I wanted to create an interactive, expressive experience that visualizes movement as a sort of digital painting. That’s how the idea for the Interactive PaintCam came about. I was really inspired by the concept of translating motion into visual texture, so I built on the CaptureRecorder example and modified it to detect frame-by-frame differences, using that as a measure of motion. The more I moved, the larger and bolder the “brushstrokes” became through Core Image filters like CIPixellate and CICrystallize. It made the camera feel like a paintbrush that responds directly to presence and movement.

There were definitely challenges along the way. First, Xcode kept throwing signing and permission errors; I had to debug missing imports and issues with `ObservableObject` by adding Combine, fixing data bindings. The biggest struggle, though, was to get the real-time filters to process smoothly while recording. By understanding how Core Image pipelines interact with AVFoundation took some trial and error. Through a lot of testing, I finally got the app to record video with live motion-reactive effects. 

----------------------------------------------------------------------


Week 9 
-------

Final Project Ideation

1. MindMeld - AI Emotional Companion
- Gentle daily check-in that helps anyone notice patterns in their emotional state without feeling clinical. 
- User speaks or types for 30-60 seconds, the app listens for tone/word cues (calm, stressed, excited) and then reflects that back as a 'mood flower' plus a one-sentence insight.
- two inputs: voice + text
- for voice: record locally with AVAudioSession, transcribe with Whisper (API to start, the. consider on-device) and run lightweight sentiment/emotion classifier (either small CoreML classifier on the transcriopt or simple API sentiment while I prototype)
- Mapping scores to visuals and store entries locally with Core Data. 
- V1 features include: record, analyze, mood flower + note, history timeline with weekly trends
 

2. ClearVoice - Real-time Speech Aid
- supportive practice tool for clearer, calmer speech
- useful for interviews, presentations, or language learning
- gives actionable feedback and a friendly readasbility suggestion for a sentence I'm about to say
- while I speak, I stream audio frames and either do a low-latency on-device metrics 
- run lightweight detectors

----------------------------------------------------------------------


Week 10 / 11
-------

MindMeld is an iOS application intended to present users with a daily soft emotional check-in and give personalized insights without a clinical tone. The app provides support for both voice and text inputs, allowing users to speak or type for about 30–60 seconds. Using the power of sentiment and emotion analysis from services like AssemblyAI and MeaningCloud, MindMeld visualizes each user's emotional state as an animated "mood flower" with gentle reflections. Data is stored locally using Core Data, allowing users to review their emotional history and observe weekly trends over time.

Currently, MindMeld is in its draft and prototype phase. Most key features have been implemented, including voice recording, text input, sentiment analysis, mood visualization, local storage, and basic user interface components. However, several technical issues remain to be addressed before the project will be production-ready. These challenges include the configuration of the Core Data model, such as manually creating entities and duplicate files; build errors raised because of file conflicts in Xcode; basic error handling with limited offline support; and secure API key management, where API keys are not stored securely. Resolving these issues and refining this implementation, especially the build and Core Data integration, are the top priorities for the next development steps.

The roadmap for the project has several enhancements envisioned for the phases of work to come. Immediately, goals include stabilizing the build, improving data model recognition, testing across iOS devices, and general code clean-up. Short-term improvements include on-device transcription and a CoreML-based emotion classifier for improved privacy and offline processing, advanced mood flower visualizations, and increased data export options. Medium-term plans include upgrading the user experience with reminders, deeper analytics, and personalization features, while longer-term ambitions revolve around security, optimizing performance, overall testing, and preparation for App Store release. Longer-term, MindMeld will evolve into a fully privacy-focused, on-device emotional wellness companion that meets Apple's standards for privacy and local data processing.

----------------------------------------------------------------------

Week 12/13
-------

Current Implementation and Updates:
MindEase is an iOS application built in SwiftUI, allowing users to track emotional patterns via their voice and text input. The app uses Firebase Authentication and Firestore for user accounts and cloud storage, enabling secure, per-user mood logging. For transcription, AssemblyAI Universal replaces OpenAI Whisper with a free tier of 5 hours/month and reliable accuracy. Emotion classification uses the Hugging Face Inference API; the used model, j-hartmann/emotion-english-distilroberta-base, is mapped to 11 categories: Happy, Sad, Tired, Scared, Angry, Nervous, Shy, Excited, Bored, Worried, Sick. This mapping is done client-side through keyword matching and API results. The architecture includes services for authentication, audio recording, transcription, emotion analysis, and Firestore operations, among others. SwiftUI views include Login, SignUp, Home, History, and a custom MoodFlowerVisualization component that maps emotions to colors and sizes derived from confidence scores.

Future Plans and Challenges:
Other plans for future work are the inclusion of weekly and monthly trend visualizations, further refinement of emotion mapping to increase accuracy, supporting offline mode with local caching, and further exploring on-device transcription to reduce API costs. Challenges that arose during the development process involved initialization order with Firebase, limitations of property wrappers in Swift, and various configuration woes regarding file naming or missing imports. Solutions involved restructuring the initialization, using @StateObject, paying attention to proper naming of files, and adding necessary imports. This concluded, the app is functional, with a great starting foundation to expand from for possible future features.

----------------------------------------------------------------------

Week 14
-------

FULL FINAL DOCUMENTATION:
[LINK](https://shrub-dragon-99e.notion.site/MindEase-App-Final-Product-Documentation-2c0c925271858044ac4ef7b94de71939?source=copy_link)




