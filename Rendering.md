The rendering process finds and applies the right position, size, color, opacity and other formatting to each object.

### Scenes

A scene is a record-able point in the prototype's [back stack](Back-Stack). 

When a prototype launches, it lands on the first scene defined in the prototype data. 

The current scene can be changed by `proto.goto` and `proto.back`. Navigating between scenes fires the `navigate` [event](JavaScript-API#events) and triggers a re-render. 

### Artboards

An artboard contains how everything looks in a scene. There can be multiple artboards defined for one scene, allowing for different break points and scroll positions.

During a rendering cycle, all artboards that belong to the current scene are examined. The best artboard is picked based on who contains the current focus. 

### Keyframes

A keyframe is the styling of an object that target specific artboard and [states](States). An object may have multiple keyframes for its looks in different contexts. 

During a rendering cycle, once the artboard is determined, for each object, the engine examines all its keyframes that target this artboard. The best keyframe to match its current states is picked:  
- It's a better match if more states are aligned between a given keyframe and its owner object. 
- If it's a partial match, matching some states are more important than others. The ranking of states is defined globally. You can view or change the definition with `proto.option("states")`. See [prototype options](JavaScript-API#options).
- A keyframe *with* a state can not be applied to an object *without* that state. 

Say the object *my-button* has the following keyframes:

1. `Scenario-A 0` black background, gray text
2. `Scenario-A 0:focus` blue background, white text
3. `Scenario-A 0:press` dark blue background, white text
4. `Scenario-A 0:disabled` no background, 50% opacity  

When the button does not have focus, keyframe 1 is applied.  
When it gets focus, keyframe 2 is applied.  
When it is being pressed, it has both the *focus* and *press* states, but no keyframe is defined to target this exact combination. Keyframes 2 & 4 both have one match. Now *press* as a state weighs more than *focus*, so keyframe 4 is applied.  
As long as the button is not disabled, keyframe 4 can not be applied. 

If no valid keyframe is found for an object, it gets hidden.


### Transition

If an object is previously hidden, a new keyframe is applied instantly.  
Otherwise, the object transitions smoothly from its old keyframe to the new keyframe. [Duration, easing and delay](JavaScript-API#options) can be defined for this transition using `proto.options`.
