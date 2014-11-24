Alright so here is a master list of everything that is left for the core game from a programming standpoint. Hopefully we can work on music/visuals/cool stuff after we get this done.
### TODO:
* <strike>Program player attacks. If someone hits a button while by a guard and is not seen, it kills the guard and leaves a body on the ground. (We need a body class)</strike>
* Body class, make the dead bodies moveable. There are a couple ways to do that:
    1. Hold a button that moves the body with the player while it remains on the ground 
    2. Lets the person pick up the body and drop it somewhere with the use of the button. While he's holding the body make him slower/alter the image. 
* Guard response to bodies/players(need triangle collision detection first). If he sees a body, go to investigate it. If he sees a player, alarm all guards and path to player. Implementation should be easy after collision detection id done
* We need the person to steal something decide on the "key" thing brandon was talking about.
* Level switching/winning the game/losing the game.
* Sound(hopefully). Ambient sound as well as alarm sound/attack sound/lose sound/menu music/etc.
* Doors. They shouldn't interrupt my raytracing/pathfinding so long as they are coded as walls that are moveable. (Maybe could use inheritance? I will look into doors after we get a playable model)
* Flashlights. Doable but I can't find a way to render gradients that doesn't eat up cpu usage. I'll have to look into it.
* <strike>Pathfinding performance. Essentially what we can do is make a less efficient algorithm by limiting the time it can run. The result will be a non-optimal path, but the path finding should work near flawlessly and the performance won't suffer. I think a non-perfect path is worth it for the performance. (I can't find a way to make the algorithm more efficient in itself).</strike>
* Make pathfinding iterable, so that the path will be created over the course of a second or so. This way the game isnt instantly over when a guard sees you, and it makes pathfinding viable.
* Add more features here if you'd like

### BUGS
* Raytracing isn't perfect, need to work on intersection at corners/ casting past corners.
* Add anything you think seems off here.