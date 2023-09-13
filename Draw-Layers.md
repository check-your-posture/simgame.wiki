Because the game is currently in 2D, when considering traversable vs non-traversable entities and how they're drawn when occupying the same space, there should be a simple hierarchy to determine what gets drawn over another entity. There should be atleast 18 draw layers (I know... wtf):

18- high overhead (traversable) ex. birds flying overhead, catapulted boulders

17- overhead (traversable) ex. door ways, bridges, etc getting displayed above an entity passing beneath it (this layer should have low opacity so that the player can see what's going on beneath)

16- special tall entity/obstruction type object (non-traversable) ex. giraffe, elephant, tall animals or big people, etc where part of them must display above water 5

15- liquid 5 (traversable) ex. a flood that reaches above a certain height (normal entity height), or a deep river, low opacity

14- normal entity/obstruction type object (non-traversable) ex. dog, person, wall, big rock, (lower part of) a cliff face, etc

13- liquid 4 (see liquid 5, above)

12- above cover (traversable) a moveable, non-obstruction type object that is on top of the low/high cover layer, ex. a bag on a low table, a shirt on a bush, a clock on a dresser

11- high cover (non-traversable) a moveable or non-moveable obstruction type object that can have things over or under it ex. a dresser, a vending machine etc, should never coexist/occupy the same space as terrain2 or low cover layer

10- terrain 2 (traversable) a non-cover type object, ex. a medium rock you can step/climb over with ease, this layer should never coexist/occupy the same space as low/high cover layer

9- low cover (traversable) a moveable, non-obstruction type object that can have things over or under it ex. a bed, a low table, a bush etc, should never coexist/occupy the same space as terrain2 or high cover layer

8- below cover (traversable) a moveable, non-obstruction type object that is below the low/high cover layer, ex a bag under a low table, a shirt in a bush, a clock under a dresser

7- liquid 3 (see liquid 5, above)

6- terrain 1 (traversable) essentially a way to add variety to the ground layer, ie. grass, gravel, wooden flooring, etc.

5- liquid 2 (see liquid 5, above)

4- ground (traversable) the foundation of all land based interactions/drawing, just ground

3- liquid 1 (traversable) used for still-water which should be lower altitude than ground, such as a lake or the ocean, low opacity

2- submarine (traversable) used in special cases where a normal entity has entered the ocean or a lake

1- ocean floor (traversable) the foundation of liquid1, in special cases where a normal entity has entered the ocean or a lake, they should display above this in the submarine layer

PS. I'll make a simple graphic later to better visually understand the layer system I'm proposing.