# Final Project
[Noted](https://github.com/CrystalZBY/MoLab-202509-CrystalZBY/tree/main/Final%20Project/Noted) (in progress...)
## Proposal
[Final Project proposal](https://wp.nyu.edu/crystalz/2025/10/24/final-project/)

## Breakdown
1. Preset self-care behaviors —> specific activities —> mood select —> free journaling: JSON
2. Customize all selects
    * High priority
        * Specific activities of each preset self-care behaviors
        * Mood select
    * Low priority
        * Self-care behaviors
3. Data visualization (highlights & graphs) not sure how????
    * High priority:
        * History histogram
        * Self-care behaviors + mood associations
    * Low priority:
        * Weekly, monthly, yearly data
        * Insights
4. Add/edit history entries
5. Connection with HealthKit (Sleep, exercise, mindfulness data)

## Timeline
### 11/14
* finish one preset self-care journal flow
* Understand JSON
### [11/21](https://github.com/CrystalZBY/MoLab-202509-CrystalZBY/tree/Week-11/Final%20Project/Noted)
* Finish all preset self-care journal flows
* Try customize selects
* Start data visualization

* finished updated JSON with all entries

### 11/26
* finish customize selects
* Work on data visualization
### 12/5: final presentation
* Put all together
* Try add/edit history entries

# Previous Idea: Doodle
## Breakdown
1. mood tracking
    1. saving data (chosen mood) in JSON --> done [Mood Tracker](https://github.com/CrystalZBY/MoLab-202509-CrystalZBY/tree/main/Final%20Project/Mood%20Tracker)
    2.free journaling in JSON
    3. audio in JSON
2. doodle canvas: [PencilKit](https://developer.apple.com/documentation/pencilkit)
3. real-time monitoring heartbeat: [HealthKit](https://developer.apple.com/documentation/HealthKit)
    1. simple app on Watch: “Hello, world”
    2. firebase
    * [Exploring New Data Representations in HealthKit](https://developer.apple.com/videos/play/wwdc2019/218/)
    * [HeartDog](https://developer.apple.com/documentation/healthkit/reading-and-writing-healthkit-series-data): Reading and Writing HealthKit Series Data
3. heartbeat: animation (if I have time)
4. drawing collaboration: inspiration from [Collaborative Drawing App](https://www.youtube.com/watch?v=Y9Zf1rR4UB8)

## Resources
### Doodle Canvas: [PencilKit](https://developer.apple.com/documentation/pencilkit)
* [Drawing with PencilKit](https://developer.apple.com/documentation/PencilKit/drawing-with-pencilkit): sample code
* [Drawing App:](https://www.youtube.com/watch?v=P0OdY9MVu_g): can only adjust thickness and limited color
* [Collaborative Drawing App](https://www.youtube.com/watch?v=Y9Zf1rR4UB8): very fun!! no source code, only tutorial --> shared vulnerability

### Heartbeat tracker: [HealthKit](https://developer.apple.com/documentation/HealthKit)
* [Exploring New Data Representations in HealthKit](https://developer.apple.com/videos/play/wwdc2019/218/)
* [HeartDog](https://developer.apple.com/documentation/healthkit/reading-and-writing-healthkit-series-data): Reading and Writing HealthKit Series Data
* [Near Real-time Heart rate reading and writing project from apple watch](https://stackoverflow.com/questions/35039742/ios-get-heart-rate-from-apple-watch-in-near-real-time)

## Ideas
* How to take care of plant: scan plant & document, notification of watering, weather a specific part of room has suitable lighting
    + Existing apps: [PictureThis](https://www.picturethisai.com/), [Plant Identifier](https://identify.plantnet.org/)
* Art therapy: select draw how I feel/day
    + Select mood of the day --> Take picture of surrounding with corresponding mood color filter 
    + I like this idea the most right now
    + Existing apps:
* Astrology: click and see which star in which house & position means what
* Bakery app (maybe??): helping a friend to build a menu app for his bakery; current website: https://www.breadeuphoria.org/

# Weekly
### Wk 08: Starting Final Project
* [wk08](https://github.com/CrystalZBY/MoLab-202509-CrystalZBY/tree/main/Wk08/wk08)
* Working on storing a mood selection app that can store data to JSON. Mood selection will be the first part of the final project. App works successfully. Still confused about using JSON.

### Wk 07
* [wk07](https://github.com/CrystalZBY/MoLab-202509-CrystalZBY/tree/main/Wk07/wk07-hw2)
* [wk07-JSON attempt](https://github.com/CrystalZBY/MoLab-202509-CrystalZBY/tree/main/Wk07/Wk07-hw)
* Tried connecting to the camera on the phone. 
* Also tried understanding JSON, but planned too big again. 

### Wk 06
* [wk06_Good Fortune](https://github.com/CrystalZBY/MoLab-202509-CrystalZBY/tree/main/Wk06/Wk06-hw)
* Caught up with Wk05 homework on storing data. Figured out playing audio which I had trouble with last week.
* Start with ContentView. Click on the wooden fish to get +1 for good fortune. Click on "clear good fortune" to clear the score. Each click will triger the wooden fish sound. 

### Wk 05
* [wk04_white noise player](https://github.com/CrystalZBY/MoLab-202509-CrystalZBY/tree/main/Wk04/Wk04-hw)
* Worked on my audio app. Tried to create a two page app. The content view page has options of "forest" or "camping" environment. When clicking on the image/text, it will navigate to the next page where shows the four white noises in each environment. 
* **Problems** My second page kept showing "Preview Crashed" in XCode, but there were no errors shown. I thought it might be the problem with my audio files. But nothing changed even if I have fixed the issue. 
* **Questions** I am still not sure how to add the README file...

### Wk 04

### Wk 03
* [wk03_attempt hw & notes](https://github.com/CrystalZBY/MoLab-202509-CrystalZBY/tree/main/Wk%2003/Wk%2003%20-%20day6-notes.playground)
* 4~ hours on 100 Days of SwiftUI day 4-7
* Following the 100 Days was slow... I was taking notes because I would forget the differences between similar things.
* Finished Week 2 homework and followed up on the missing class. Figured out my apple account issues... 
* I tried to create a SwiftUI app, but the project showed an error "Failed to build the scheme." with 11 other errors... That was before I could start doing anything... Had so much trouble with the SwiftUI project. Github is not pushing the local project. Tried to write something in the project, but the canvas can't show anything because of the errors. Not sure what I did while creating the new Swift project, but it seems like it messed up with Github and Swift a lot... REALLY NEED HELP WITH THIS!!
* Final Project research: some apps I like that I would like to make something similar
    + Wooden Fish https://apps.apple.com/us/app/wooden-fish/id1522144157

### Wk 02
* [wk02_hw](https://github.com/CrystalZBY/MoLab-202509-CrystalZBY/tree/main/Wk%2002/Week%2002%20hw.playground)

### Wk 01
* [week01_text art](https://github.com/CrystalZBY/MoLab-202509-CrystalZBY/tree/main/Week%201/W1-HW.playground)
* 3~ hours on 100 Days of SwiftUI day 1-3

[repo](https://github.com/CrystalZBY/MoLab-202509-CrystalZBY)

