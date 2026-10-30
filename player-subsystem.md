## player movement
* as it is currently implemented, player state is updated at the exact moment the OS recieves input
* player positions are calculated from the delta between current_time - previous_state_update_time. we can get away with this since our movement is Really simple
* movement speed: 1x multiplier by default, 0.33x focusing, 0.5x attacking
* could probably make a dash for funsies too

## for networking
* we'll specify that the timestamps can be variable, each snapshot basically turns into an interval of what inputs were held or not (basically subticking the movement...)

## collision stuff
* please use the Math.do_capsules_collide(p_character, p_character', p_b, p_b') for checking
* also, networking side: try finding a clean way to possibly get a good interval prediction as much as possible
* i might do something to what Erin Catto did and just use a world singleton to query bullet stuff in :)