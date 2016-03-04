Fine grain control of transition animation on individual objects and states.

### Triggers
- `animate`  
    Invoked on during rendering, just before transition animation begins.  

### Actions
- `delay time`  
    Delay before the transition, in milliseconds.
- `duration time`  
    Duration of the transition, in milliseconds.
- `easing name [value]`  
    Timing function of the transition. Extra parameters may be supplied separated by space, e.g. `easing cubic-out` `easing poly 7`  
    See a list of easing options [here](https://github.com/mbostock/d3/wiki/Transitions#easing).

Settings are applied to the owner object and all its descendants.
