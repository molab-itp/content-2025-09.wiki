- [repo](https://github.com/aninaninnannin/molab-2025-09-aninaninnannin)
# Weekly

week1 assignment documentation
 
day 1 documentation: I knew that the swfit code is not usally add a semicolon at the end of each line, while, I usally did that. Its like a fromat but sometimes I will forget to do it. Also, the let function means the variable cant change, which i do remember, the python and java scirpt allows you to change the let variables. New way to add " in a string: " _ to make the number easier to read does the "double-precision floating-point number" means like number 4.00, 3.24, 4.29?

day 2 documentation: \ means you can add anything you want! checkpoint1: let celsius = 37.0 let Fahrenheit = ((celsius*9)/5) + 32 print("the celsius is (celsius) and the Fahrenheit is (Fahrenheit)")

day 3 documentation: cant create a array like scores = [] right? when i try to run this code: let presidents = ["Bush", "Obama", "Trump", "Biden"] let reversedPresidents = presidents.reversed() print(reversedPresidents) the output is : ReversedCollection<Array>(_base: ["Bush", "Obama", "Trump", "Biden"]) why is that? swift can do name tag on arrays

day 4 documentation: checkpoint2: let dota2PlayerNames = ["Ame", "Maybe", "fy", "sumail", "chalice", "xNova", "xNova"] print(dota2PlayerNames.count) let dota2PlayerSet = Set(dota2PlayerNames) print(dota2PlayerSet.count)

day 5 documentaion: the < and > for strings means the letter location at alphabet case and enum are useful functions

day 6 documentation: use _ instead of i in for loops checkpoint3: for i in 1...100 { if i % 3 == 0{ print("(i) is Fizz") }else if i % 5 == 0{ print("(i) is Buzz") }else if i % 3 == 0 && i % 5 == 0{ print("(i) is FizzBuzz") }else { print(i) }

}

day 7 documentation: -> to return things that part for me is like totally unlearned before, hard

week2 assignment documentation

week3 assignment documentation

week4 assignment documentation

This project is a simple workout timer app that lets users time individual exercises with clear Start, Pause, and Reset controls on each page. I designed each workout screen to manage its own timer state so that the logic stays independent and easy to understand. The interface focuses on large buttons and minimal text so it is usable during movement and quick workouts. Through this assignment I practiced structuring SwiftUI views, managing timer updates with state, and keeping the UX clean and distraction-free.

week5 assignment documentation

This weekly schedule project is organized as an alternating structure of workout and recipe pages rather than a traditional calendar. Page 1 focuses on exercises for the day, Page 2 introduces recipes, and the pattern continues by switching between workout and meal-prep content throughout the week. The goal is to connect training and diet in one simple flow so users can follow a balanced routine without feeling overwhelmed. While building this assignment, I practiced using navigation between multiple SwiftUI pages, keeping a consistent layout across screens, and designing a clear rhythm between physical activity and nutrition.

week6 assignment documentation

The Pet Calendar app is designed to help pet owners track important care tasks such as feeding, grooming, litter cleaning, and vet visits. Users can view upcoming tasks by date and add or edit events so they do not forget key responsibilities. I used structured data models and date-based UI elements to connect each task to a specific day. This project allowed me to explore how digital tools can support daily pet care and build habits through gentle visual reminders.

week7 assignment documentation



week8 assignment documentation



week9 assignment documentation

In this assignment I built a Star Citizen ship hangar app that displays a curated list of ships with their image, name, manufacturer, role, and price. The main screen shows the collection in a scrollable list, and tapping a ship opens a detail view with more information and space for personal notes. I implemented a shared data store to manage the ship models and used SwiftUI navigation to move between list and detail screens. This project helped me practice organizing data, loading assets, and designing a themed interface inspired by a specific game universe.

week10 assignment documentation

Project Proposal – NetEase to Spotify Playlist Converter App

For this project, I propose to build an iOS app in Swift that helps users transfer their music playlists from NetEase Cloud Music to Spotify. The goal is to reduce the friction of switching platforms by automating the process of recreating playlists, instead of manually searching and adding songs one by one. In the app, the user will provide a NetEase playlist (for example via a playlist link, ID, or exported data), and the app will parse the song metadata (title, artist, album). Then, using the Spotify Web API, the app will search for the closest matching tracks on Spotify and create or update a playlist in the user’s Spotify account. The interface will focus on a simple, step-by-step flow with clear status feedback (e.g., progress, matched vs. missing songs, error messages). On the technical side, this project will let me practice working with REST APIs, OAuth authentication for Spotify, JSON parsing, asynchronous network requests, and basic data modeling in Swift. I also plan to document limitations clearly (for example, some songs may not exist on Spotify and audio files themselves are not transferred) and to ensure the app is used only with the official APIs and within platform terms of service

week11 assignment documentation

This is just a songlist demo. Having the simple function too adding songs and singer. In the future, this simple local SongList demo is intended to become a Spotify-connected playlist tool: users will be able to paste or import song lists (e.g., from Netease Cloud Music exports or plain text), have each track automatically matched to Spotify via the Web API, and then generate or update Spotify playlists in one tap, with options to review matches and handle songs that cannot be found. Also, it will having the filter feature as well.