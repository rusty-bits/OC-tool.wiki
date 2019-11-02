[[images/help.png]]
---

# Commands 
  
**build**  
The build command will read the config.plist file and build an EFI folder based on it.  
It will check if the resources have already been built, if not it will download and build them.
If the resource can't be built the tool will check the `extras` directory for the missing resource and give an error if the resource can't be found.  
The build command needs to be told which type of resources it is building, currently either debug or release `.OC-tool build debug` or `./OC-tool build release`  
  
**copy**  
The copy command works similarly to the build command, but it will check the `extras` directory first for resources, if they don't exist in `extras` it will then download or build any required resources.  
This is useful if there is a specific version of a Kext, Driver etc. that you wish to use instead of one build from a repo.  
The copy command needs to be told which type of resources it is building, currently either debug or release `.OC-tool copy debug` or `./OC-tool copy release`

*notes:*  
Both commands and types can be shortened to one letter  
for example `./OC-tool b r` can be used in place of `./OC-tool build release`  

Double clicking `OC-tool` in the Finder is the same as running `./OC-tool -uo build release` in the command line  

---

# Options  

**-h**  
help - shows the help text and then exits  

**-i**  
ignore - ignores a resource if it does not exist in the .tool-files/repo.plist or extras directory, all other resources enabled in `config.plist` will still be built. This option can be used to enter the TUI and make changes without having to edit the config.plist  

**-o**  
open - opens up to the EFI folder in macOS Finder when the build is complete  

**-q**  
quiet - suppress output messages on the command line  

**-u**  
update - lowercase u - if used alone `./OC-tool -u` it will check for updates on all downloaded repos and then exit.  If used before the `build` or `copy` command `./OC-tool -u build ...` it will first check for updates, then build the EFI.  

**-v**  
version - lowercase v - print the version info then exit  

**-T or -t**  
Text based User Interface - visually enable/disable kexts, drivers and quirks  
Notes:  
`./OC-tool -T` with no options will default to `build` `release` options  
`./OC-tool -T build release` will use current settings in `RELEASE/config.plist`  
`./OC-tool -T build debug` will use current settings in `DEBUG/config.plist`  

**-U**  
Update - uppercase U - functions same as lowercase -u option but will only build the EFI if there were updates to existing resources  

**-V**  
Verbose - uppercase V - output all messages to the screen instead of the log file.  Useful for getting more detail when checking for updates `./OC-tool -uV`  

**-X**  
remove - uppercase X - removes the downloaded and built resources stored in the `resources` directory.  If used alone `./OC-tool -X` it will remove the resources directory and exit.  If used before a command `./OC-tool -X build ...` it will first delete the resources then perform the command.  
Notes:  
If used before the update option `./OC-tool -Xu ...` the `resources` directory will be removed but OC-tool itself will still be checked for updates.  
If used after the update option `./OC-tool -uX ...` the `resources` will not be removed.  Why would you want to update the `resources` only to delete them?  
