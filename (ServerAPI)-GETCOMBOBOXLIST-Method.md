**_Up to date as of version 1.6_**

## Description

This command can be used to get the list of items in a combobox control in ArduLED.

## Syntax

    GETCOMBOBOXLIST(string CheckboxName, int CheckBoxID)

## Parameters

**string CheckboxName:** What Checkbox to edit

**int CheckBoxID:** If there are more than one Checkbox with this name, then the index can be selected here (however 0 is usually a normal value to use)

## Return value

**Type:** String (in the format: "item1;item2;item3" and so on)