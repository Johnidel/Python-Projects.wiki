Tristan: Write the method in the AStar class that takes an argument points, a tuple of coordinates of form (x, y). Then remove the ones that are consecutive in slope. i.e (1,0) (2,0) (3,0) (4,0) (5, 0) becomes (1,0) (5, 0). (We can improve this later for full directional movement if we have time/resources).

Max: Write a method that takes two paremeters, one being a triangle and the other being a rectangle. Return true or false if they are intersecting.

Brandon: Graphics & levels. Levels should be a folder that contains some form of a list of coordinates for rectangles on each line. Then guards with a list of paths/ initial position with variables speed, range, and fov. It works better if rects don't overlap eachother but if they do it's okay. Each number should be a multiple of 16.  
Looks like this(you can adjust it just make sure format is uniform for all levels):

[HERE](https://gist.github.com/Johnidel/a26d941a4175066ddfe4)
Rects
Form: **Top left x | top left y | width | height**

0 352 368 32

Guards
Form: **Path points|speed range fov(angle)**

700 100,900 100,900 300,700 300|5 150 60

There should be something in the middle, maybe a line of dashes to distinguish guards and rects. 
We could also just rob sprites from the internet. Maybe steal [Hotline Miami's](http://i.imgur.com/KrgULJt.jpg) and just make them square so it works with my stupid rotation code. 

If you guys want to try to implement them so they run in the code go for it, otherwise I can take care of it.

