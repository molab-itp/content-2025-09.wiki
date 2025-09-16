Fundamentals of Swift Progress Week 1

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