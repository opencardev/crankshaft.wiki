## Creating Custom Buttons

### General

Custom buttons are only possible on the tile gui - not on the classic interface.

### Creating

Buttons are created by creating a config file in `/boot/crankshaft/`, one at a time, for each custom button. 

The config files must be are named `button_1`, `button_2`, etc. up to a max of 8 buttons.

You can create the config files yourself or via using the Crankshaft Management Tool - `csmt` - via a terminal:

    `crankshaft buttons 1`, for example, creates the config file for button 1 with default details.

Now you can edit the button for your need.

## Syntax

The config is a combination of 3 parts:

    - Label (Name of your button)
    - Command (the command which should be started with your button - for example `/boot/crankshaft/custom/mycommand`)
    - Color code as rgb (the color for your button - by default gray is assigned if not defined)<br>

    As delimater `#` is used.<br><br>
    A config should look like this:<br>
    - Including color setup:<br>
      `Label#/path/to/my/command#255,255,255#`
    - Without color setup:<br>
      `Label#/path/to/my/command##`

## The Layout

![Layout](layout.png)

**Notes:**
- Button 1 & 2 are sharing the same cell - like 3 & 4 and 5 & 6.
- If only one button per cell is defined it will use the whole cell.
- Button 7 is shared with rpi cam if enbled.
- Button 8 is shared with debug if enabled.
- If a cell is empty it will be filled with a dummy to complete the layout.
