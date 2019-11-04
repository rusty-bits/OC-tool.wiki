## Installation  

`git clone https://github.com/rusty-bits/OC-tool`  
`cd OC-tool`  

### Walkthrough for building a RELEASE EFI version of OpenCore  

- Clone the OC-tool repository  
`git clone https://github.com/rusty-bits/OC-tool`  

- Enter the OC-tool directory  
`cd OC-tool`  

- The `config.plist` file that OC-tool will use for this example build needs to be placed in the RELEASE directory  
For this example we will copy the SampleFull.plist from the OpenCorePkg repository which has been placed in the Docs directory  
`cp Docs/SampleFull.plist RELEASE/config.plist`  

- The `config.plist` needs to be edited for resources and options specific to the hardware it will run on.  
The [Configuration.pdf](https://github.com/acidanthera/OpenCorePkg/blob/master/Docs/Configuration.pdf) document from the [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) repository explains the settings in some detail. Take the time to read it and then edit your `config.plist`  
`vi RELEASE/config.plist`  

- Run the tool with the build command  
`./OC-tool build release`  

[[images/firstRun.png]]

---

**Basic usage**: (*for building release configuration*)

edit `RELEASE/config.plist` as appropriate, then ...  

`./OC-tool build release`

This will create a `RELEASE/EFI` directory with all the required files, this can be copied to an EFI partition

---

**Basic usage**: (*for building debug configuration*)

edit `DEBUG/config.plist` as needed, then ...  

`./OC-tool build debug`

This will create a `DEBUG/EFI` directory with all the required files, this can be copied to an EFI partition

