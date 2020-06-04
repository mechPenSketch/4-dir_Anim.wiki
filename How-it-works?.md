Class FourDirSheet.gd has the following variables:
```
tool

(...)

export(SIDES) var side setget set_side
export(int) var action_frame setget set_action_frame
```
The direction an actor is facing and the action frame are stored separately.

With keywords ```tool``` and ```setget```, when the above variables are set, ```frame``` is automatically calculated under this function:
```
func calc_frame():
    frame = hframes * vframes_per_side * side + action_frame
    pass
```