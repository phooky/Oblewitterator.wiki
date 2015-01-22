X and Y should always be ganged (homed at the same time and moved to the same coordinates at all times).

# GCode summary
* G1 [X _xpos_] [Y _ypos_] [Z _zpos_] [F _feedrate_] - Move to specified coordinates
* G28 [X] [Y] [Z] - Home specified axes
* G92 [X _xpos_] [Y _ypos_] [Z _zpos_] - Set current physical position as specified coordinates
* M17 - turn on all stepper motors
* M18 - turn off all stepper motors