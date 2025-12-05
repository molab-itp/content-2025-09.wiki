# repo
- [repo](https://github.com/maiigg/molab-2025-09-maiigg)
# weekly
## Week 1

*  4 Hours of 100 Days of Swift (Days 1-7)
   * familiar with all these content from experience in other languages 
*  3 Hours on HW1 Coding Assignment, getting used to swift for loops and declaring variables

## Week 2

*  3 Hours of 100 Days of Swift (Day 8-12) 
* everything is relatively familiar aside from structs and access control  
*  3-4 Hours for Week 2 Coding Assignment, learning how image creation works

## Week 3

* Still a little confused about the difference between structs and classes, other than inheritance
* 2 hrs of 100 Days of Swift(Day 12(review) - 14)  - CLASSES, PROTOCOLS,opaque return types, extensions, optionals
* I am used to the ideas of classes from java, and protocols seem to be really similar to interfaces
* nil coalescing ??  -> basically if nil return this 
* if let and guard almost feels like try and except in python and java!
*Part 2: 3 hrs of HW3, Created a screen of raining emojis, learned a new technique using timer to replicate a p5 animation style where I could change the speed to be very fast
* took a long time to get the screen to do anything in the first place due to many many errors but I went through them one by one (e.g. syntax, wrong variables in the wrong places) 

## WEEK 4 

*I decided to expand on last week's homework and try to add an audio aspect to it! Anytime you click/press on an emoji, a unique noise is made! While the project did not require adding too much extra code, it took me a very very long time to understand WHAT I needed to add or change in order to get the result I wanted. At first, I just added audio files into my resources and I kept getting errors because of naming conventions. I figured out the cleanest way to handle this issue was to make a dictionary with emojis and the audio's corresponding file names  
*For the title page, I wanted to explore SwiftUI's customization of colors, fonts, etc.. I learned about the differences between HStack,VStack,and ZStack, which has helped so much in understanding what commands to put where. While there is no audio aspect in THIS page, it really helped me grasp the fundamentals of how the basic body of an app's appearance looks, and it was very much worth the time. 

## Week 5 

* 4.5 Hours on HW5 Coding
* I wanted to expand on the @APPSTORAGE example, and make an actual login page where multiple users can store their login info and new users can make new accounts, I am thinking about expanding on this for my final project, where it will be a personal portfolio where you can make your own portfolio to show off whatever work you please. For everyone to have their own personal page, logins are necessary.
*To start out, I realise the lack of security in this particular app, since you can just make a login and sign into the same page everyone else is going anyways, but to get started with the mechanics of a login page, this was a very helpful learning experience. One of the main issues I had was the navigation to another page since the user HAS to be logged in, but I looked up on the internet a different version of NavigationView, Navigation Stack. The syntax is a little different, but I was able to add a conditional statement that makes sure isLoggedIn is true so that the page can load. Overall, I can't wait to expand on this for later.
* @Environment is REQUIRED to be able to connect/access the changes in whatever sensor/lowlevel apple detectors 
* @AppStorage - WILL SAVE THE VALUE EVEN IF APP CLOSED AND REOPENED 

## Week 6
* 6 hours on homework
* 3 hours on navigating the JSON code, learning and knowing how the code actually works 
* 3 hours trying to do my own thing, which took longer than usual since I felt very uncomfortable with JSON 
* For this homework, since I was absent last week, despite watching the zoom recording, the idea of JSON files was still very confusing, so I wanted my homework to rely on one of the JSON examples heavily so I could follow along and understand everything as I went through the code. I am glad I did this since transfering the usage from the example to my project made me go through all the code, and I had to UNDERSTAND how everything worked to know what to change.

## Week 7
* so far: 3 hours on homework, working on combining filters together from InstaFilter project
* next day: 2 more hours on HW, added the SAVE and Storage portion of my project, used chatgpt for debugging, still not sure how the placing of .environmentObject(Storage()) debugs or fixes things 
* current issue: trying to explore other filters from CIFilter but hueAdjust does nothing
* never figured this one out, so just stuck to the preset filters from InstaFilter

## Week 8
* 3 hours on the actual tweaking and coding
* 1 hour to figure out the camera permissions and getting the live video to show up on the screen (ChatGPT used to debug permissions and such) 
* I was inspired by Mac's old version of photobooth where it would show you a gallery of the possible filters and you could see them all at once. I took the basics of the CaptureRecorder code and tweaked it to instead have an array of videos, each with filtered versions of the live camera. 
* I replaced FrameView with GalleryView, which creates the format for the array, and then utilised the Grid Format Code I learned last week for my edited photo storage
* In model-filterImage, I coded a new method which used similar logic as the original example's code, but obviously included tweaking to accomodate for printing ALL of the filters instead of one filter according to what was chosen. 
* It took a lot of tweaking and deciding what needed to be tweaked and where, along with where to add new methods, but once I had everything I needed, doing the formating and everything was more self-explanatory. 
* For debugging, I did use chatgpt for the errors when my app kept crashing because of permission issues, so I made it lead me through the process of adding all the permissions necessary. 


## Week9
*FOR MY FINAL: I want to work on a personal archive of all the historical pieces of clothing I am aware of, making them easily accessible to me whenever I need them. I want it to basically be like how museums have their collections but consolidated. utilizing some of the JSON examples, and my own ways of sorting each article of clothing (likely by date and region), I really want this to be useful for me after this class.
* Attempted an hour of FireCards, received so many errors that I couldn't understand, so I switched to MakeItSo which had a much more understandable tutorial. 
* 4 hours on MakeItSo, everything worked out until the end of Chapter 3 when it came to actually connecting it to FireBase 
*1 hour trying to get MakeItSo to even load on the app with Firebase, not working still 
* image of the error I came across the most, eventually went away after some tweaking but THEN it would still not work even with no errors...
<img width="450" height="300" alt="Screenshot 2025-11-05 at 16 04 48" src="https://github.com/user-attachments/assets/7205144f-b2e4-42ce-b0d9-6333c2988e70" />

## Week 10 - Project Proposal - My Personal "Museum" Archive
### Pitch
* For my final, I want to create an app that will personally assist me in my hobby of studying dress history, by having a quick, accessible searching algorithm where I can find any specific item and its information. I want to model it off of how museums have their online collections on their websites, where usually the item's image, date, color, origin, materials, and extra information are all listed (when known). 
* Web Example: The Met's Advanced Collection Search https://www.metmuseum.org/art/collection/search 
* Image example: https://www.metmuseum.org/art/collection/search/107620 
<img width="305" height="472" alt="Screenshot 2025-11-10 at 14 20 31" src="https://github.com/user-attachments/assets/2195398e-4ecd-428c-b711-0bc606a5a35d" />
<img width="876" height="335" alt="Screenshot 2025-11-10 at 14 20 54" src="https://github.com/user-attachments/assets/35f2acff-0696-4732-bdee-5db3ef330335" />

### Features 

* Want to relook at the JSONEditImage code, since i feel like that format will be of use, but don't want to copy the exact aesthetic/look of it, want to reference museum style if possible
* Potentially multiple photos of the item you can swipe through in one listing
* Search Filtering System where the user can narrow down search results, thinking about buttons or a survey-based search
* Each listing will contain all the info I would want at short notice, can click into it from a gallery 
* Scrollable gallery 
* Home tab, search tab, full collection tab 

### Working Timeline 
* Week 11 - Construction of the Base aka creating the tabs, a gallery system for each listing's images AND for all the listings
* Week 12 - the base search system (based on on filter), makes sure everything works - week 12 and 13 will probably take most of the time 
* Week 13 - Adding New Items, dealing with the JSON format, and image issues
* Week 14 - finishing touches, aesthetic stuff like colours,shapes, title page, smooth-running buttons/running filter, etc.

## Week 11 
* 1.5 Hours on attempting to connect my very own JSON file, had to rely on chatgpt for a debugging that had to make custom UUID in case it was empty and a custom decoder, link is in my Xcode file! Took awhile to finally connect it but it happened 
* 4 hours on finishing my tasks for week 11: the archive gallery tab, making the format of each listing item the way I wanted it to, and in accordance with my JSON info/file  
* Utilized the base of ImageEditJSON, built off of it based on my homeworks and new implementations to satisfy what I wanted to get done 
* Overall, feel in a very solid space to prepare to start the search system next week! 
<img width="328" height="683" alt="Screenshot 2025-11-21 at 0 20 25" src="https://github.com/user-attachments/assets/84cdce24-d7c3-41a1-965d-96917d8a2228" />

## Week 12 
* Created my search tab - 4 hours of work 
* separated date/decade search where decades are done in pickers, and everything else is in the Textfield which is basically a search bar which uses a string variable query to read user input
* spent around an hour cleaning small things up, like details in item information, making the search bar tab clean and more professional-looking
<img width="347" height="726" alt="Screenshot 2025-12-03 at 13 17 29" src="https://github.com/user-attachments/assets/2c5a1009-0709-4978-a9b6-83ef738eb277" />


## Week 13 

* Created Add Tab - took around 4 hours 
* on my planning, I wrote one week too extra, so I just combined the 13 and 14 and created an add item tab and tweaked all the stuff I needed to to finish up, which was around 3 hours 
* dealt with caps/no caps in search bar, added titles as a possible thing to search
* include reference to all sources - All of my references should be in my code comments, next to the bits of code where I used it as help or use their example
* lessons learned - Dealing with JSON and how particular it is but also when you get it right how easy it makes things. Also, just general organization of my code and how to separate different aspects of your code to make it easier for yourself.
* note possible next steps - Update Function/Button, ignoring extra accent marks in the SearchView, multiple photos in a slide view for each object, in general just smoother everything 

