# tinkerboard cprint latest release cprint.deb

## Download

   https://currax-cprint.s3.amazonaws.com/cprint.deb

## Release Notes

   This is a the latest tinkerboard /opt/cprint release.
   * 2019/05/12 PrinterExec processes the control commands from the Electron user interface app differently. PrinterExec sends control messages to the ip address of the sender of the first control message that it receives. This is automatic, so the ip address of the frontend doesn't have to be set in a parms file. Also, all socket code can now handle host names instead of just dot address strings.
   * 2019/05/06 PrinterExec processes more control commands from the Electron prototype app.

## Installation

   1. WARNING: this will overwrite /etc/rc.local and ProgramParms.txt.
   2. Download cprint.deb  to somewhere on the tinkerboard.
   3. Enter the following shell commands:
      * sudo dpkg -i cprint.deb

## Edit ProgramParms.txt

Edit the thread enable flags in ProgramParms.txt to reflect if you have a feynman or an lcd connected to your tinker board. The defaults are for an operational system with the feynman and lcd connected.

/opt/cprint/files/ProgramParms.txt

## Setup IP addresses

Edit the IP address of the computer that the PrintView program is running on. PrinterExec sends debug print messages to the PrintView program. Add the hostname or the dot address string.

/opt/alpha/settings/PrnPrint_Settings.txt        PrintViewIP

## Setup host names

Edit the hostname so that it is unique. The default right now is tboard_2.

sudo nano /etc/hostname

## Reboot

sudo reboot


