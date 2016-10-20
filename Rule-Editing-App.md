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
