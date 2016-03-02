An extension is a *.js* file.  

### Metadata

An extension may declare its purpose via metadata to get GUI support. The metadata is a JSON object, wrapped in a JavaScript comment block, preceded by `MONOGRAPH EXTENSION`:

```
/* MONOGRAPH EXTENSION 
    {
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

### JavaScript

Extensions can manipulate the document like any regular web app. They can interact with Monograph via the [Monograph API](JavaScript-API).

Extension files are loaded after the DOM tree, [JSON data](Prototype-Data-Structure#json) and the Monograph core, before the prototype is initialized.

The extension can immediately:  
- Add custom UI
- Define actions with `proto.define`
- Add event listeners with `proto.on`
- Set options with `proto.option`

Other operations must wait for the prototype to initialize:
```
    proto.on("ready.my_extension", function(evt) {
        // code
    }
```
