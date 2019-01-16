# tinkerboard image tboard_20180115.zip

## Download

   put link here.

## Release Notes

   1. This is a full tinkerboard image.
   2. It is based on the latest tinkerboard debian image 2.0.8 from 10/2018
   3. This should work with a 5.5” 1440x2560 lcd in landscape mode.
   4. It has an updated /opt/cprint/PrinterExec
      * Script suspend/resume work.
      * Pipe client interface improvements.

## Installation

   1. Burn a new image to a micro sd card, install it, and reboot.
   2. Edit /home/linaro/.xsessionrc
      * uncomment the lines for the 1440x2560 lcd
      * save
      * reboot
   3. The lcd should now show the debian desktop in 2560x1440 landscape mode. You might have to adjust the xrandr rotate command in .xsessionrc. I got this working on a 5.5” lcd where I don’t know which way is up or which way is right. Here are the possible rotate commands.

``` markdown
   xrandr --output HDMI-1 --rotate left
   xrandr --output HDMI-1 --rotate right
   xrandr --output HDMI-1 --rotate normal 
   xrandr --output HDMI-1 --rotate inverted
```
   4. Change the hostname from tboard_2 to something new
      * sudo nano /etc/hostname
      * sudo nano /etc/hosts
      * reboot


      
## Run PrinterExec
   1. Run the main program at /opt/cprint/bin/PrinterExec
      * cd /opt/cprint
      * ./go.sh
   2. Enter the following commands to run Test2560.zip to test the lcd. Test2560.zip is a test zip file that uses 2560x1440 checkerboard png files.
      * dirz
      * runz #1


