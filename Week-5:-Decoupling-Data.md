### Example Code

* "Paint" program from class -  [https://github.com/whoisbma/Code_2_SP18/tree/master/week-05/w5_01_paint_data](https://github.com/whoisbma/Code_2_SP18/tree/master/week-05/w5_01_paint_data)
* Starter scene data program - [https://github.com/whoisbma/Code_2_SP18/tree/master/week-05/w5_02_choose_adventure_data](https://github.com/whoisbma/Code_2_SP18/tree/master/week-05/w5_02_choose_adventure_data)  

The examples are running on my github.io page - 

* [http://whoisbma.github.io/Code_2_SP18/week-05/w5_01_paint_data/](http://whoisbma.github.io/Code_2_SP18/week-05/w5_01_paint_data/) 
* [http://whoisbma.github.io/Code_2_SP18/week-05/w5_02_choose_adventure_data/](http://whoisbma.github.io/Code_2_SP18/week-05/w5_02_choose_adventure_data/)
 
### Homework

1. Take the paint program we made in class. Expand on it so that the PaintMark object has two additional kinds of data. It could be a variable that represents a different kind of shape, color differentiation, or a value that represents some kind of behavior (it might be useful here for you to disregard the notion of a "paint program" and be creative with what a PaintMark object could represent outside of that metaphor). Make sure that the new data gets saved in your json, and is loaded back into the paintmark object array correctly.
2. Check out the other example, under "Starter scene data program" / "choose adventure data". First, build on the given example to include an additional kind of data for every scene. This should be meaningful to how you handle your scene, see below:
3. Next, change the draw behavior of the scene object to graphically represent some aspect of that new data. It could be a number corresponding to a facial expression of a character. It could be a position of an image, or a dynamic effect.
4. Finally you should manually rewrite the scenes in the json file to actually communicate a branching 'story'. This should tie together all three components - the new data, the new draw behavior, and your written scenes. This doesn't have to be coherent as a story per se but your data model, the scene data itself, and the draw behavior should make sense together somehow.
5. Post your final programs on your github.io page, and write their URLs as well as the github repo in the canvas submission field. Remember to ask for help on the discussion board.

### Reading / Watching

* [https://www.digitalocean.com/community/tutorials/an-introduction-to-json](https://www.digitalocean.com/community/tutorials/an-introduction-to-json) 

* [https://www.youtube.com/watch?v=_NFkzw6oFtQ](https://www.youtube.com/watch?v=_NFkzw6oFtQ) 
 
* [http://eloquentjavascript.net/01_values.html](http://eloquentjavascript.net/01_values.html) (basic javascript review, outside of the bounds of p5)

* [http://eloquentjavascript.net/02_program_structure.html](http://eloquentjavascript.net/02_program_structure.html)

### Scene Data / Choose Your Own Adventure Sample Code Overview

First notice the "scenes.json" file in the directory. Look at it closely. It's comprised of an array with 5 objects in it, that follow the data model of:

```
{
  sceneText: 'text explaining the scene to the user',
  options: [] // an array containing the text of all the possible options
  nextScenes: [] // an array of numbers that corresponds to the array of options and point to another scene
}
```

The program creates a variable to store the scene data that gets loaded in the preload() function, `sceneData`, a number to represent the current scene, and an array that will contain a collection of Scene objects, `scenes`.

Notice that the Scene object is differentiated from the raw JSON scene object by containing a display function. It also has constructor arguments to fill the values from the JSON object. When `CreateScenesFromData()` is called, it loops through all the JSON data and creates corresponding `Scene` objects, which get added to the `scenes` array:

```
function CreateScenesFromData(data) {
  for (var i = 0; i < data.length; i++) {
    scenes.push(new Scene(data[i].sceneText, data[i].options, data[i].nextScenes));
  }
}
```

The `draw` loop displays the Scene object contained at the array index corresponding to `currentScene` by calling its `display()` function. 

Finally, the `keyPressed()` function looks for numbers being pressed on the keyboard. If the number pressed corresponds to a current scene option, the current scene is changed to its `nextScenes` target.