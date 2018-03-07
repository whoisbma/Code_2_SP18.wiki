This week we're kicking off work on the midterm. As we'll be intersecting with spring break, you'll have a total of 3 weeks to work on it, though I imagine fixing bugs isn't how you want to spend the vacation time, so try to get it done early and treat it as if you only have the two weeks.

The goal for the midterm is to use P5.js to create an sequence or experience that demonstrates your ability in the topics we've covered in Code 2 so far. This means three areas:

1. **Object oriented programming (OOP) in P5.js**
2. **State management**
3. **Externalizing data**

The context of the program isn't as important as demonstrating your ability in these areas. Its a valid option to reuse a concept from another class or Code 1 and refactor it for P5js and include these three critical aspects of program architecture. You could just as well do something totally original. Just avoid leaning too heavily on the examples I've given and come up with an experience that needs its own data model approach.

### OOP in P5.js

**Your code should make use of classes to package important concepts in your program.** In our Pong game, we made classes out of our Paddle, Ball, and Collider concepts. We just as well could have made classes out of a "Level" object or some other construct, like "PlayingField". In the scene data exercise, we made a class out of the Scene object, which contained a display function as well as data for scene selection and the text to display.

Your classes should be carefully crafted based on the needs of your program. If you have a single player arcade type game, you might have classes for a Player object and an Enemy object. If you have a piece of generative artwork, maybe a class to contain a distinct visual element. If you're telling a story, a class to contain a character or a dialogue event. Ultimately you need to be comfortable using classes at this point so make sure you do so in the midterm.

Reviews from week 2 and 3 - [https://github.com/whoisbma/Code_2_SP18/wiki/Week-2:-P5.js](https://github.com/whoisbma/Code_2_SP18/wiki/Week-2:-P5.js) and [https://github.com/whoisbma/Code_2_SP18/wiki/Week-3:-Custom-Objects](https://github.com/whoisbma/Code_2_SP18/wiki/Week-3:-Custom-Objects)

### State Management

**Your code should have a construct that manages state in at least one way.** This could be on a global level, as per the scene example [https://github.com/whoisbma/Code_2_SP18/wiki/Week-4:-Scene-State-Manager](https://github.com/whoisbma/Code_2_SP18/wiki/Week-4:-Scene-State-Manager) or on a class level - for example, a character object that has its own state of walking, running, idle, jumping etc.  - or maybe state might communicate some kind of facial expression/emotional state - happy, sad, shocked, etc. If its for some kind of generative art, state might contain the dynamic behavior, and if its a scene-based narrative, state might contain the scene number.

State is something you all may have been using in your code before this class - but in this class, its important to conceptually separate out state into a really discrete idea apart from the rest of your code. Think about behavior changing over time in terms of state, think about what inputs affect state, think about how states transition between each other. 

Also remember that its not useful always to put EVERYTHING in a state idea. For our Pong game, moving the Paddles could be considered in terms of changing state. We could for example have a value tracking whether or not the paddle is in "moving up state" or "moving down state" or "not moving" state, and change the behavior of the paddle based on that state value. However because this affects so few aspects of the program, namely only the paddle position, and is affected by so few inputs, namely the appropriate key presses, its arguably not worth the effort to encapsulate it in terms of state.

However, a Pong level system for Pong may very well be a worthwhile candidate for using a state construct. Levels might affect all sorts of variables in our scene - how its drawn, what objects to load, what kind of behavior the paddles or ball have. Levels might have all sorts of ways to transition between states - a high score, a collision, a key press, a timer, etc.

Keep this in mind while building your state construct - **what affects my state construct? What does my state construct affect?** If its more than one or two things, its a good candidate. If you can't identify anything in your design that would need this, then I will probably push you to be a little more ambitious with your program behavior.

### Externalizing Data

**Your program should make use of external data to decouple your behavior from content.** This means that there needs to be an aspect of your program where content can be conceptually separated into data that will be loaded into your program. In the choose your own adventure example, the code separates out all the text and options for every scene into the scenes.json file. ([https://github.com/whoisbma/Code_2_SP18/wiki/Week-5:-Decoupling-Data](https://github.com/whoisbma/Code_2_SP18/wiki/Week-5:-Decoupling-Data)) In the Pong game, we could imagine an approach where we take the idea of Pong levels and move the content for each level into a separate file as well. This data might be something that dictates number of balls in the level, the number of colliders in the level, and score threshold to advance per level.

Whatever your data model is, whether its a dialogue system, the position of UI elements on your screen, a 2D level structure, etc. - it should abstract the content that you need, and move it into a json file that your program will load.

**NOTE: Most likely, it will make a lot of sense for your OOP approach, your state management, and your external data to all be working closely in concert together. For example, in the choose your own adventure example, we're using OOP to define a Scene object. Which Scene object we are displaying is dependent on our program state. And the content of each scene object is determined by our external data. This is the kind of deliberate design that I'll be looking for on the midterm.**

So, for next week: 

### WEEK 1 DELIVERABLES

Turn in via Canvas text field:

* **Concept Statement** - a short paragraph explaining what the experience of your program will be. 
Precedent Analysis - list 2 precedents that relate to your concept statement in some way and break down a data model for each. If I was aiming to make an arcade type game, I might reference Pac Man, and break down a data model that was based on levels and positions of power pellets and walls.
* **State Diagram** - see this example for my Code 1 class with a state diagram based on a web game called The Best Amendment - [https://github.com/whoisbma/Code_1_FA17/wiki/Week-11:-External-Data,-Finals-part-1](https://github.com/whoisbma/Code_1_FA17/wiki/Week-11:-External-Data,-Finals-part-1) - this is a little more complicated than we'll need for next week, but think about what contains state in your program, and how will it transition? This can be just a sketch, but needs to show that you're thinking about this.
* **Data Model example** - break down your data model and write some json to represent it - that is, what data will you be externalizing, and what will it look like? 
* **Github link** - Your repo for your midterm project code. Make sure you have something to start, whether its some simple behavior or a class for your OOP approach. 

We'll have one on ones next week to address your progress on this and set goals for the rest of the midterm.