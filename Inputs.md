### Gesture
If touch is enabled, gestures are recognized using [Hammer.js](http://hammerjs.github.io/).

### Controller


Controller events can be subscribed on the top-level window. 
- `buttondown`   
    a controller button is just pressed down, or a stick is pushed beyond 70%. This event is fired repeatedly if the button is held down, at gradually reduced intervals. 
- `buttonup`   
    a controller button is just released, or a stick is pushed less than 20%.
- `buttontap`   
    a controller button has been pressed and released quickly. A delay is added between buttonup and buttontap so that it is not fired during double tap. 
- `buttondbltap`   
    a controller button has been tapped twice quickly.

Controller event properties:

- `controller: integer` the index of the controller that performed this action
- `button: string` name of the button
    + **A** A button
    + **B** B button
    + **X** X button
    + **Y** Y button
    + **LB** Left bumper
    + **RB** Right bumper
    + **LT** Left trigger
    + **RT** Right trigger
    + **Back** Back (360) / View (X1)
    + **Start** Start (360) / Menu (X1)
    + **Lstick** Left thumb stick in
    + **Rstick** Right thumb stick in
    + **DpadUp** D-pad up
    + **DpadDown** D-pad down
    + **DpadLeft** D-pad left
    + **DpadRight** D-pad right
    + **LStickLeft** Left thumb stick left
    + **LStickRight** Left thumb stick right
    + **LStickUp** Left thumb stick up
    + **LStickDown** Left thumb stick down
    + **RStickLeft** Right thumb stick left
    + **RStickRight** Right thumb stick right
    + **RStickUp** Right thumb stick up
    + **RStickDown** Right thumb stick down
	
- `repeated: integer` tracks the number of times buttondown has been fired during one hold. Starting from 0.
- `value: float` value of an analog button. Available for thumb sticks and triggers.
- `isHandled: boolean`