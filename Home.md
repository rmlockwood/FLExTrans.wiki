**Welcome to the FLExTrans wiki!**

* NEW! See below on how to use a XMLMind XML Editor for your transfer rules.

* FLExTrans Version 1.1.2 available here: [FlexTrans.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/FlexTrans.zip) - August 19, 2015.
 * Bug fixes.
* Introducing the Sense Linker Tool. Automates linking source and target senses. Available here: [FlexTransSenseLinker.zip](https://github.com/rmlockwood/FLExTrans/raw/master/FlexTransSenseLinker.zip) - August 21, 2015.
* FLExTrans Version 1.1.1 available here: [FlexTrans 1.1.1.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.1.1.zip) - August 1, 2015.
 * A few bug fixes.
* FLExTrans Version 1.1 available here: [FlexTrans 1.1.zip](https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.1.zip) - July 17, 2015.
 * Handles irregularly inflected forms. Handles morphology on initial component of a complex form. Preserves case on words. 
* FLExTrans Version 1.0.1 available here: [FlexTrans 1.0.1.zip](https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.0.1.zip) - June 10, 2015.
 * A few bug fixes.
* FLExTrans Version 1.0 available here: [FlexTrans 1.0.zip](https://github.com/rmlockwood/FLExTrans/raw/master/Previous%20Versions/FlexTrans%201.0.zip) - May 26, 2015.

**Edit Transfer Rules with XMLMind XML Editor (XXE)**

This editor give you a nice graphical interface for creating your transfer rules. 
![TransferRules](https://github.com/rmlockwood/FLExTrans/raw/master/TransferRulesForXMLMind/XXETransferRules.PNG)

Here's the steps you take to get it working:

1.	Install XXE. See point 1 on this website: www.xlingpaper.org/?page_id=55 
2.	Extract the zip file [ApertiumForXMLmind.zip] (https://github.com/rmlockwood/FLExTrans/raw/master/FlexTrans.zip) to the %AppData%\XMLmind\XMLEditor5\addon folder
3.	Then either 
  a)	Create a new Transfer Rule document (File->New->Apertium Transfer Rules Document->Minimal Rule Set) OR
  b)    Use this initial transfer rule file [transfer_rules.t1x] (https://github.com/rmlockwood/FLExTrans/raw/master/TransferRulesForXMLMind/transfer_rules.t1x) OR
  c)	Put this line in an existing transfer rule document: 

<!DOCTYPE transfer PUBLIC "-//XMLmind//DTD transfer//EN" "transfer.dtd">

You are ready to start editing.

Note: When using the Apertium tools, you will need to remove the element <!DOCTYPE> before processing with Apertium.
