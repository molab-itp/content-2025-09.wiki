- [repo](https://github.com/oleks4ndr/molab-2025-09-oleks4ndr)
# Weekly Updates

## Week13

- **Progress**: This week I have made significant progress working on the Connectly application and finally have a working 'v1' of the application. I have added most of the features that I have planned including: working Storybook where users can see a collection of their responses sorted by days; a main Home view where users can answer the daily generated prompts and see each others answers (updates in real time i think if i set the listener up properly), a profile view where users can see the settings, change their profile pictures, etc. Overall, I am extremely happy with how the app turned out and have learned so much about mobile app development.

- **Problems**: As I was finishing up the app, I found the main problem to be time. Every coding challenge I tackled was manageable with enough time to read through documentation, watch some tutorials, or have AI explain it to me. The main issue was actually having enough time to write out the code and test everything. As I was finishing up the app, I found Copilot to be my awesome test buddy. I had him look over my code, give me suggestions on what to improve for scalability, and I had it generate tests for me which allowed me to save so much time.

- **Lessons Learned**: I have learned a lot during these past few weeks working on this app. Firstly, I found many similarities with other full stack applications I have built for the web, but also many differences. The main on being is how to reason about the app behavior and storing data. Since I am not using a server backend like I normally would with a web app, I had to consider new approaches to storing data which lead me down a path to learning a lot about caching. I used caching for a lot of the app components, allowing the app to have an offline state and also just being more responsive. I also learned a lot about Firebase in general as a backend (auth + storage + noSQL db). I think Firebase is a really cool tool and am definitely looking forward to learning more about its capabilities in the future (need to do cloud functions).

- **Plans / Possible Next Steps**: Since I really like the idea and overall state of my application, I will continue to work on it and eventually I hope to release it to the App Store. While I enjoyed working on a mobile app, I found Swift as the language itself to be a bit too much at times. There are a lot of pros to using it and I really enjoy the flexibility it provides, especially SwiftUI, but the objective C remnants can be quite tedious to deal with at times. I am considering to possibly transform the app into a React Native app which will also allow me to publish to both the App Store and the Google Play Store. Ultimately, I have learned a lot but there is still a lot left to learn and a lot of more features I am hoping to add in the future.

## Week12
- **Progress**: Since this week has been cut short, I focused on optimizing a few workflows and start organizing the main tabs within the application. Added optimization in the form of caching the user profile pictures locally and only checking if the URL to the photo changed. This will help improve load times, and will also be very useful for later features (photo memory collections, photo updates, etc). As of now, I will first work to finish the general UI and UX on the main tabs before starting to work on the modules and logic for sharing and storing notes, photos, etc.

- **Problems**: When considering how to implement a local cache for large files (photos), I was at first unsure what would be the best implementation for this. Nonetheless, I ended up using FileManager from Apple's Foundation ([documentation](https://developer.apple.com/documentation/Foundation/FileManager)). Since the documentation was lengthy and a big hard to get through, I had ChatGPT summarize the main methods and functions I'd need to implement an image cache service to use in my app.

- **Plans**: See my plans in the final project [README](https://github.com/oleks4ndr/connectly-ios).



## Week11
- **Progress**: This week I worked on implementing the user connection flow and backend logic. At first, I thought I would have to use cloud functions to allow for real time syncing, but as I worked to implement this, I realized that I could use Firestore directly to update connection related field. Then for the realtime implementation, I learned about Firestore's snapshot listeners which did exactly what I needed [source](https://firebase.google.com/docs/firestore/query-data/listen#swift). Now, two users are able to connect and their accounts will be synced in real-time.

- **Problems**: No major problems apart from debugging and struggling before learning about being able to add a listener. I'll have to look back later at the listener logic to determine if I will need to keep it active after the connection/authorization state of the app to save memory/bandwidth on the cloud db.

- **Plans**: See my plans in the final project [README](https://github.com/oleks4ndr/connectly-ios).

## Week10
- **Progress**: This week I focused on implementing the next step of my final project, which is the user profile creation. Thankfully, after lots of tutorials, documentation, and eventually giving up my financial info to google I was able to set up a working run of my app where users can authenticate and upload a profile picture to Firebase Storage.

- **Problems**: Having already implemented authentication with Firebase, working with Firebase storage was pretty similar. However, I found it challenging to implement the view model for the profile page because I had to figure out how to compress the images to be under 1MB so I don't get charged and the whole concurrency model in Swift is still a bit fuzzy but I'm starting to figure it out more. I used Anthropic's Claude Sonnet 4.5 model for helping me understand how to structure the flow of the app components and it did an amazing job explaining to me in detail how each component should work with each other what what I would need to implement to make it work. 

- **Plans**: See my plans in the final project [README](https://github.com/oleks4ndr/connectly-ios).

## Week09
- **Progress**: I began working on my final project. Before even starting to code, I first had to plan it all out. I created a detailed wireframe and app flow diagram, (see in repo). After designing the UI and figuring out the business logic, I began diving deeper into Firebase services, specifically authentication. After setting up my projects folder structure, I started writing out some basic models following both the Firebase documentation and Youtube tutorials on how to get auth set up in my application. Nearly there!

- **Problems**: The biggest problem I have faced when trying to implement Firebase auth was not having a reliable model to base my code from. There are good and straightforward Youtube tutorials (thank you [Swiftful Thinking](https://www.youtube.com/watch?v=4FAuU5Ev-5Y&list=PLwvDm4Vfkdphl8ly0oi0aHx0v2B7UvDK0&index=3)), but the examples shown there are specifically 'demo' examples. I would like to know the actual best practices for implementing features now since I would like to eventually publish the app to the App Store.

- **Plans**: I will keep looking into proper Auth layout. Overall the authentication is nearly done. I have implemented most functions that I think I will need, but they still probably need adjustments. Need to look more into how Firestore works (can I make schemas?).

## Week08
- **Progress**: I finally added sound, which also came with haptics to my Timer application. Starting looking into how to get notifications working and specifically the new feature introduced on newer iOS versions the "live actions" which can be updated dynamically. Starting to brainstorm ideas for final project

- **Problems**: No big problems but I am starting to look into how to properly structure a Swift application, namely using the MVVM architecture. Still need to read more about it but seems similar not too difficult. Also starting looking into Swift concurrency... the concepts I mainly understand but it will take some time getting used to the syntax. 

- **Plans**: I will pause my work on the Timer app to start working on my final application for next week. Will come back to timer to add notifications hopefully pretty soon.

## Week07
- **Progress**: This week, I worked on adding new features to my application. I added a page where users can create progress logs, including an image and a description. I also improved the timer configuration menu to look like the native Apple timer picker. I added a better color scheme handling system, and limited users' ability to choose any color to only picking a theme (because not all colors work well in contrast). Overall, I am happy with the progress so far. 

- **Problems**: One issue that I am encountering is that when thinking of adding new features, I find my old implementation to be lacking in some way. Because of this, I have to rework my prior work; for example, I had to rework how the timerObject works and which properties are observable or not. 

- **Plans**: I am planning to implement the remaining features I have in the README for the latest homework submission, and to soon have the app be completely functional so that I can use it myself.


## Week06
- **Progress**: has been good this week. Starting to understand the Swift app-building workflow. Looking into the various wrappers (@AppStorage, @Observable, etc..). Continuing to develop the workout timer app from week 4, expanding on features.
- **Problems**: thankfully, I haven't faced many problems with my learning process. My largest concern currently is time constraint, since there is so much to learn about Swift. 
- **Plans**: I am really happy with how my workout timer app is turning out. I am planning to add numerous features to it in the coming week(s). Core features I am planning to add: another page with an "active" timer for time-based exercises, improve UX/UI (timer configuration page), add notifications, sounds, and haptics. 

## Week05
- explored various tutorials on how to structure and build apps with Swift.
- reviews class examples, starting looking into documentation on haptics, notifications, and background tasks
- unfortunately haven't had a lot of time this week to implement all the features I wish to have added to my app.

## Week04
- spent ~4-5 hours working on the first app using SwiftUI with a timer. 
- i found it to be much easier to learn about Swift app structure by watching videos of other people build simple apps from scratch
- discovered (Stewart Lynch)[https://www.youtube.com/@StewartLynch/videos], who does a great job documenting how to build and develop different features or apps with SwiftUI
- overall, I feel a lot more confident with understanding the app structure now, but it is still at times confusing getting used to Swift's syntax, especially regarding aspects like trailing closures, guard statements, etc.

## Week03
- spent ~3-4 hours finishing up protocols, extensions, and optionals.
- since Swift is a protocol-oriented language, its similar to other oop languages but with some differences.
- starting to explore swiftUI and understanding the basic app structure.

## Week02
- spent ~4 hours continuing with days 7,8...13
- having prior experience in other programming languages is very useful in understanding the same concepts in Swift
- i discovered some new concepts, such as extensions and protocols (which seem like C header files), may come in useful for building larger classes / structs or defining a base template
- really frustrated with the strongly typed language... having to do a lot of int to double and back concatenations. 

## Week01
- completed days 1-7 gradually throughout the week (spent around 2/3 hours)
- getting familiar with the new syntax
