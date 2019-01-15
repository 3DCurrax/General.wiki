# LcdGraphics

The LcdGraphics program runs on the Tinker Board and is used to test the lcd.

   1. LcdGraphics is a command line executive program that runs under linux on the tinkerboard.
   2. It writes test patterns to the lcd.
   3. It writes test .png files to the lcd.
   4. It displays latencies.
   5. It displays the SDL2 graphics GPU and OpenGLES configuration.


      
# User Manual
## TinkerBoard Program Directory Structure
Here are the relevant directories on the tinkerboard.

``` markdown
/opt/cprint/files   -- settings files: ProgramParms.txt
/opt/cprint/bin     -- executable files: LcdGraphics
/opt/alpha/images   -- test .png files: image2560_0.png, ...
```
## Running the program
``` markdown
1. Log onto the tinkerboard via ssh     -- openssh on windows is good, putty is bad
2. cd /opt/cprint                       -- this brings you to /opt/cprint
3. ./lcd.sh                             -- this runs /opt/cprint/bin/PrinterExec
4. Enter commands
```
  
## Program User Commands
Commands are typed into the program command line and followed by pressing enter. They have a format of "cmd arg1 arg2 ..." where the arguments are separated by white space.

``` markdown
d1 #n    -- draw a .png test checkerboard file on the lcd. n=0 for Image_0.png,n=1 for Image_1.png
d2 #n    -- draw a red square on the lcd. n=0 left square, n=1 right square
d3 #n    -- draw a checkerboard pattern on the lcd. n=0 for normal, n=1 for inverted

tp 1     -- periodically draw a .png test checkerboard .png file on the lcd
tp 2     -- periodically draw a square on the lcd, alternating left,right
tp 3     -- periodically draw a checkerboard pattern on the lcd.

"o"      -- disable status console prints
"p"      -- enable status console prints

"e"      -- exit the program
```
