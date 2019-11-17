## Welcome to the OC-tool wiki!  

This tool will download and build an `EFI` folder for the [OpenCore bootloader front end](https://github.com/acidanthera/OpenCorePkg).  

The tool will read an OpenCore `config.plist` file to see what Kexts, Drivers, Tools, and ACPI files are enabled. It downloads and builds all required resources and then creates an `EFI` folder that can be dropped into a boot partition. It also checks the Misc/Security/RequireVault setting in `config.plist` and builds the required `vault.plist` and `vault.sig` files automatically if needed.  

---

**Notes:**
   
- ACPI files are always copied from `extras` if they exist there, and are enabled in `config.plist`  
- rewrote code to be POSIX compliant so it will run without issue in sh  

---

The first run pulls and build all needed files.  

[[images/firstRun.png]]

---

Following runs only pull and build new or changed requirements.  
For example, here the Shell.efi tool has been enabled in `config.plist` and the build is being done from latest source   

[[images/addShellTool.png]]
