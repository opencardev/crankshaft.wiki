I mocked up the jumpers to get seperate button controls for Vol Up, Vol Dwn, Brightness Up, Brightness Dwn and OK Google working. This is on (crankshaft-2018-04-07.img) I used the wiring diagram sent to me by htruong [Wiring Diagram](https://imgur.com/BIeJ4Qa) yet while the volume up and down seems to function I cannot get the screen brightness to react with button presses. Included are a couple pics for reference

https://imgur.com/w8CNfxT
https://imgur.com/IX1oKOI

I have a couple questions:
1.) The 3.3v line going to the breadboard in the wiring diagram doesnt appear to feed anything is it necessary?
2.) What are the purposes of the X11, Rotate and OK Google wires for?

Appreciate the assist I am looking through the files now to see if I can make heads or tails out of anything.

-Brian- (bfpa40@gmail.com)

Update #1 I have since gone into the gpio2kbd.cfg and see the Brightness Up and Brightness Down are comments out. I should have looked before I asked, However the 2 questions above i would still like to have answered. -Thanks- Brian-

Update #2 After uncommenting those to lines out it still doesnt work. Thoughts?

X11= put a jumper on this gpio pins to boot the PI in x11 mode
Rotate= put a jumper on this gpio pins to rotate the picture on your screen
Ok Google= put a momentary push button to this pins to trigger the "ok google" command (same like click on the mic icon on your touch screen)

About brightness: I THINK this works only with the oficial raspberry touchscreen.
