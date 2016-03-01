A **state** is a flag on an object that is either on or off. An object may have one or more states.  

### States and Rendering

Multiple keyframes can be defined for the same object on the same artboard for different sets of states. When an artboard is being rendered, the engine picks the *best* keyframe to match its current states. 


### Change An Object's States

A DOM object's states are determined by the class names it carries. If an object has some class, it gains the state, and all its descendants get the state as well. 


### Managed States

The following states are managed by the runtime core:  
- `focus` (button or iFrame) this object is the current controller/keyboard focus.
- `has-focus` this object contains the current controller/keyboard focus.
- `hover` (button) this object is hovered over by mouse.
- `press` (button) this object is being pressed down by mouse left button/enter key/A button.
- `keyboard` (document) this prototype was last interacted with using keyboard.
- `mouse` (document) this prototype was last interacted with using mouse.
- `controller` (document) this prototype was last interacted with using gamepad.
- `touch` (document) this prototype was last interacted with using touch.
- `pen` (document) this prototype was last interacted with using pen.
- `disabled` (button or iFrame) this object is disabled (cannot get focus or receive input events).
- `hidden` this object is not rendered (does not have a valid keyframe for its state).

