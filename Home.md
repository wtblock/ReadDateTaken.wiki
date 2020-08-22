# Welcome to the ReadDateTaken wiki!
ReadDateTaken is a Windows command line program used to parse the date taken from the filename of image file(s). 

Photograph viewing applications like Microsoft Photos organize your photographs by the date the images were generated. There are several circumstances where the filename of the image contains the date taken information, but the image's Date Taken metadata is not populated.

***
## Usage
Executing ReadDateTaken without any parameters will provide some quick help on the usage of the application:

![ReadDateTaken usage information](http://www.wtblock.org/images/save/ReadDateTakenUsage.jpg)

***
## Examples
The following are examples that illustrate several scenarios.

***
### Example Without Recursion
In the following setup, there are two images without Date Taken and a folder called "Subfolder" to be processed:

![Initial setup](http://www.wtblock.org/images/save/ReadDateTakenSetup.jpg)

Here is a screen shot of a run without the recurse parameter which defaults to no recursion through sub-folders:

![First run without recursion](http://www.wtblock.org/images/save/ReadDateTakenRun1.jpg)

The first parameter of a single period (".") means to use the folder the command line is looking at.

The second parameter is the mask that explains where the date and time information is in the filename as described in the usage information shown earlier.

The lack of a third parameter means there will not be any recursion through sub-folders.

The remaining output displays each file processed and the new date generated from the filename.

Here is what the folder looks like at this point:

![Results of the first run.](http://www.wtblock.org/images/save/ReadDateTakenResult1.jpg)

The original files are not modified as illustrated by the lack of a Date Taken value.

A new folder is created called "Corrected" and this is the content of that folder:

![Contents of the corrected folder.](http://www.wtblock.org/images/save/ReadDateTakenCorrected1.jpg)

The files in the corrected folder have the Date Taken metadata set to the correct date as specified by the filename.

The "Subfolder" contents are unchanged since recursion was disabled:

![There are no changes in the sub-folder since recursion is disabled.](http://www.wtblock.org/images/save/ReadDateTakenSubFolder1.jpg)

***
### Example With Recursion
If the same command line is given with the third parameter set to "true" the "Subfolder" will also be processed:

![With recursion enabled, four files will be processed instead of two.](http://www.wtblock.org/images/save/ReadDateTakenRun2.jpg)

Unlike the first example, four files are processed instead of two. Two of the files processed are in the "Subfolder" which now contains its own "Corrected" sub-folder. Here are the contents of the "Corrected" folder inside of "Subfolder":

![Corrected images in the corrected sub-folder of the "Subfolder".](http://www.wtblock.org/images/save/ReadDateTakenSubFolder2Corrected2.jpg)

The Date Taken metadata of these files matches the date and time information encoded into the image's filename.

***
### Example with Wildcards
If the pathname in the first parameter contains wildcards there will be no recursion (unless the sub-folders actually match the wildcard) and only the files matching the wildcard definition will be processed:

![Example containing wildcards.](http://www.wtblock.org/images/save/ReadDateTakenRun3.jpg)

Only a single file is processed even though recursion is enabled. There is a file in the "Subfolder" that matches the wildcard, but the folder name itself does not.

## Conclusion
Original files are never changed and recursion must be specifically enabled. These precautions are in place to prevent a serious mistake with something as important as a person's family photographs.

***

