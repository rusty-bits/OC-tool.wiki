**Vault files:**

The tool will automatically build the required vault files based on the setting of the `RequireVault` field in `config.plist` and place them in the `EFI/OC` directory

---

**Description of files in `Docs` directory:**

`Sample.plist` and `SampleFull.plist` are from github.com/acidanthera/OpenCorePkg/Docs and will also be found locally in `OC-tool/resources/UDK/OpenCorePkg/Docs` they are updated when the update command is used, there is a notification if they have been updated, check the `OpenCorePkg/Docs/Configuration.pdf` document and update `RELEASE/config.plist` or `DEBUG/config.plist` when needed  

`Configuration.pdf` symbolic link to the OpenCore configuration file  

---

**Descriprion of files in `DEBUG` and `RELEASE` directories:**

`config.plist` is the config file that is used to see which drivers and kexts will be built, it is then copied to `EFI/OC/config.plist`  

The completed `EFI` folder will be placed in the appropriate `DEBUG` or `RELEASE` directory.  

---

**Description of files in `.tool-files` directory:**  

`base-resources` base resources for EFI directory  

`repo.plist` plist linking efi and kext files to their repositories  

`requirements` tools required to build EFI  

`usage.msg` usage message  

`help.msg` message shown with the -h option  

---

**Description of `extras` directory:**  

Kexts, Drivers, and ACPI files that OpenCore-tool can not build or that you want built in a certain way are placed in the `extras` directory.  They will then be copied to the appropriate place in the new `EFI` if needed.  

The build command first builds what it can, and then will check the extras directory for any files needed in the EFI directory.  
The copy command first checks the extras directory for needed files, and uses those if they are found, then it will build any remaining files needed for the EFI directory.  

The one exception is ACPI files, the tool will always use an ACPI file found in the extras directory before trying to compile a .dsl file (if one exists) for both the build and copy commands.   

Here, the HfsPlus.efi file is enabled in `config.plist` but no resources exist for the tool to build it.  
Obtain HfsPlus.efi, place it in the `extras` directory then run the command again.  

[[images/fileNotFound.png]]
