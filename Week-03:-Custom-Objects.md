As specified in class and in the announcement, the homework for this week is to create a custom collider class that interfaces with my example code. On Monday we'll be putting everything together to see what happens. Post your code in your github so I can grab your collider object.

### Starting Code with Example Collider

We'll take this space to go through the code with the collider example, found here: [https://github.com/whoisbma/Code_2_SP18/tree/master/week-03/w3_02_pong_with_collider](https://github.com/whoisbma/Code_2_SP18/tree/master/week-03/w3_02_pong_with_collider)

First note in index.html, there are some new libraries being used, and I've also changed their location from previously:

```
    <script src="../p5.min.js"></script>
    <script src="../p5.dom.min.js"></script>
    <script src="../p5.sound.min.js"></script>
    <script src="sketch.js"></script>
```

Next we'll look at some of the functions in sketch.js.

In setup() - note that there's two functions to load sound effects (with some syntax that might be a little unfamiliar).

```
  paddleBounceSFX = loadSound('assets/ballCollide.mp3', function() { console.log("loaded"); });
  hitColliderSFX = loadSound('assets/hitCollider.mp3', function() { console.log("loaded"); });
```

Ordinarily you would put these loadSound functions in preload() but we'll go into that later. Also note that in setup the ball, paddle, and collider objects are created. The collider object is the one that you'll be replacing.

In the draw() loop, we can see we draw the game scene, call functions to update the ball, paddles, and collider, as well as calling checkCollisionWithBall. This function has two arguments, the ball that we're checking and the other object, whether its a paddle or collider.

```
function draw() {
  background(0);
  drawField();

  p1.move(p1Up, p1Down);
  p2.move(p2Up, p2Down);

  ball.update();
  p1.update();
  p2.update();
  collider.update();

  p1.display();
  p2.display();
  collider.display();
  ball.display(); 

  checkCollisionWithBall(ball, p1);
  checkCollisionWithBall(ball, p2);
  checkCollisionWithBall(ball, collider);
}
```

In the final version of this where we'll check the ball against all possible colliders made by you and your classmates, we'll have a loop replacing that last line that looks something like this:

```
for (var i = 0; i < allColliders.Length; i++) {
  checkCollisionWithBall(ball, allColliders[i]);
}
```

Next, drawField() draws all the non-playable elements of the scene. After that, checkCollisionWithBall() is defined. It calls the collided() function of both the ball and the thing that it collided with, whether its a paddle or one of the colliders that you'll be writing.

```
function checkCollisionWithBall(ball, other) {
  if (ball.pos.x + ball.width/2 > other.pos.x && 
      ball.pos.x + ball.width/2 < other.pos.x + other.width && 
      ball.pos.y + ball.height/2 > other.pos.y &&
      ball.pos.y + ball.height/2 < other.pos.y + other.height) {
    ball.collided(other);
    other.collided(ball);
  }
}
```

Note in the Ball class that a few things have been changed, but the behavior is basically the same. The ball class has ownership over updating the score by checking its position against the left and right sides of the scene and also an empty collided() function. This means that the ball doesn't change either its behavior or the behavior of the thing it collided against. 

This is different than the paddle - its collided() function is more extensive.

```
this.collided = function(other) {
    var diff = (other.pos.y + other.height/2) - this.pos.y;
    if (this.num === 0) {
      angle = map(diff, 0, this.height, -PI/3, PI/3);
    }
    if (this.num === 1) {
      angle = map(diff, this.height, 0, 4*PI/6, 8*PI/6);
    }
    other.speed += 1;
    other.vel.x = cos(angle) * other.speed;
    other.vel.y = sin(angle) * other.speed;
    paddleBounceSFX.play();
  }
```

It sets the new angle and velocity vector of the ball based on calculating the ball's distance from the center of the paddle, increases the speed of the ball, and also plays the bouncing sound effect.

Finally let's look at the Collider object that you'll be replacing. It has a number of fields - pos for position, speed, angle, vel, width, and height. It also has an update(), display(), and collided() functions.

The update() function of my example collider makes it oscillate up and down on the y axis.

```
  this.update = function() {
    this.angle = (this.angle + 0.05) % TWO_PI;
    this.vel.y = sin(this.angle) * this.speed;
    this.pos.add(this.vel);
  }
```

The display() function oscillates a color change and draws a rectangle.

```
  this.display = function() {
    fill(color(map(sin(this.angle), -1, 1, 0, 255), map(cos(this.angle), -1, 1, 0, 255), 1));
    rect(this.pos.x, this.pos.y, this.width, this.height);
  }
```

Finally, the collided() function does a number of things:

It checks the speed of the object that touched it and reduces the speed if it isn't too low.

```
    if (other.speed > 1) {
      other.speed -= 0.5;
    }
```

It sets the other's angle to a random direction and recalculates velocity:

```
    other.angle = random(TWO_PI);
    other.vel.x = cos(other.angle) * other.speed;
    other.vel.y = sin(other.angle) * other.speed;
```

It reduces its own size:

```
    if (this.height > 0) {
      this.pos.y += 20;
      this.height -= 40;      
    } else {
      this.height = 0;
    }
```

And finally plays a different collision sound effect:

```
    if (!hitColliderSFX.isPlaying()) {
      hitColliderSFX.play();
    }
```

This should generally give you an idea of what sort of thing is possible and what to aim for. Try to create a collider that meaningfully impacts the gameplay somehow without interfering with the overall playability of the game.