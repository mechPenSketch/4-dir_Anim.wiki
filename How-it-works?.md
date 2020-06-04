Class FourDirSheet.gd has the following variables:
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

## Bonus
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