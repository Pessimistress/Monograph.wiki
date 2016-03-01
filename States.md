A **state** is a flag on an object that is either on or off.  
States affect how an object is rendered. For details, see [rendering](https://github.com/Pessimistress/Monograph/wiki/Rendering).

### Managed States

The following states are automatically set by the runtime core:  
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


### Custom States

An object's active states are the same as the class names it has (except [reserved class names](#reserved-state-names)).   
A child object inherits all the active states of its parents.  

Consider the following DOM tree:

```
    <div id="AA" data-name="my-button" class="button">
        <div id="AB" data-name="text" class="big"></div>
        <div id="AC" data-name="background"></div>
    </div>
```

The state *big* is on for the object *text*, off for objects *my-button* and *background*.  
When *my-button* gets focus, the state *focus* is on for all three objects.

After manually adding or removing an unmanaged class name using JavaScript, `proto.update()` must be called to re-render the scene.


### Reserved State Names

Do not use these names for custom states:
- `button`
- `_`