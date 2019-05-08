```YML
# HelpGUI v1.0.0
#
# Please report bugs here: https://github.com/Ziomkeee/HelpGUI/issues
# How to configure a plugin: https://github.com/Ziomkeee/HelpGUI/wiki
#
GUI:
  name: "Name GUI" #The name of the main GUI
  size: 54 #The size of the GUI window
  items: #The name of the header should not be changed because the plugin will stop working
    1: #Slot in which the item is displayed
      material: "stone" #Item name, remember that it must be a name, not an ID
      amount: 1 #The amount of displayed item in the GUI
      enchant: true #Is the object to have an enchanting effect. True yes, false no
      name: "&a&lExample" #Name of the item
      lore: #Description of the item. Remember to use the list
      - '&aHey!'
      action: "first" #The name of the action to be called, check: https://github.com/Ziomkeee/HelpGUI/wiki/Configuration-of-config.yml
```
## Example configuration
Items name: https://www.digminecraft.com/lists/item_id_list_pc_1_13.php
```YML
GUI:
  name: "Example Help"
  size: 27
  items:
    5:
      material: "baked_potato"
      amount: 1
      enchant: false
      name: "&6&lWhere to buy food?"
      lore:
      - '&7Click and check where'
      - '&7you can buy food on the server!'
      action: "food"
    7:
      material: "beacon"
      amount: 1
      enchant: true
      name: "&6&lWhere to buy minerals?"
      lore:
      - '&7Click and check where'
      - '&7you can buy minerals on the server!'
      action: "minerals"
```
## No action
If you do not want to call any action, enter `action: "none"`
