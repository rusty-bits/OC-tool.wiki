## Welcome to the OC-tool wiki!  

This tool will download and build an `EFI` folder for the [OpenCore bootloader front end](https://github.com/acidanthera/OpenCorePkg).  
More information about OpenCore can be found over on [InsanelyMac](https://www.insanelymac.com/forum/723-opencore/)

The tool will read through the `config.plist` file to see what Kexts, Drivers, and ACPI files are set to enabled. It will download and build all required resources and then copy them to an `EFI` folder that can be dropped into a boot partition. It also checks the Misc/Security/RequireVault setting in `config.plist` and builds the required `vault.plist` and `vault.sig` files automatically.    

---

**Notes:**
   
- ACPI files are always copied from `extras` if they exist there, and are enabled in `config.plist`  
- unsure if macOS Catalina will support bash commands right out of the box, rewrote code to be POSIX compliant so it will run without issue in sh  

---

The first run will pull and build all needed files.  

[[images/firstRun.png]]

---

Subsequent runs will only pull and build new or changed requirements.  
For example, here the Shell.efi tool has been enabled in `config.plist`   

[[images/addShellTool.png]]
