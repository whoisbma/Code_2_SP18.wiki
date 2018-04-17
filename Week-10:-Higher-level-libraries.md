### Reading:
 
* http://worrydream.com/LadderOfAbstraction/ - comment on the board. Not strictly the same kind of abstraction I'm talking about below but a great read.
* https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Fetching_data
* https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Third_party_APIs

## Some review and other notes from this week:

### APIs

API stands for Application Programming Interface. When we normally talk about APIs like Giphy or Wordnik or WeatherUnderground in DT, we really mean Web APIs - that is, an API that we interface with through the internet, via the communication mechanism of the internet, HTTP requests. API in general is a pretty loose definition, and we can use it to describe any tools that a framework is giving us, though it becomes arguably a little too general. We could say: the P5.js API gives us drawing methods to work with a browser based canvas for example. Or, the Unity API lets us interact with GameObjects and other Unity-specific stuff. This is just like the NYTimes API lets us interact with the data that they are making available. 

### XMLHttpRequest

XMLHttpRequest is at the root level of what P5.js's `loadJson()` function does. From the mozilla docs:

> "Use XMLHttpRequest (XHR) objects to interact with servers. You can retrieve data from a URL without having to do a full page refresh. This enables a Web page to update just part of a page without disrupting what the user is doing."

This was a big deal when it first came out. Originally browsers were not able to send HTTP requests asynchronously - "each user action required that a complete new page be loaded from the server." Read some history here: [https://en.wikipedia.org/wiki/Ajax_(programming)](https://en.wikipedia.org/wiki/Ajax_(programming))

Obviously `loadJson()` is a much simpler wrap of XMLHttpRequest. For our purposes loadJson will suffice, but I wanted you to see it. See the above links in reading for more information on it.

### Levels of Abstraction

When abstraction is used in this context, it is taken to mean basically how far up from the physical level of the computer are you operating. Assembly language is an extremely low level of abstraction, as you can control the lower level operations of the CPU. C++ is a higher level of abstraction - it gives you direct memory access, but there are ideas like "Objects" that you can use to structure a program. Java is higher level than that, it is based on a virtual machine, and is reliant on object oriented architecture. Processing is a higher abstraction than Java - its built on top of Java but is  dedicated to giving you drawing functions to draw to a canvas that gets displayed on the screen. Each step up is built on top of lower level of abstraction technology.

For most of you, most of your experience writing code so far has been about working within the bounds of a single level of abstraction - in the context of a single programming environment like Processing, or a higher level engine like Unity. P5.js is good at creating the illusion that we're operating in an enclosed environment, like Processing, but of course its contained within a stack of technologies that make up the web and the browser. Sometimes it makes sense to operate on one level only, but more likely for projects that involve the web you will have to start getting more comfortable with operating at multiple levels of abstraction. 

By playing around with XMLHttpRequest vs. loadJson, we are playing with two slightly different levels of abstraction to achieve similar goals - one at the browser level, one slightly on top of that with a javascript library. And by adding on p5Play, we're going to work with a higher level of abstraction for drawing and behavior than just the p5js canvas. The goal is to understand what we're trying to do in terms of the different tools out there, and pick the best mix for the job.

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