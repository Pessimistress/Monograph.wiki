A **state** is a flag on an object that is either on or off. An object may have one or more states.  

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

A DOM object's states are determined by the class names it carries. If an object has some class, it gets the state of the same name, and all its descendants get the state as well. 

Consider the following DOM tree:

```
    <div id="AA" data-name="my-button" class="button active">
        <div id="AB" data-name="text"></div>
        <div id="AC" data-name="background"></div>
    </div>
```

Because *my-button* has the class *active*, all three objects *my-button*, *text* and *background* have the *active* state .

After manually adding or removing a class name using JavaScript, `proto.update()` must be called to re-render the scene.


### States and Rendering

An object's [keyframes](https://github.com/Pessimistress/Monograph/wiki/Prototype-Data-Structure#keyframe) can be defined for the same artboard for its different states. A keyframe with a state will not be applied to an object without that state. When an artboard is being rendered, the engine picks the best keyframe to match its current states.

Suppose the object *my-button* has the following keyframes:

- `Scenario-A 0` black background, gray text
- `Scenario-A 0:focus` blue background, white text
- `Scenario-A 0:disabled` no background, 50% opacity  

When it is not focused, the first keyframe is applied. When it gets focus, the second keyframe is applied. When it is being pressed, it has both the *focus* and *press* state, but no keyframe is defined for both states, so the second keyframe is applied.

If a fourth keyframe is added to *my-button*:

- `Scenario-A 0:press` dark blue background, white text

When *my-button* is being pressed, both the second and fourth keyframes has one match, but *press* as a state overrides *focus*, so the fourth keyframe is applied. 

You can view or change the priorities of states with `proto.option("states")`. For more details, see [options](https://github.com/Pessimistress/Monograph/wiki/JavaScript-API#options).
