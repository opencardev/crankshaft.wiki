<b>Creating Custom Buttons</b>
- **General**<br>
    Custom buttons are only possible on the tile gui - not on the classic interface.

- **Creating**<br>
    The buttons are configured via a config file for each button on `/boot/crankshaft`
    The config files are named button_1, button_2, etc. - a max of 8 buttons is possible.
    You can create the config files yourselve or using the csmt.
    `crankshaft buttons 1` for example creates the config file for button 1 with a dummy config.
    Now you can edit the button for your need.

- **Syntax**<br>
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

**The Layout:**<br>
![Layout](layout.png)

**Notes:**
- Button 1 & 2 are sharing the same cell - like 3 & 4 and 5 & 6.
- If only one button per cell is defined it will use the whole cell.
- Button 7 is shared with rpi cam if enbled.
- Button 8 is shared with debug if enabled.
- If a cell is empty it will be filled with a dummy to complete the layout.
