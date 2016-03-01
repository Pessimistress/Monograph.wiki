An extension is a regular JavaScript file.  
Extensions are included after the runtime and before the prototype is initialized.

### Metadata

An extension may declare its purpose via metadata to get GUI support. The metadata is a JSON object, wrapped in a JavaScript comment block:

```
/* MONOGRAPH EXTENSION 
    {
        // meta
    } 
*/
```

Keys:
- `name: string` namespace of the extension
- `description: string`
- `author: string`
- `target: array[low, high]` the range of compatible Monograph version number
- `triggers: array[strings]` trigger tags added by this extension
- `actions: array[strings]` action commands added by this extension

Example:
```
	/* MONOGRAPH EXTENSION
		{
			"name": "animation",
			"description": "Fine grain animation control",
			"author": "Xiaoji Chen",
			"target": [1.4, 1.42],
			"triggers": ["animate"],
			"actions": ["delay", "duration", "easing"]
		}
	*/
```