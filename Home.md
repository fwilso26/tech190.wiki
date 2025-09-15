Welcome to the tech190 wiki!

I broke down everything I’ve been learning about how my Unity Flappy Bird-like game actually works. Writing it all out step by step helped me see the bigger picture and why each piece matters.

First, I finally understand sprites, physics, and colliders. Sprites are just the images (like my bird and pipes), but once I added a Rigidbody2D with gravity, the bird started falling naturally without me having to code movement every frame. Adding a Circle Collider2D made it so the bird can actually interact with objects, which feels like a real game.

I also dove deep into vectors and movement. It clicked that Vector2.up is just (0,1), meaning straight up, and multiplying that by a number like flapPower changes how strong the flap is. I liked seeing how public variables make testing so much easier since I can tweak flap power directly in the Inspector instead of rewriting code.

Another big realization was parent/child relationships in the hierarchy. Grouping objects (like pipes) under a parent makes it easy to move them together. I can see how this will keep things organized later when I add more elements.

One concept I kept coming back to is Time.deltaTime. It’s such a small thing, but it makes all movement frame-rate independent, so everything looks smooth no matter the device.

Learning about prefabs and instantiation was also a game-changer. Instead of copying pipes over and over, I just made one prefab and can now spawn it with a script at a set rate using timers. This makes my game feel alive as pipes keep coming in.

I also set up the UI for scoring. I created a text object and hooked it up to a LogicScript so the score updates every time the bird passes a pipe. I even learned how to use colliders with triggers to detect when the bird passes through. On top of that, I added a game over screen that shows when the bird collides or goes off-screen, and it can restart the game by reloading the scene.

I experimented with sound effects and particle systems to polish things up—little details like a sound when the score increases make the game feel more complete.

Finally, I tackled high scores using PlayerPrefs. It’s basically Unity’s built-in way of saving small bits of data (like integers, floats, and strings) between sessions. I made a system where the game checks if the current score is higher than the saved one, and if it is, it updates the high score in PlayerPrefs. Now I can display it on the screen, and it stays saved even if I close and reopen the game.