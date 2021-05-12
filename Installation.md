## Installation Instructions

Installation Steps (FLExTrans now requires FLEx 9 or higher and 64-bit Windows is assumed):

1. FLExTrans is a Windows tool that runs on a platform called FlexTools. FlexTools requires **Python for Windows** which must be installed separately. 
    1. [Download for 64-bit Windows](https://www.python.org/ftp/python/3.7.4/python-3.7.4-amd64.exe) 
    2. Double-click the file to run the install.
    3. IMPORTANT: Make sure you check _Add Python 3.7 to Path_ 
2. Install [git for Windows](https://git-scm.com/download/win) (needed for installing some library dependencies)
2. Unzip the [FLExTools20WithFLExTrans.zip](https://github.com/rmlockwood/FLExTrans/raw/master/FLExTools20WithFLExTrans.zip) file somewhere on your harddrive.
3. Install FlexTools Libraries by doing the following:
    1. Open a command prompt (DOS shell)
    2. cd to the folder where you unzipped the folder above.
    3. Type pip install -r requirements.txt or (OR python -m pip install -r requirements.txt)
    4. BELOW ARE OLD INSTRUCTIONS, DON'T USE
    1. Download the git program by going to: [github.com/git-for-windows/git](https://github.com/git-for-windows/git/releases/download/v2.24.1.windows.2/Git-2.24.1.2-64-bit.exe)
    2. Double-click to install git and use all the default settings for installation.
    3. Download the PyQt4 program from this link: [PyQt4 install program](https://sourceforge.net/projects/pyqt/files/PyQt4/PyQt-4.11.4/PyQt4-4.11.4-gpl-Py2.7-Qt4.8.7-x64.exe/download)
    4. Double-click to install PyQt4 and use all the default settings for installation.
    5. Go to the FLExToolsWithFLExTrans folder you unzipped above.
    6. Double-click on install_flextools_libs.bat
4. Install the Windows Subsystem for Linux [following these instructions](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide). The basic steps are:
    1. Enable the Windows Subsystem for Linux feature. This requires a restart of your system.
    2. Install a Linux Distribution (Ubuntu 18.04 LTS is recommended). This will require creating an admin user and password for Linux.
5. Install the Apertium system and Linux Python in the Linux subsystem: (these instructions come from [the Apertium installation page](https://wiki.apertium.org/wiki/Install_Apertium_core_using_packaging)
    1. Open a Bash window 
        1. Press the Windows key, type "bash"
        2. Don't choose Git Bash, choose bash (by itself)
    2. Type `sudo bash` and enter the Linux admin password created above.
    2. Type: `curl -sS https://apertium.projectjj.com/apt/install-release.sh | sudo bash` (you can copy this text and then right-click in the bash window to paste it)
    3. Type: `sudo apt-get -f install apertium-all-dev`
    4. Install Python for Linux for use with Windows Subsystem for Linux:
        1. In the Bash window, type the following: `sudo apt-get install python`
        2. Follow the prompts
6. Try a test translation!
    1. Restore the two sample FLEx projects, German-FLExTrans-Sample and Swedish-FLExTrans-Sample which are located in the Sample Projects folder under the FLExTools2.0 folder. You can restore them by double-clicking on them.
    2. Close both sample FLEx projects.
    3. Start FlexTools by double-clicking on FlexTools.vbs in the FLExTools2.0 folder (You will get a Security Warning box that comes up. Untick the box that says "Always ask before opening this file" and click Open.)
    4. Click Choose Project
    5. Double-click German-FLExTrans-Sample
    4. Click on the Run All (Modify) button to run all the FLExTrans modules.
    5. The German sentence 'Ich liebe dich.' (I love you.) will get translated to the Swedish 'Jag älskar dig.'
    6. Open the Swedish-FLExTrans-Sample FLEx project and refresh the list of texts. You should see Text1 appear with the Swedish translation in it.