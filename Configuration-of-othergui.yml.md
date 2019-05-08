```YML
# HelpGUI v1.0.0
#
# Please report bugs here: https://github.com/Ziomkeee/HelpGUI/issues
# How to configure a plugin: https://github.com/Ziomkeee/HelpGUI/wiki
#
GUI:
  NameGUI: #The name of the GUI
    name: "Name GUI" #the GUI name is displayed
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
  food:
    name: "Food"
    size: 9
    items:
      0:
        material: "beef"
        amount: 1
        enchant: false
        name: "&c&lMeat"
        lore:
        - '&7You can buy meat in a butcher's shop.'
        - '&7Use /warp meat'
        action: "teleportmeat"
      1:
        material: "beetroot"
        amount: 1
        enchant: false
        name: "&c&lVegetables"
        lore:
        - '&7You can buy vegetables in at the market.'
        - '&7Use /warp market'
        action: "teleportmarket"
```
## No action
If you do not want to call any action, enter `action: "none"`