The default appearance of config.yml for version 1.0.0:
```YML
# HelpGUI
# Please report bugs here: https://github.com/Ziomkeee/HelpGUI/issues
# How to configure a plugin: https://github.com/Ziomkeee/HelpGUI/wiki

#Actions section
#%open%GUI_name - opens another GUI
#%send%message - sends a message to the player
#%cmd-player%command - execute command by player
#cmd-console%command - execute command by console
#%player% - player name
actions:
  first:
    permission: helpgui.first
    execute:
    - '%open%otherName'
    - '%send%&7Hey %player%!'
  second:
    permission: helpgui.second
    execute:
    - '%open%otherName'
    - '%send%&7Hey %player%!'

#Command opening the main gui
cmd: "help"

#Language section
#%name% refers to the name of the GUI being loaded when the plugin is enabled / restarted
MSG:
  prefix: "&7[&6&lHelpGUI] "
  noperm: "&cYou don't have access to this action!"
  notexist: "&cThis GUI does not exist, please contact the administrator!"
  actionnotexist: "&cThis actions does not exist, please contact the administrator!"
  load: "GUI %name% has been loaded"
```
## Available actions to be called
`%open%GUI_NAME` Allows you to open a new GUI (those that are in othergui.yml)<br>
`%send%message` Sends a message to the player<br>
`%cmd-player%command` Execute command by player<br>
`cmd-console%command` Execute command by console

## Actions section
The action section is important because it determines what happens when you click an object in the GUI.

```YML
actions: #This should not be changed because the plugin will stop working
  first: #This is the name of the action that should be assigned to a specific subject (see configuration maingui.yml or othergui.yml)
    permission: helpgui.first #The permission required to trigger the action
    execute: #Use the list here. It is a set of actions that will happen, the shares available are the headers above
    - '%open%otherName'
    - '%send%&7Hey %player%!'
```
## Command
`cmd: "help"` you can choose the name of the command which will open GUI

## Language section
The section is responsible for displaying texts in the chat or console
```YML
MSG:
  prefix: "&7[&6&lHelpGUI] " #Prefix displayed in the game
  noperm: "&cYou don't have access to this action!" #Message when the player is not permission
  notexist: "&cThis GUI does not exist, please contact the administrator!" #Message when the GUI does not exist
  actionnotexist: "&cThis actions does not exist, please contact the administrator!" #Message when the action does not exist
  load: "GUI %name% has been loaded" #Information on the console about the GUI loading
```