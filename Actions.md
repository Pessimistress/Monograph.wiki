Actions are executable text commands. 

### Syntax 

An action starts with a command, followed by zero or more arguments, separated by space.  
Use double quotes(") around an argument that contains space.  
Multiple actions can be stacked, separated by commas. e.g. `focus FirstBtn, set DoNotDisturb on`

### Built-In Actions

- `goto scene_name`  
    switch to a different scene and set focus to the default button on the new scene.
- `goto scene_name focus object_path`   
    switch to a different scene and set focus to the [specified object](#object-path).
- `set [object_path] state_name`  
    `unset [object_path] state_name`   
    `toggle [object_path] state_name`   
    turn a state on and off on the [target object](#object-path). Targets self if object path is not offered.
- `focus object_path`  
    set focus to the [specified object](#object-path). The object may be either a button or an iFrame.
- `tell object_path action`  
    pass a command to the [target object]](#object-path). For example, `tell Menu goto option-B`
- `back`  
    go back
- `do trigger_name`  
    invoke another trigger. For example, the user may define a catch-all handler on the root that maps all A button press to ENTER.
- `move U`  
    `move D`  
    `move L`  
    `move R`  
    move focus once in the specified direction.
- `enable [object_path]`  
    `disable [object_path]`  
    `toggle-enable [object_path]`  
    enable or disable buttons in part of the prototype. All buttons contained in the [target object](#object-path) is affected. Targets self if object path is not offered.
- `wait time action`  
    take an action after specified delay time. Time is in milliseconds.

##### Object Path

- If referencing an object in the same prototype, use the [name](Prototype-Data-Structure#html) of the object. For example `focus FirstBtn`
- If referencing an object in an embedded prototype, use *iframe_name/object_name*. For example `focus Menu/FirstBtn`
- Reference the parent of the current prototype using a period(.). For example `focus ./FirstBtn`
- Paths can be chained, for example `focus ././Menu/New/FirstBtn`


### Execution

Actions are interpreted at execution time. If there are multiple actions in a string, their callback functions are called in order. However, render, timer and all cross-prototype operations are asynchronized, so one action should not be expected to complete before another.

### Custom Actions

New actions can be added using `proto.define`. [Details](JavaScript-API#methods)