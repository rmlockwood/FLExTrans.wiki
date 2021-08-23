## Installation Instructions

Installation Steps (FLExTrans now requires FLEx 9 or higher and 64-bit Windows is assumed):

1. Install the Windows Subsystem for Linux [following these instructions](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide). Choose version 1 (not version 2). The basic steps are:
    1. Enable the Windows Subsystem for Linux feature. This requires a restart of your system.
    2. Install a Linux Distribution (Ubuntu 20.04 LTS is recommended). This will require creating an admin user and password for Linux.
2. If you did not create an admin user and password in the above step, start your Linux Distribution app (e.g. Ubuntu) and create your user and password.
3. Run the installer (Link is missing). Follow the steps in the install wizard including:
    1. Install Python when given the option. (Remember to check the Add to Path checkbox)
    2. Install Git for Windows accepting all the default options. (This is needed for installing FLExTools which FLExTrans runs in)
    3. Install XML Mind. (This is an XML editor used to edit FLExTrans transfer rules and more)
4. Try a test translation!
    1. Restore the two sample FLEx projects, German-FLExTrans-Sample and Swedish-FLExTrans-Sample which are located in the Sample Projects folder under the FLExTools2.0 folder. You can restore them by double-clicking on them.
    2. Close both sample FLEx projects.
    3. Start FlexTools by double-clicking on FlexTools.vbs in the FLExTools2.0 folder (You will get a Security Warning box that comes up. Untick the box that says "Always ask before opening this file" and click Open.)
    4. Click Choose Project
    5. Double-click German-FLExTrans-Sample
    4. Click on the Run All (Modify) button to run all the FLExTrans modules.
    5. The German sentence 'Ich liebe dich.' (I love you.) will get translated to the Swedish 'Jag älskar dig.'
    6. Open the Swedish-FLExTrans-Sample FLEx project and refresh the list of texts. You should see Text1 appear with the Swedish translation in it.