### Reading:
 
* http://worrydream.com/LadderOfAbstraction/ - comment on the board
* https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Fetching_data
* https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Third_party_APIs

## Some review and other notes from this week:

### APIs

API stands for Application Programming Interface. When we normally talk about APIs like Giphy or Wordnik or WeatherUnderground in DT, we really mean Web APIs - that is, an API that we interface with through the internet, via the communication mechanism of the internet, HTTP requests. API in general is a pretty loose definition, and we can use it to describe any tools that a framework is giving us, though it becomes arguably a little too general. We could say: the P5.js API gives us drawing methods to work with a browser based canvas for example. Or, the Unity API lets us interact with GameObjects and other Unity-specific stuff. This is just like the NYTimes API lets us interact with the data that they are making available. 

### XMLHttpRequest

XMLHttpRequest is at the root level of what P5.js's `loadJson()` function does. From the mozilla docs:

> "Use XMLHttpRequest (XHR) objects to interact with servers. You can retrieve data from a URL without having to do a full page refresh. This enables a Web page to update just part of a page without disrupting what the user is doing."

This was a big deal when it first came out. Originally browsers were not able to send HTTP requests asynchronously - "each user action required that a complete new page be loaded from the server." Read some history here: [https://en.wikipedia.org/wiki/Ajax_(programming)](https://en.wikipedia.org/wiki/Ajax_(programming))

Obviously `loadJson()` is a much simpler wrap of XMLHttpRequest. For our purposes loadJson will suffice, but I wanted you to see it.

Read the following for more information: 



| lower abstraction                                       |                          | higher abstraction                      |
|---------------------------------------------------------|--------------------------|-----------------------------------------|
| _more access to the base technology, maybe more flexible_ |                          | _more specific uses, maybe easier to use_ |
| XMLHttpRequest                                          | p5js's loadJson()        |                                         |
| HTML createElement                                      | p5js's createElement()   |                                         |
| HTML canvas programming                                 | p5js's drawing functions | p5Play's use of the canvas              |



p5play
P5Play is a very accessible (simple) game development library built on p5.js.
* library http://p5play.molleindustria.org/
* good guide to getting started by allison parrish https://creative-coding.decontextualize.com/making-games-with-p5-play/
* documentation http://p5play.molleindustria.org/docs/index.html

three.js
* https://threejs.org/
* https://threejs.org/examples/
* https://threejs.org/docs/index.html#manual/introduction/Creating-a-scene
* creator of three.js, webGL wizard https://mrdoob.com/ 

Misc Graphics
* GPU vs. CPU https://www.youtube.com/watch?v=-P28LKWTzrI
* book of shaders http://thebookofshaders.com/
* processing shader guide https://processing.org/tutorials/pshader/
* shadertoy (black magic) https://www.shadertoy.com/
* an old demoscene article showing some 4k demos - https://www.techradar.com/news/computing/10-of-the-coolest-demoscene-creations-715166 

homework 
* pick either p5play or three.js. 
you should only pick three.js if you've used a game library before (like love2d, pico8) or are really comfortable with p5 at this point, or are really really interested in moving into more complex graphics ASAP.
* 

final research