## Using the -t option will open up the TUI, or Text based User Interface  

The first page will be the summary screen  
[[images/optT.png]]

use either the arrow keys or the hjkl keys to navigate the summary screen  
the space key will enable/disable files or quirks  
the i key will show information about the highlighted item if it is available  
[[images/info.png]]

the e key will enter the config.plist editor  
[[images/edit.png]]

use the arrow or hjkl keys to navigate  
-right will open a section  
-left will collapse a section  
-space to enable/disable settings  
-return/tab to edit data/string/integer types  

data types can be entered/edited as base64 hexadecimal or ascii  
[[images/dataEdit.png]]
[[images/dataEdit2.png]]

integer types can be entered/edited as decimal hexadecimal  
if the integer has a bit map for multiple options, the bits can be selected and toggled individually  
[[images/bitEdit.png]]

the i key can be used to show information of the highlighted item if it is available to help when making changes  
[[images/info2.png]]

pressing s will save a copy of the config.plist in the INPUT folder as modified.config.plist and quit  
pressing g will go build a new EFI folder using the edited config.plist  