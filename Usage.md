[[images/help.png]]
---

Double clicking `OC-tool` in the Finder is the same as running `./OC-tool -uo build release` in the command line  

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

**-v**  
version - lowercase v - print the version info then exit  

**-T or -t**  
Text based User Interface - visually enable/disable kexts, drivers and quirks   

**-V**  
Verbose - uppercase V - output all messages to the screen instead of the log file.  Useful for getting more detail when checking for updates `./OC-tool -uV`  

**-X**  
remove - uppercase X - removes the downloaded/built resources stored in the `resources` directory.  
