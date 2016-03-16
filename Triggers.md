Triggers are events that occur in a prototype. 

### Built-In Triggers

##### Controller
Source object is the current focus.  
- `A`
- `B`
- `X`
- `Y`
- `LB` left bumper
- `RB` right bumper
- `LT` left trigger
- `RT` right trigger
- `Menu` back in Xbox 360 controller
- `View` start in Xbox 360 controller
- `dblY` double-tap Y

##### Mouse
Source object is the button being acted on.  
- `MLB` left click
- `MRB` right click
- `dblMLB` left double click

##### Keyboard
Source object is the current focus.  
- `PGUP` page up
- `PGDN` page down
- `HOME` home
- `END` end
- `TAB` tab
- `STAB` shift-tab
- `BACK` backspace
- `ENTER` enter
- `ESC` escape
- `SPACE` space
- `AKey` `BKey` ... `ZKey` A-Z
- `D0` `D1` ... `D9` 0-9

##### Touch/Pen
Source object is the button being acted on.  
- `TAP` single-point tap
- `HOLD` press and hold
- `SWIPEL` swipe left
- `SWIPER` swipe right
- `SWIPEU` swipe up
- `SWIPED` swipe down
- `PAN` single-point manipulation
- `PINCH` two-point manipulation

##### Directional Navigation
Source object is the current focus.  
Fired by left stick or D-pad on a controller, and arrow keys on a keyboard.  
- `L` left
- `R` right 
- `U` up
- `D` down

##### Others
- `load` when a keyframe is rendered. This event does not propagate.

### Handling And Propagation

Triggers are handled by [actions](Actions).

The user may define actions to handle triggers with a [keyframe](Prototype-Data-Structure#json). The handlers are in effect as long as the keyframe is applied. 

When a trigger gets fired, Monograph checks for its handler on the source object. If a handler is found, the actions are executed, and the search is over; otherwise the trigger bubbles up to the parent object. If no handler is found up to the document root, it continues to bubble up to the parent prototype, starting from the containing iFrame. If no handler is found when the root prototype is reached, the `fallback` [event](JavaScript-API#events) is fired. 

By default, the following triggers have fallback handlers:
- `L` move focus left
- `R` move focus right
- `U` move focus up
- `D` move focus down
- `B` go back
- `ESC` go back

### Custom Triggers

A user can define actions for custom trigger names. The custom trigger must be fired manually by calling `proto.trigger`. 