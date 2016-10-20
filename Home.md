#FLExTrans  --  A Linguist Friendly Machine Translation System for Low Resource Languages#

Low-resource languages have largely been left out of the machine translation revolution. Because of insufficient text data, the results of using statistical machine translation are subpar. **FLExTrans** is a transfer-based machine translation system that is easy to use for ordinary linguists. 

It is linguist-friendly because a central component is the intuitive application [Fieldworks Language Explorer](http://fieldworks.sil.org/). This application serves as the repository for lexicons, the place where entries are linked and the tool for the analysis piece of the analysis-transfer-synthesis-style system. [Apertium](https://www.apertium.org), the well-established open-source machine translation platform, is used for the transfer piece of the system and STAMP for the synthesis piece. The linguist’s role is to link lexicon entries and write transfer rules to do either word or syntactic-level translation. 

Try it today.

[Download & Install](https://github.com/rmlockwood/FLExTrans/wiki/Download-&-Install)

# Screenshots
##FLExTrans Modules Ready to Run
![Modules](https://github.com/rmlockwood/FLExTrans/raw/master/Images/FLExTransModules.png)
##Source Text Analyzed
![SourceAnalyzed](https://github.com/rmlockwood/FLExTrans/raw/master/Images/GermanAnalyzed.png)
##Resulting Target Text After Translation
![TargetResult](https://github.com/rmlockwood/FLExTrans/raw/master/Images/SwedishResult.png)
##Sense Linker Tool
![SenseLinker](https://github.com/rmlockwood/FLExTrans/raw/master/Images/SenseLinkerCapture.png)
##Live Rule Testing Tool
![LiveRuleTester](https://github.com/rmlockwood/FLExTrans/raw/master/Images/LiveRuleTester.png)
##XML Transfer Rule Editing
![TransferRules](https://github.com/rmlockwood/FLExTrans/raw/master/TransferRulesForXMLMind/XXETransferRules.PNG)

# Welcome to the FLExTrans wiki!

* Important! See below on how to process the transfer rules on your machine with a virtual machine.
* Important! See below on how to use the XMLMind XML Editor for your transfer rules.

## NEW! Download one zip file that has everything you need (Python must be installed [separately](https://github.com/cdfarrow/FLExTools/wiki#Requirements)). It has FLExTools with FLExTrans and SenseLinker modules.
* [FLExToolsWithFLExTrans.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/FLExToolsWithFLExTrans.zip) - June 21, 2016 - contains FLExTrans Version 1.3.5 and SenseLinker Version 2.0.1
 * FLExTrans 1.3.5 handles variants of senses.
 * SenseLinker 2.0 is a major enhancement that allows the user to see every sense in the text and what it is linked to. Senses that have links can be changed. Unlinked senses will have suggested target senses to link to (shown in blue) when there is a match or near match on gloss. Other senses where no match is found are shown in red. A list of all target senses is provided so the user can create links to whatever target sense he/she wants. 
![SenseLinker](https://github.com/rmlockwood/FLExTrans/raw/master/Images/SenseLinkerCapture.png)
 * SenseLinker 2.0.1 has a fix for refreshing the table after filtering or unfiltering. Also it disallows setting the Link It column to 1 if no target information is present.

### Previous versions of FLExToolsWithFLExTrans
* FLExToolsWithFLExTrans 1.3.5 (with SenseLinker 2.0): [FLExToolsWithFLExTrans 1.3.5.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FLExToolsWithFLExTrans%201.3.5.zip) - June 18, 2016.

### Previous versions of FLExTrans main modules
* FLExTrans Version 1.3.4 available here: [FlexTrans 1.3.4.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.3.4.zip) - May 9, 2016.
 * Bug fixes. Allow features through. Skip interlinear bundles where only the lexical entry is unlinked.
* FLExTrans Version 1.3.3 available here: [FlexTrans 1.3.3.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.3.3.zip) - May 7, 2016.
 * Bug fixes. Skip affixes that have no gloss. Give an error for category abbreviations that contain a space.
* FLExTrans Version 1.3.2 available here: [FlexTrans 1.3.2.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.3.2.zip) - April 23, 2016.
 * Bug fixes.
* FLExTrans Version 1.3.1 available here: [FlexTrans 1.3.1.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.3.1.zip) - April 15, 2016.
 * Bug fixes.
* FLExTrans Version 1.3 available here: [FlexTrans 1.3.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.3.0.zip) - April 14, 2016.
 * Allows for processing of infixes and circumfixes.
* FLExTrans Version 1.1.2 available here: [FlexTrans 1.1.2.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.1.2.zip) - August 19, 2015.
 * Bug fixes.
* FLExTrans Version 1.1.1 available here: [FlexTrans 1.1.1.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.1.1.zip) - August 1, 2015.
 * A few bug fixes.
* FLExTrans Version 1.1 available here: [FlexTrans 1.1.zip](https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.1.zip) - July 17, 2015.
 * Handles irregularly inflected forms. Handles morphology on initial component of a complex form. Preserves case on words. 
* FLExTrans Version 1.0.1 available here: [FlexTrans 1.0.1.zip](https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.0.1.zip) - June 10, 2015.
 * A few bug fixes.
* FLExTrans Version 1.0 available here: [FlexTrans 1.0.zip](https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.0.zip) - May 26, 2015.

###Previous versions of the Sense Linker Tool module
This tool automates linking source and target senses. 
* SenseLinker Version 1.0.1 available here: [FlexTransSenseLinker1.0.1.zip](https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTransSenseLinker1.0.1.zip) - May 7, 2015.
 * Better error if target database is missing.
* SenseLinker Version 1.0 available here: [FlexTransSenseLinker1.0.zip](https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTransSenseLinker1.0.zip) - August 21, 2015.

##Edit Transfer Rules with XMLMind XML Editor (XXE)

This editor give you a nice graphical interface for creating your transfer rules as shown in this example:

![TransferRules](https://github.com/rmlockwood/FLExTrans/raw/master/TransferRulesForXMLMind/XXETransferRules.PNG)

Here's the steps you take to get it working:

1.	Install XXE. See point 1 on this website: www.xlingpaper.org/?page_id=55 
2.	Extract the zip file [ApertiumForXMLmind.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/XXEaddon/ApertiumForXMLmind.zip) to the %AppData%\XMLmind\XMLEditor5\addon folder. You can get to this target folder by pasting the previous %AppData... path into File Explorer.
3.	Then either 
  a)	Create a new Transfer Rule document (File->New->Apertium Transfer Rules Document->Minimal Rule Set) OR
  b)    Use this initial transfer rule file [transfer_rules.t1x] (https://github.com/rmlockwood/FLExTrans/raw/master/TransferRulesForXMLMind/transfer_rules.t1x) OR
  c)	Put this line in an existing transfer rule document: 

`<!DOCTYPE transfer PUBLIC "-//XMLmind//DTD transfer//EN" "transfer.dtd">`

You are ready to start editing.

Note: When using the Apertium tools, you will need to remove the element <!DOCTYPE> before processing with Apertium.

##Steps for using a virtual Linux system to serve as the FLExTrans Apertium server

1.	Download and install the [Apertium Linux] (http://wiki.apertium.org/wiki/Apertium_VirtualBox) system by going to this link following the “Step-by-Step Installation Instructions.”
2.	Create a shared Linux folder that links to the folder where your FLExTrans output files get created. Do this by following the instructions on the web page under “Copying files between Windows and the Virtualbox.” You may be prompted for a password, use _apertium_.
3.	If you are using XXE to edit your transfer files, skip to the next step. If not, put this [Makefile] (https://github.com/rmlockwood/FLExTrans/raw/master/VirtualMachineFiles/Makefile) into the output folder. The Makefile will run the Apertium tools whenever a file is out of date.
4.	If you are using XXE to edit your transfer rules, Put this [Makefile] (https://github.com/rmlockwood/FLExTrans/raw/master/VirtualMachineFiles/ForXXE/Makefile) into the output folder. The Makefile will run the Apertium tools whenever a file is out of date. This version will call a Python script to strip out the <DOCTYPE> element before running the Apertium tools. You also need to copy the [Python script] (https://github.com/rmlockwood/FLExTrans/raw/master/VirtualMachineFiles/ForXXE/fix.py) to the output folder.
5.	You can test to see if the Makefile is functioning. First you have to have a valid source_text.aper and bilingual.dix in your output folder. These are created by the FLExTrans modules: Extract Source Text and Extract Bilingual Dictionary. When these two files are there, type make when you are in the Linux shared folder. You should see that the following four files get created: bilingual.bin, transfer_rules.t1x.bin, target_text.aper and err_log.
6.	Put a [script file] (https://github.com/rmlockwood/FLExTrans/raw/master/VirtualMachineFiles/do_make.sh) in your output folder. The script file (do_make.sh) merely changes directory to your output folder and calls the Makefile. If you didn’t use windows-shared as the name of your Linux folder, you need to change windows-shared in the file to the name of your shared folder under Linux.
7.	Make the script file executable by typing the following command when you are in the Linux shared folder: **sudo chmod 777 do_make.sh** (the password, if prompted is: _apertium_)
8.	Put a [crontab file] (https://github.com/rmlockwood/FLExTrans/raw/master/VirtualMachineFiles/crontab.txt) in your output file. If you didn’t use windows-shared as the name of your Linux folder, you need to change windows-shared throughout the file to the name of your shared folder under Linux.
9.	Get it running on your system by typing **sudo crontab crontab.txt** This will run the script which runs the Makefile every 3 seconds so that your Apertium files stay continuously up-to-date.
10.	You can test that the cron job is running the Apertium tools by typing **touch source_text.aper**. This will update the modification date of the file and the Makefile should automatically be run triggering the Apertium tools to create a new target_text.aper file. Type **ls -l target_text.aper** and you should see that the modification date is recent.
Now whenever the bilingual dictionary file or the source text file gets changed, a new target text file will automatically get generated.