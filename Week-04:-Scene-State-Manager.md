### Homework

* Set up a repo for Github Pages and get all your previous sketches online - Follow the instructions [here](https://pages.github.com/) and if you have issues linking your sketches and the HTML post in the class help board. (By the way, everyone is doing a great job of using it so far, keep it up.) Your github page should be structured something like [this](http://whoisbma.github.io/Code_2_SP18/) - this page displays all the p5 examples posted to the class github. Feel free to have fun with it and learn a little more about HTML and CSS. Google around and you'll find lots of resources, or again ask in the board.
* Submit modified Pong code with scene management state machine - Your code should do a few things:
  * Study the example code and explanation [here](https://github.com/whoisbma/Code_2_SP18/tree/43b318f2fa3e3db291f02ca9df5696114ca7aeb7/week-04/w4_02_scene_manager) and playable [here](http://whoisbma.github.io/Code_2_SP18/week-04/w4_02_scene_manager/) 
  * Build on top of the Pong example using all the colliders [here](https://github.com/whoisbma/Code_2_SP18/tree/43b318f2fa3e3db291f02ca9df5696114ca7aeb7/week-04/w4_01_pong_with_all_colliders) and playable [here](http://whoisbma.github.io/Code_2_SP18/week-04/w4_01_pong_with_all_colliders/) (note that currently colliders are spawned randomly by pressing the space key)
  * Fix your own collider to work with the existing scene if its not working already.
  * Use scene management state machine logic to structure a coherent group of levels in your Pong mod with a start and finish and appropriate transitions between states.
  * Each level should use its own collider (from your classmates or create different versions of your own).
  * Each level should have its own transition logic (based on score? time? or what?) Sketch out your transition logic before you get started.

### Scene Manager State Machine:

Play through and see the flow based on key presses, timers, and win/lose states: [http://whoisbma.github.io/Code_2_SP18/week-04/w4_02_scene_manager/](http://whoisbma.github.io/Code_2_SP18/week-04/w4_02_scene_manager/) 

Note first off that this state machine makes use of our Javascript approximation of an enum:

```
var sceneState = {
  INTRO: 0,
  TUTORIAL: 1,
  GAME: 2,
  WIN: 3,
  LOSE: 4
};

var currentState = sceneState.INTRO;
```

We do this by creating a standalone Javascript object (i.e. no constructor, no new()) with 5 member variables / fields - `INTRO`, `TUTORIAL`, `GAME`, `WIN`, and `LOSE`. Each one of these points to a number - 0, 1, 2, 3, 4. This way we can use these names to track our state progression which will be tied to those numbers. (Capitalizing those fields is just a common enum style thing. It doesn't mean anything special for syntax.)

We then create a variable called `currentState` and set it to the value of `sceneState.INTRO` - which means `currentState === 0`.

Note that our draw loop only has three lines of code:

```
function draw() {
  drawScene(currentState);
  checkTransition(currentState);
  keyOn = false;
}
```

`drawScene(currentState)` handles the drawing of the current scene. `checkTransition(currentState)` handles checking for the transition logic for the current state. Finally `keyOn = false` ensures that we aren't registering a key down more than once for a single key press. See the `keyPressed()` function to see where it's set to true.

Finally notice that the `drawScene()`, `checkTransition()`, and also another function `setUpScene()` all have the same basic structure: 

```
  switch (whichScene) {
    case sceneState.INTRO:
      // do something for intro state
      break;
    case sceneState.TUTORIAL:
      // do something for tutorial state
      break;
    case sceneState.GAME:
      // do something for game state
      break;
    case sceneState.WIN:
      // do something for win state
      break;
    case sceneState.LOSE:
      // do something for lose state
      break;
    default:
      break;
  }
```

All of them take the currentState as a parameter, and run a switch statement that does different things based on what that state is.  This is one way to do it, of course there are many others. Note that the third function, `setUpScene()`, is called by the transition function.

Your Pong code should do something similar to this. First break your logic down into the scenes you're aiming to have in the game. At the very least you should aim for having a start and end screen as well as at least 3 levels. Create a javascript object to hold the state values, and build your state machine around that. You might want to have functions like in the example, where one is responsible for handling all draw and update logic, and the other is polling inputs to determine if a transition should occur. But you may want to split this up in another way too. Think about what's best for the state logic that you are putting together - sketching it out on paper will help.