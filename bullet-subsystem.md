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




