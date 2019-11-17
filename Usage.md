[[images/help.png]]
---
OC-tool will use a config.plist file placed in the `INPUT` folder to make the `OUTPUT` EFI folder.  If a path to an existing EFI folder, or a path to a folder containing a config.plist is given as a command line argument, OC-tool will use that `config.plist` instead.  

---

Double clicking `OC-tool` in the Finder is the same as running `./OC-tool -o` from the command line  

---

# Options  

**-d**  
prebuilt daily - makes an EFI using prebuilt daily repos  
not yet implemented  

**-h**  
help - shows the help text and then exits  

**-i**  
ignore - ignores a resource if it does not exist in the .tool-files/git_repo.json or extras directory, all other resources enabled in `config.plist` will still be built. This option can be used to enter the TUI and make changes without having to edit the config.plist  

**-o**  
open - opens up to the new EFI folder in macOS Finder when the build is complete  

**-q**  
quiet - suppress output messages on the command line  

**-r**  
don't use debug version - not recommended if you need help with certain issues  

**-s**  
latest source - build from source instead of using prebuilt releases  

**-v**  
version - lowercase v - print the version info then exit  

**-T or -t**  
Text based User Interface - visually enable/disable kexts, drivers and quirks, get descriptions of files and quirks, and see potential issues easier     

**-V**  
Verbose - uppercase V - output all messages to the screen instead of the log file.  

**-X**  
remove - uppercase X - removes the downloaded/built resources stored in the `resources` directory.  