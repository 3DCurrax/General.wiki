# tinkerboard cprint latest release cprint.deb

## Latest Release 2019/10/10

## Download

   https://currax-cprint.s3.amazonaws.com/cprint.deb

## Release Notes

This is the latest tinkerboard /opt/cprint release.
   * 2019/10/10 cprint can do lcd images from .snip files. See testimage.snip and /opt/cprint/image.
   * 2019/06/27 cprint has some minor changes related to json messages.
   * 2019/06/19 PrinterExec has been renamed to cprint. the send command now uses the temp snippet file.
   * 2019/06/18 PrinterExec has metadata better capabilities.
   * 2019/06/17 PrinterExec has metadata capabilities. gcode has been renamed to snippet.
   * 2019/06/11 Session test program performs metadata file and directory services. PrinterExec not changed.
   * 2019/06/10 PrinterExec will send Slice messages even if the lcd is disabled. 
   * 2019/06/09 PrinterExec has a new json message format. The Dev_Touchscreen branch "master" is consistent with it. 
   * 2019/06/03 PrinterExec has a new isoch binary message format. The Dev_Touchscreen branch "develop" is consistent with it. 
   * 2019/05/29 PrinterExec has the force sensor thread working and sending isochronous messages to the user interface prototype for a real time graph. 
   * 2019/05/22 PrinterExec has a reworked script execution logic. GCode script files are now run when zip script files are not running or suspended. 
   * 2019/05/19 PrinterExec has an improved message communications with the touch screen app. The isochronous thread sends a binary message that contains frame buffer of simulated sample times and values. Also, some of the json control messages have changed.
   * 2019/05/14 PrinterExec has better error handling for bad host names. It's also easier to set the print view host name.
   * 2019/05/12 PrinterExec processes the control commands from the Electron user interface app differently. PrinterExec sends control messages to the ip address of the sender of the first control message that it receives. This is automatic, so the ip address of the frontend doesn't have to be set in a parms file. Also, all socket code can now handle host names instead of just dot address strings.
   * 2019/05/06 PrinterExec processes more control commands from the Electron prototype app.

## Installation

   1. WARNING: this will overwrite /etc/rc.local and ProgramParms.txt.
   2. Download cprint.deb  to somewhere on the tinkerboard.
   3. Enter the following shell commands to list the files that will be installed:
      * dpkg -c cprint.deb
   3. Enter the following shell commands to install:
      * sudo dpkg -i cprint.deb

## Edit ProgramParms.txt

/opt/cprint/files/ProgramParms.txt

Edit the thread enable flags in ProgramParms.txt to reflect if you have a feynman or an lcd connected to your tinker board. The defaults are for an operational system with the feynman and lcd connected.

Edit the PrintView parms if you want to enable debug prints for the frontend/backend communications. The default is for disabled.

## Setup host names

Change the tinker board hostname so that it is unique. The default right now is tboard_2. Edit the following two files and replace tboard_2 with a new host name.

sudo nano /etc/hostname

sudo nano /etc/hosts

## Reboot

sudo reboot


