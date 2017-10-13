IMPORTANT: FLExTrans is a Windows tool that uses an application called FLExTools. FLExTools is part of the download for FLEXTrans. FLExTools requires **Python** which must be installed separately. Please see [these instructions](https://github.com/cdfarrow/FLExTools/wiki#Requirements) on the FLExTools Wiki.

## Installation Instructions when using the Apertium virtual machine (recommended)
_After setting up the Apertium virtual machine. Transfer rules are automatically processed. A virtual machine is required to use the Live Rule Tester Tool._  

1. Unzip the [FLExToolsWithFLExTrans.zip 1.3.10](https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FLExToolsWithFLExTrans%201.3.10.zip) file somewhere on your harddrive.
1.	If you haven't already, install [VirtualBox](https://www.virtualbox.org/).
2.	Download the [virtual hard drive zip file](https://drive.google.com/uc?export=download&id=0Bxocj7VYpFUAUDBGckNXV3FyMzQ) - 1.03 GB. 
3.	Unzip the file. There should be exactly one thing in the unzipped folder - the virtual disk file called ApertiumFLExTrans.vdi.
4.	Start VirtualBox and click "New" to create a new virtual machine.
5.	Give it a name (e.g. FLExTrans Apertium).
6.	For the OS Type, select Linux and Ubuntu (64-bit).
7.	For Memory, give it 512 MB RAM.
8.	For Hard Disk, select the "Use an existing virtual hard disk file" radio button. Pick ApertiumFLExTrans.vdi from the drop-down menu, or if it isn't there, click the folder icon with the green arrow to the right and navigate to wherever you unzipped the file to. Finish the process by clicking "Create".
9.	Set up a shared folder for the virtual machine. 
    1. Select Machine > Settings > Shared Folders from the menu. 
    2. Click the plus icon to add a new shared folder. For the folder path, navigate to where you unzipped the FLExToolsWithFLExTrans.zip file down to the FLExToolsX.X.X\FlexTools\Output folder. 
    3. The Folder Name should be set to Output. Make sure you tick the "Auto-mount" option.
10.	You can now start the new virtual machine. On first boot it should look like this.![this](https://github.com/rmlockwood/FLExTrans/raw/master/Doc/Images/ApertiumVM.png)
11.	On the desktop double-click on the icon labeled "flextrans-setup". If you are prompted for the password for apertium, use the password: apertium. _Running this script will set permissions and start a "cron" job which does the automatic processing of the transfer file._
12. Try a test translation!
    1. Restore the two sample FLEx projects, German-FLExTrans-Sample and Swedish-FLExTrans-Sample which are located in the Sample Projects folder under the FLExToolsX.X.X folder. You can restore them by double-clicking on them.
    2. Close both sample FLEx projects.
    3. Start FlexTools by double-clicking on FlexTools.vbs in the FLExToolsX.X.X folder
    4. Click on the Run All (Modify) button to run all the FLExTrans modules.
    5. The German sentence 'Ich liebe dich.' (I love you.) will get translated to the Swedish 'Jag älskar dig.'
    6. Open the Swedish-FLExTrans-Sample FLEx project and refresh the list of texts. You should see Text1 appear with the Swedish translation in it.

## Installation Instructions when using Apertium using the Windows 10 Subsystem for Linux

This will soon be the recommended installation because it does not require you to have a virtual machine installed. Unfortunately this version does not work without having the Windows 10 Creator's Edition installed and if you have the Creator's Edition installed, FLEx does not work properly. If Microsoft releases an updated Creator's Edition on October 17th as scheduled and you install it, everything should work fine. 

1. Unzip the [FLExToolsWithFLExTrans.zip](https://github.com/rmlockwood/FLExTrans/raw/master/FLExToolsWithFLExTrans.zip) file somewhere on your harddrive.
2. Install the Windows Subsystem for Linux: https://msdn.microsoft.com/en-us/commandline/wsl/install_guide)
3. Install the Apertium system in the Linux subsystem: http://wiki.apertium.org/wiki/Install_Apertium_core_using_packaging
(Follow the instructions under the heading Debian-based and use the nightly release) 
4. Install Python for use with WSL
    1. Open a Bash window (press the Windows key and "r", then type "bash" and Enter)
    2. In the Bash window, type the following:
         sudo apt-get install python
    3. Follow the prompts
5. Try a test translation!
    1. Restore the two sample FLEx projects, German-FLExTrans-Sample and Swedish-FLExTrans-Sample which are located in the Sample Projects folder under the FLExToolsX.X.X folder. You can restore them by double-clicking on them.
    2. Close both sample FLEx projects.
    3. Start FlexTools by double-clicking on FlexTools.vbs in the FLExToolsX.X.X folder
    4. Click on the Run All (Modify) button to run all the FLExTrans modules.
    5. The German sentence 'Ich liebe dich.' (I love you.) will get translated to the Swedish 'Jag älskar dig.'
    6. Open the Swedish-FLExTrans-Sample FLEx project and refresh the list of texts. You should see Text1 appear with the Swedish translation in it.

## Installation Instructions when not using the Apertium virtual machine
_Without the Apertium virtual machine, transfer rules need to be processed "manually" by posting them to a [website](uakari.ling.washington.edu/flextrans/). This requires an internet connection. This could be a preferred option if there is not enough bandwidth to download the large virtual machine file. With this option you will not be able to use the Live Rule Tester Tool which relies on the Apertium virtual machine._