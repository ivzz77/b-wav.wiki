## current implementation (magical)
* bullets are divided into the sprite and their position and angle
* bullet positions are determined through the Piecewise system, which allows the trajectory of bullets to be rolled back given any arbitrary time
* the Piecewise system is more functional styled, you compose bullet trajectories by combining functions (we'll soon have a class of utility functions that just solely return back function compositions to mess around with)
* hitboxes are just considered by reusing the piecewise system for determining size and if its active
* under this system, no inheritance exists. everything is just a function composition : )

## considerations
* we originally considered an actual command system for this, but it could not fully capture the same functionality without extending the rest of the subsystem
    * think of making a bullet pattern that circles around, setting velocities and such would not work easily without extending the core functionality
    * however, evaluate would look roughly the same as the piecewise function system, just more limited

## todos
* fixed point math

## fields & class heirarchy
should `extend`  generic 2d obj for our own fixed point physics engine \
-> contains position, velocity, sprite

abstract bullet class should contain \
acceleration, \
angle, \
angular acceleration, \
hitbox (can be empty) \
color?, & similarly, owner (potentially?) \
power level (important feature!! but can be ignored for special things?) \

& an additional generic \
properties/components map (list of kv pairs) \
for any additional properties a bullet might have? \
- perhaps use this only as a temporary solution to see what properties we will need \


a bullet is not defined by the presence of a hitbox or power level sensitivity,
but rather all (or most) of these fields attached to the same object
-> a summon (no rotation) should probably be its own class, even if it might have a hitbox




