## player movement
* we'll specify that the timestamps can be variable, each snapshot basically turns into an interval of what inputs were held or not (basically subticking the movement...)
* movement speed: 1x multiplier by default, 0.2x focusing, 0.4x attacking
* could probably make a dash for funsies too

## collision stuff
* please use the Math.do_capsules_collide(p_character, p_character', p_b, p_b') for checking
* also, networking side: try finding a clean way to possibly get a good interval prediction as much as possible
