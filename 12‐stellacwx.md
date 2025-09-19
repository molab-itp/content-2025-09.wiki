- [repo](https://github.com/stellacwx/molab-2025-09-stellacwx)

Favorite app: Notes app

# Week01 Homework Documentation

## Part 1 — Learning Swift

I decided to use the 100 days of swift tutorials

Spent about 6 hours this week

Day 1: I think having Java experience helps with grasping how swift works, certain concepts are very similar, finished day 1 with no issues
Main concepts:
- Cannot add ints and doubles together (type safety)
- Once a variable is created, its type cannot be changed
- Swift lets us use doubles and cgfloats interchangeably 

Day 2: I was already familiar with the concepts of booleans so that part was easy but string interpolation was interesting. I was able to complete the checkpoint easily and without any issues or hints.
Main concepts:
- .toggle() interchanges true/false
- Strings can be concatenated with +
- \(variable) allows you to insert variables into string — string interpolation

Day 3: Still pretty smooth-sailing, messed up a little in the test for dictionaries, but I think I still grasped the concepts pretty quickly
Main concepts:
- [], Array<Type>(), or [Type]() to initialize array
- Dictionaries have keys and values initialized as [key : value]
- Sets will automatically remove duplicate values and won't remember the exact order used in the array
- An enum is a set of named values we can create and use in our code

Day 4: Also pretty simple, was able to complete the checkpoint without any issues and without using the hints.
Main concepts:
- Type annotations: let/var variableName: Type = _____
- Type annotations are useful when trying to force a particular type

Day 5: Switch statements and ternary operators were interesting concepts and more different from what I was familiar with, but still understandable and easy to learn.
Main concepts: 
- If statements
- Check multiple conditions with && and ||
- Switch statements can be more efficient and are exhaustive which leaves less room for errors
- Ternary conditional operator: condition ? If true : else

Day 6: Familiar with loops so these lessons were pretty quick to go through. The checkpoint was also not too hard to complete.
Main concepts:
- For-loop: for n in array { }
- Looping over fixed range of numbers: for i in 1…x { }
- When the loop variable doesn't matter, it can be replaced by an underscore
- Skip loop iterations with continue, exit loop with break

Day 7: Definitely harder than the previous days, I think being able to return multiple items from a function was a new concept, but I still got the hang of it quick enough
Main concepts:
- Functions: func functionName() { }
- Function that returns something: func functionName() -> (var: Type) 
- Tuples return multiple variables: func functionName() -> (var: Type, var: Type)
- Parameter labels: can have different functions that have the same name but with different parameter names
- Can have external and internal parameter labels


## Part 2 — Creating a playground that produces text art

Following the example in the homework assignment, I created one function that generates a random 5x5 text art using color blocks with code that made more sense to me. I also created a function that generates a sunset using the same blocks. For both, I first tried to fit everything into their respective functions, but I found making helper functions made the code shorter and easier to navigate. I created one helper function that generates a random color block, and then one helper function that generates a solid line of color. Lastly, using the same generateSolidColorLine function, I created a function that generates a rainbow whose length depends on what is passed into the function. Creating the functions was very manageable once I created the helper functions. One issue is that I don’t know if there would be a more consistent way to write the code, since the first function pulls the colors from an array of Strings while the other two just create the color as a String within the function. However, I had no issues with the code not running or any bugs. 




# Week02 Homework Documentation

## Part 1 — Learning Swift

I spent about 6 hours

Day 8: I think Day 8 wasn’t too bad, I was able to get through the lessons, quizzes, and checkpoints without issue.
Main concepts:
- Provide default values for parameters by adding = [defaultValue] after the type
- Three steps to handling an error:
    - (1) tell Swift about the possible errors that can happen 
    - (2) write a function that can flag up errors if they happen 
    - (3) call that function and handle any errors that might happen
- Use throws keyword to handle errors
- Must always have a catch block that handles every kind of error, but can create additional ones that catch specific errors

Day 9: Closures are a very new concept for me so these lessons took me longer. I think I still need to practice more to understand trailing closures and remembers all the syntax. I was able to complete the checkpoint, but it was definitely harder than previous ones.
Main concepts:
- Closure: assign a functionality directly to a constant/variable
- Closure parameters and return value are declared inside their braces followed by keyword in
- Type annotation for function that returns nothing
    - var greetCopy: () -> Void = greetUser
- Can pass functions into functions
- $0, $1, $… are shorthand for parameter arguments

Day 10: Structs were an interesting concept but much easier to understand than closures were.
Main concepts: 
- Structs help make a custom type
    - Must start with capital
- Mutating funds in structs must have mutations keyword
- Structs have two kinds of properties, stored properties and computed properties
- willSet executes right before and didSet executes right after
- oldValue and newValue are built into Swift
- Can call other methods of your struct inside your initializer, you can’t do so before assigning values to all your properties
- Memberwise initializer will be gone once custom initializers are created unless extra steps are taken to maintain it

Day 11: I think Day 11 was pretty easy as well, similar concepts as what I’ve learned in other languages which made it easier to grasp.
Main concepts:
- Use private keyword to limit access control
- Swift cannot generate memberwise initializer for private properties — must be done manually
- Cannot reference regular properties/methods from static properties/methods, but can do the other way around


## Part 2 — Image Playground

I chose to try the UI image render, following UIRender’s render fill playground. I created a 1024 x 1024 sunset using UIColor’s built-in colors. First, I laid down the base colors of the sunset, then created a function that creates a bit of blending for a smoother transition between colors. Then, I added the sun and created another function to create some of the details of the sun’s reflection on the ocean. I think this was a fun playground to try out, definitely took some time to figure out the order of what I should render first to make it easiest to code. I think it can be improved on efficiency and in the future I can try to make the sunset even more details, but I think it turned out well.