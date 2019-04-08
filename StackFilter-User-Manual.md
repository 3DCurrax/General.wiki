# StackFilter

The StackFilter program runs on the Tinker Board and is used to smooth print jobs.

   1. StackFilter runs similar to PrinterExec.
   2. It reads a print job file, for example something.zip
   3. It writes to a new print job file, for example something_filtered.zip.
   4. It filters each .png file in the .zip file.
      
# User Manual
## Running the program

``` markdown
3. cd /opt/cprint                       -- this brings you to /opt/cprint
4. ./filter.sh                              -- this runs /opt/cprint/bin/PrinterExec
5. Enter commands
```
  
## Program User Commands
Commands are typed into the program command line and followed by pressing enter. They have a format of "cmd arg1 arg2 ..." where the arguments are separated by white space.

``` markdown
dirz           -- list zip files in the zip directory
filtz #n       -- filter with a zip file with file number from the dirz command

e              -- exit the program

```

To filter a print job on a .zip file, enter "dirz" to list the names of the zip files in the zip directory. For each file in the zip directory, this lists a file number and a file name. Enter the command "filtz n", where n is the file number from the "dirz" command. After the filtering has completed, enter "dirz" to list the new filtered zip file.

