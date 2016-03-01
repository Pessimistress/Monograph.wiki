The back stack of a prototype is automatically managed.

### Navigating Forward

When the current scene is changed, the last scene name and focus are recorded in the back stack. 

### Navigating Back

When `proto.back` is called, the current scene and focus is set to the last recorded state from the back stack.