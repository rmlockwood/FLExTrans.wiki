## Edit Transfer Rules with XMLMind XML Editor (XXE)

This editor gives you a nice graphical interface for creating your transfer rules as shown in this example:

![TransferRules](https://github.com/rmlockwood/FLExTrans/raw/master/TransferRulesForXMLMind/XXETransferRules.PNG)

Here's the steps you take to get it working:

1.	Install XXE. See instructions on this [website](https://software.sil.org/xlingpaper/download/downloadthe-xmlmind-xml-editor/). (This is the same editor used with [XLingPaper](https://software.sil.org/xlingpaper/))
2.	Extract the zip file [ApertiumForXMLmind.zip](https://github.com/rmlockwood/FLExTrans/raw/master/XXEaddon/ApertiumForXMLmind.zip) to the %AppData%\XMLmind\XMLEditor7\addon folder. You can get to this target folder by pasting the previous %AppData... path into File Explorer.
3. You may now need to clear the Quick Start cache. To do this, select Options > Preferences from the XXE menu. Select Advanced > Cached data and click the **Clear** button next to Quick Start cache (if necessary).
3.	Then either 
     1. Create a new Transfer Rule document (File->New->Apertium Transfer Rules Document->Minimal Rule Set) OR
     2. Use this initial transfer rule file [transfer_rules.t1x](https://github.com/rmlockwood/FLExTrans/raw/master/TransferRulesForXMLMind/transfer_rules.t1x) OR
     3. Put this line in an existing transfer rule document: 

`<!DOCTYPE transfer PUBLIC "-//XMLmind//DTD transfer//EN" "transfer.dtd">`

You are ready to start editing.

## View the Bilingual Dictionary with XMLMind XML Editor (XXE)

Once you have XXE installed as shown above, you can view the **bilingual.dix** file by opening it in XXE. Set Windows to always use XXE to open it so that you merely have to double-click on the file. Here's a sample of what it looks like:

![TransferRules](https://github.com/rmlockwood/FLExTrans/raw/master/Doc/Images/WebsiteImages/Bilingual_In_XXE.PNG)

## Edit the Replacement File for the Bilingual Dictionary with XMLMind XML Editor (XXE)

Once you have XXE installed as shown above, you can edit the **replace.dix** file by opening it in XXE. Here's a sample of what it looks like:

![TransferRules](https://github.com/rmlockwood/FLExTrans/raw/master/Doc/Images/WebsiteImages/Replacement_In_XXE.PNG)