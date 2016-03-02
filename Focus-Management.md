Focus management is essential to controller and keyboard navigation.

Only buttons (DOM elements with `button` class) can get focus. A prototype can have up to one button on focus at any time. 
When the focus object is changed, `focuschange` [event](JavaScript-API#events) gets fired.

### Directional Navigation

When directional navigation is requested (in the diagram below, the user navigates to the right), Monograph: 
1. Calculates the bounding boxes of all the buttons that are valid (visible and enabled).
1. From the current focus, casts a sweeping shadow in the navigating direction, till some button(s) are hit. The first button(s) hit by the shadow are valid candidates (button 1 & 2).
1. Moves focus to the top or left most candidate (button 1).

![Move focus right](../images/diagrams_generic.png)

##### Pivots

A pivot button can override some of the rules to capture focus when navigating in the specified direction(s). 

![Move focus right](../images/diagrams_pivots.png)

### Tab Navigation

Tab and shift-tab on keyboard moves focus to the next and previous button that is valid (visible and enabled). The tab order is determined by the order that they appear in the DOM tree. 


### Button Options
- `default: bool` 
    whether this button is the default focus when this artboard loads
- `pivot: string` 
    [pivot](#pivots) direction, one of **left**, **right**, **up**, **down**, **x**, **y**, **all**.