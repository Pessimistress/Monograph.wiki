Monograph is *not* intended to be used with hand-written web pages. A generated prototype is expected to have similar structures as the samples in this page.

### HTML

```
<html>
	<head>
		<!-- Monograph style sheet -->
		<link rel="stylesheet" type="text/css" href="monograph.css">
	</head>
	<body>
		<!-- prototype layout -->
		<div data-name="root">
		    <div>
		        <div id="A" class="button" data-name="my-button"></div>
		        <div id="B"></div>
		    </div>
		    <iframe id="C" data-name="my-nested-prototype" data-src="some-other-prototype.html"></iframe>
		</div>

		<!-- prototype data, see JSON section in this wiki page -->
		<script type="text/javascript">
		    var proto_data = {
		        // JSON
		    }
                </script>

		<!-- Monograph js library -->
		<script type="text/javascript" src="monograph.min.js"></script>

		<!-- extensions if any -->
		<script type="text/javascript" src="my_extension.js"></script>

		<script type="text/javascript">
		    proto.init();  // initiate the prototype
		</script>
	</body>
</html>
```

The following DOM attributes are expected: 
- `id` unique identifier. Required for objects that need to be managed by Monograph.
- `data-name` the human readable name of an object. This name is used by user-defined actions. Multiple ids can share the same name.
- `data-src` (iFrame) url of a nested prototype.
- `data-clip-path` set if the object is used as a clip mask.
- `class`  
    + `button` this object can get focus and receive input events.


### JSON

```
{
    "artboards": {
        "Scenario-A 0": {
            "width": 1920,
            "height": 1080
        },
        "Scenario-B 0": {
            "width": 1920,
            "height": 1080
        }
    },
    "states": [
        "focus",
        "disabled"
    ],
    "settings": {
        "input_keyboard": true,
        "input_mouse": true,
        "transition_duration": 300,
        "easing_func": "cubic",
        "easing_mode": "out"
    },
    "styles": {
        "textStyle-0": {
            "font-family": "Segoe UI",
            "font-size": "42px",
            "color": "rgb(252,6,76)",
            "font-weight": 400
        },
        "shapeStyle-0": {
            "background": "#ffc080",
            "border-style": "solid",
            "border-color": "#000000",
            "border-width": "1px" 
        }
    },
    "keyframes": {
        "root A": {
            "Scenario-A 0": {
                "_base": "shapeStyle-0",
                "_opt": {
                    "default": true
                },
                "_rect": [100, 200, 300, 500],
                "opacity": 0.5
            },
            "Scenario-A 0:focus": {
                "_act": {
                    "MLB": "goto Scenario-B",
                },
                "_base": "shapeStyle-0",
                "_rect": [100, 200, 300, 500],
                "opacity": 1
            }
        },
        "root B": {
            "Scenario-A 0": {
                "_rect": [120, 340, 180, 360],
                "_content": [
                    {
                        "_base": "textStyle-0",
                        "text": "Click me"
                    }
                ]
            }
        }
    }
}
```

Expected keys:
- `artboards: dictionary`     
    + key: the name of the [artboard](https://github.com/Pessimistress/Monograph/wiki/Artboards). 
    + value: object that contains width and height of the artboard.
- `states: array[strings]`  
    [state names](https://github.com/Pessimistress/Monograph/wiki/States) to be used for [rendering](https://github.com/Pessimistress/Monograph/wiki/Rendering).
- `settings: dictionary`   
    default settings for the prototype.
    + `input_controller: bool` listen to controller input.
    + `input_keyboard: bool` listen to keyboard input.
    + `input_mouse: bool` listen to mouse input.
    + `input_touch: bool` listen to touch input.
    + `auto_scale: bool` scale artboards to fit in window.
    + `transition_duration: integer` in milliseconds.
    + `easing_func: string` easing function.
    + `easing_mode: string` easing mode.
- `styles: dictionary`   
    reusable css styles
- `keyframes: dictionary`   
    + key: object identifier in the format *parent_id object_id*
    + value: dictionary of name-keyframe pairs. See [keyframe](#keyframe).

##### Keyframe

A keyframe is the look of an object that applies to a specific [artboard](https://github.com/Pessimistress/Monograph/wiki/Artboards) and set of [states](https://github.com/Pessimistress/Monograph/wiki/States).

The name of a keyframe is a string in the format *artboard_name[:state_name_1][:state_name_2]...*.

The value of a keyframe is a dictionary of CSS styles, plus some special properties:  
- `_base: string` name of the reusable style to inherit from
- `_opt: dictionary` (button) options:
    + `default: bool` this button is the default focus
    + `pivot: string` this button is a [pivot](https://github.com/Pessimistress/Monograph/wiki/Directional-Navigation#pivot)
- `_act: dictionary` [trigger](https://github.com/Pessimistress/Monograph/wiki/Triggers)-[action](https://github.com/Pessimistress/Monograph/wiki/Actions) pairs.
- `_rect: array[left, top, right, bottom]` bounds of this object, measured from the top left corner of its parent. 
- `_content: array[paragraphs]`: (div) formatted text. Each paragraph can be individually styled, with `text` being the content. 

