The Utils folder contains a small exe to allow the editing of .scp files, to pick the correct Manufacturer and Disk image type.

These settings make no difference for reading from or writing to a disk, using the Greaseweazle hardware, but may be important for various other disk utilities and emulators.

To use:

* Launch the **Edit_SCP_DiskType.exe**. It will create an XML file called Edit_SCP_DiskType.xml the first time you run it.
* This contains a list of all the Manufacturers and Disk types that the Supercard Pro format supports at this time.
* If other manufacturers or disk images get added, this xml can be manually edited if required.

* Click the button with the three dots [**...**] to the right of the 'SCP File' box.
* This will open a windows dialogue allowing you to pick an SCP file.
* Click '**Read SCP**' This will display the file ID's and version number onscreen, and fill in the drop down lists.
* Change the left drop down menu, manufacturer, to the new manufacturer first, and the right list will fill up with the correct disk types.
* Next select the correct disk type.
* Click '**Edit SCP**' to save the changes.