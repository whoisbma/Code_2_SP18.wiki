APIs/Networking Stuff:

* [HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) vs. [HTTPS](https://en.wikipedia.org/wiki/HTTPS)
* [Mixed Content](https://developer.mozilla.org/en-US/docs/Web/Security/Mixed_content) - the problem most of you were having with your API homework
* Sniffing traffic, network security, [Wireshark](https://www.wireshark.org/) - do [this](https://motherboard.vice.com/en_us/article/jpgmxp/how-to-go-from-0-to-sniffing-packets-in-10-minutes) to get started with Wireshark
* REST APIs, what, why, how? - read [this](https://www.smashingmagazine.com/2018/01/understanding-using-rest-api/) for a quick intro.
* Authentication - [API keys](https://en.wikipedia.org/wiki/Application_programming_interface_key), [OAuth](https://blog.varonis.com/introduction-to-oauth/)
* [JSONViewer for Chrome](https://chrome.google.com/webstore/detail/json-viewer/gbmdgpbipfallnflgajpaliibnhdgobh?hl=en-US) - make sure to get it or something like it installed, its critical for checking out API-served JSON data.

### Fundamental Javascript reading: 

* [Event Listeners](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/Events) - if we're using the power that the browser and JS gives us, we don't need to think in terms of draw/update loops to interact over time. This is because the browser and JS think in terms of Event Listeners. You can tell browser elements to listen for changes over time and do something in response to a change. This is something that makes the web especially powerful for standard user interfaces - think about how much work goes into coding a button from scratch in Processing. In the web, all we need to do is create a `<button>` element in the DOM, attach a mouseClicked event listener and give it a callback function to execute when the event is triggered. Be sure to read the article above.

### P5.js and the DOM:

* You guessed it, there's a great Dan Shiffman video series on the topic: [https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* Reference - [https://p5js.org/reference/#/libraries/p5.dom](https://p5js.org/reference/#/libraries/p5.dom)

### Homework

Build on your practice with APIs from last week using the P5.js DOM interface to create elements directly on the page. Try a new API and do something more than just generating image elements (especially as that's what most of you did on the Giphy assignment).

Check out the example I wrote here: [https://whoisbma.github.io/Code_2_SP18/week-09/w9_01_p5_dom/](https://whoisbma.github.io/Code_2_SP18/week-09/w9_01_p5_dom/)

Code here: [https://github.com/whoisbma/Code_2_SP18/tree/master/week-09/w9_01_p5_dom](https://github.com/whoisbma/Code_2_SP18/tree/master/week-09/w9_01_p5_dom)

Make sure you're understanding the way callbacks work in this code. Each function that takes time to complete, like requesting data from an API, has a callback. Also, anything that has an event listener has a callback. These callbacks are functions that get called whenever it gets whatever it's waiting for (for data to be received from a API, or a button to be pressed, for example) - and in them, we can process the results of the event.

```
function onGotDoggo(data) {
	imgElement.remove();
	imgElement = createImg(data.message);
}
```

This function is called when `loadJSON()` has completed. It has a `data` argument that lets us access the JSON data it received. It's assigned to the loadJSON function below, which is itself the response to another callback:

```
function onButtonPressed() {
	loadJSON('https://dog.ceo/api/breed/' + selectedDoggo + '/images/random', onGotDoggo);
}
``` 

This function is called when a button press event is triggered. Notice we're not using an argument here - but technically we could access the data of the event. This callback is assigned in line 46: `buttonElement.mousePressed(onButtonPressed);`

If you're already feeling comfortable or confident with the DOM in P5.js because you've used it before, do it with Javascript only, no P5.js, or affect both a canvas and the DOM.

Try using a different public API, like the ones found at [https://github.com/toddmotto/public-apis](https://github.com/toddmotto/public-apis)

Submit both your Github repo link and github.io page.