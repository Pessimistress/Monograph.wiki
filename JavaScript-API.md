The runtime core creates a global object **proto**. 

### Methods

- `proto.define(action_names, callback)`  
    define a new action. 
    + `action_names: string | array[strings]`. It will override any action that are previously defined with the same name(s).
    + `callback: function(event)`. **this** points to the source DOM object. Arguments for the action are passed as `event.args`.  
    For example, the following will handle user-defined action `play VideoPlayer`:
    ```
    proto.define("play|pause", function(evt) {
        // play or pause a video
        var obj_name = evt.args[1];
        var video = document.querySelector('[data-name="' + obj_name + '"] video');
        if(video) {
            video[command]();
        }
    });
    ```

- `proto.on(event_type, handler)`  
    adds or removes a listener to an [event](#events).  
    + `event_type: string` in the format of *event_name.namespace*. The use of namespace is highly recommended to avoid being overwritten by other extensions. For details, see [d3.dispatch.on](https://github.com/mbostock/d3/wiki/Internals#dispatch)  
    + `handler: function(event)` handler of the event.  
    For example, the following will execute code after the prototype is fully loaded and rendered: 

    ```
    proto.on("ready.my_extension", function(event) {
        console.log("The prototype is ready");
    }
    ```

- `proto.trigger(source, trigger, [event_data])`   
    fires a trigger event.  
    + `source: integer | DOM object` the source object to invoke the specified trigger on. Use [relative elements](#constants) for dynamic reference.
    + `trigger: string` name of the trigger to invoke 
    + `event_data: object` data to be passed with the trigger event.  
    For example, the following will default all enter key press to take the same actions of a mouse left click: 

    ```
    proto.on("fallback.my_extension", function(event) {
        if(event.type == "ENTER") {
            proto.trigger(proto.FOCUS, "MLB", event.data);
        }
    }
    ```

- `proto.move(direction)`   
    attempt to move focus once in the specified direction.   
    + `direction: string` one of **U**(up), **D**(down), **L**(left), **R**(right), **N**(next) and **P**(previous).

- `proto.focus(target)`   
    set controller focus to the specified object.  
    + `target: DOM object` if target is a button, focus is set to the button; if target is an iFrame, focus is set to the default button inside its scope.

- `proto.goto(scene_name, [override_focus])`   
    navigate to the specified [scene](https://github.com/Pessimistress/Monograph/wiki/Rendering#scenes).  
    + `scene_name: string` name of the scene.
    + `override_focus: bool` if skipped, the focus is automatically set to the default focus on the new storyboard. If true, you may need to manage your custom focus with `proto.focus`.

- `proto.update([all], [callback])`   
    render all objects to match their state. An object's current state is determined by its class names.  
    + `all: bool` if skipped, only update the elements whose states are modified. If true, force redraw everything.  
    + `callback: function` invoked when update is complete.  
    For example, the following defines an action "turn-on (name)", which renders a specified object to its "on" state: 

    ```
    proto.define("turn-on", function(event) {
        var obj_name = event.args[1];
        var obj = document.querySelector('[data-name="' + obj_name + '"]');
        if (obj && !obj.classList.contains("on")) {
            obj.classList.add("on");
            proto.update();
        }
    });
    ```

- `proto.back()`   
    go back in the prototype's navigation stack.  

- `proto.tell(target, action, event_data)`  
    ask an object to execute an action.  
    + `target: integer | DOM object` the source object to execute the action on. Use [relative elements](#constants) for dynamic reference.
    + `action: string` an action expression to execute event_data: data to be passed to the action callback.  
    For example, the following will move focus to the next button by tab index, when the page down key is pressed: 

    ```
    window.addEventListener("keydown", function(event) {
        if(event.keyCode == 34) {
            event.preventDefault();
            event.stopPropagation();
            proto.move("N");
        }
    });
    ```


- `proto.option(key, [value])`   
    set or get rendering options. See [list of options](#options).


### Constants
- Relative elements: used for referencing dynamic target in place of a DOM object.
    + `proto.SELF` the current prototype
    + `proto.PARENT` the parent prototype, if nested
    + `proto.FOCUS` the current focus. 


### Events
- `fallback`   
    when a trigger does not get handled by the user.  
    + `event.trigger` name of the trigger.
    + `event.data` details from the trigger event.
- `ready`  
    when the prototype is fully loaded and rendered.  
    + `event.isMaster` whether the prototype is the top-level (opposed to being nested in others). 
- `focuschange`  
    when focus is changed. This event is fired before re-render.  
    + `event.oldFocus` the previous DOM object that has focus. 
    + `event.newFocus` the new DOM object that has focus.
- `navigate`  
    when the scene is changed. This event is fired before re-render.   
    + `event.oldScene` the previous scene name. 
    + `event.newScene` the new scene name.
- `update`  
    after a pass of rendering is complete.  
    + `event.elements` the elements whose states are changed.


### Options
- `duration: integer | function(element)` in milliseconds.
- `delay: integer | function(element)` in milliseconds.
- `easing: string | function(element)` format *easing_type arguments*. For more details, see [d3.ease](https://github.com/mbostock/d3/wiki/Transitions#d3_ease)
- `autoscale: bool` whether to scale the artboard to fit the window.
- `states: array[strings]` state names ranked by priority. Higher priority state will supress lower ones when user definition is ambiguous.