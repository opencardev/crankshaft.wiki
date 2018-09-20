Unlike Crankshaft Classic, Crankshaft NG supports custom buttons within it's tiled design.

## Creating

Buttons are made by creating a config file in the `/boot/crankshaft/` folder, one at a time, for each custom button. 

The files must follow `button_1`, `button_2` naming convention With a maximum of eight buttons available.

You can create the config files yourself or through the Crankshaft Management Tool, within a terminal:

    crankshaft buttons 1

... for example, creates a config file for button 1 with default details, allowing you to then customize the button to your specific needs.

## Syntax

Each button file must include a three values:

1. Label (the text to appear on your button)
1. Command (the command should to be executer when your button is pressed e.g. `/boot/crankshaft/custom/mycommand`)
1. Color code (the color for your button, as an RGB value - by default gray is assigned if not defined)

    As delimiter `#` is used.<br><br>
    A config should look like this:<br>
    - Including color setup:<br>
      `Label#/path/to/my/command#255,255,255#`
    - Without color setup:<br>
      `Label#/path/to/my/command##`

## The Layout

![Layout](layout.png)

- Button pairs 1 & 2, 3 & 4 and 5 & 6 each share cells
- If only one button is defined within a cell, that button will expand to fill the whole cell
- Button 7 is shared with RPi cam (if enabled)
- Button 8 is shared with debug (if enabled)
- Empty cells are filled with a dummy button to complete the layout
