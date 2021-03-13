Class DirSprite in `dir_sprite.gd` has the following variables:
```
tool

(...)

export(SIDES) var side setget set_side
export(int) var action_frame setget set_action_frame
```
The direction an actor is facing and the frame specific to an action are stored separately.

With keywords ```tool``` and ```setget```, when the above variables are set, ```frame``` is automatically calculated under this function:
```
func calc_frame():
    frame = hframes * vframes_per_side * side + action_frame
    pass
```
## Sides
A character may be symmetrical, so it's unnecessary to have both left and right sides per action in the spritesheet. This script has a variable that takes this factor into account:
```
export(bool) var is_symmetrical = false
```
By setting left while ```is_symmetrical``` is true, ```side``` is instead set right while the sprite is flipped horizontally, thanks to the logic flow encoded within ```set_side(i)```:
```
if is_symmetrical:
    if side == SIDES.LEFT:
	side = SIDES.RIGHT
	set_flip_h(true)
    else:
	set_flip_h(false)
```
## Action Frame Co-ordinates
There is another variable that is a variant of ```action_frame```:
```
export(Vector2) var action_frame_coord setget set_action_frame_coord
```
This is for spritesheets with so much action frames per side, it'll be too wide to lay them in the same row.

Setting them will also calculate and update ```action_frame```:
```
func set_action_frame_coord(v2):
    var base = v2
    base.x = clamp_frame(base.x, hframes)
    base.y = clamp_frame(base.y, vframes_per_side)
    action_frame_coord = base
    set_action_frame(base.y * get_hframes() + base.x)
    pass
```