The back stack of a prototype is automatically managed.

### Navigating Forward

When `proto.scene` is called, the current scene name and focus are recorded in the back stack, overwriting the last record if it has the same scene name. 

### Navigating Back

When `proto.back` is called, the current scene and focus is set to the last recorded state from the back stack.