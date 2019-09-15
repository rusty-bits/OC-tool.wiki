**Installation**:

`git clone https://github.com/rusty-bits/OC-tool`   
`cd OC-tool`

then place your config.plist file in the appropriate directory, or copy and edit one of the sample plist files.  
for example...    
`cp Docs/SampleFull.plist RELEASE/config.plist` for making a release version

`cp Docs/SampleFull.plist DEBUG/config.plist` for making a debug version

[[images/basicInstall.png]]

---

**Basic usage**: (*for building release configuration*)

edit `RELEASE/config.plist` as appropriate.  

`./OC-tool build release`

This will create a `RELEASE/EFI` directory with all the required files, this can be copied to an EFI partition

---

**Basic usage**: (*for building debug configuration*)

edit `DEBUG/config.plist` as needed.  

`./OC-tool build debug`

This will create a `DEBUG/EFI` directory with all the required files, this can be copied to an EFI partition

