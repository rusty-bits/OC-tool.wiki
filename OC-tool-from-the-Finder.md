For those who wish to use the tool from the Finder rather than the Terminal you can double click on the tool which is the same as running `./OC-tool -uo build release` in the terminal.  
Keep in mind that this is still a command line tool, so `xcodebuild`, `nasm`, and `mtoc` tools will still need to be present.  


### 1. Clone the `OC-tool` repo  (if you don't have it already)  
[[images/finder01.png]]  
  
Open the Terminal app and enter `git clone https://github.com/rusty-bits/OC-tool`  

***

### 2. Open the `OC-tool` folder  
[[images/finder02.png]]  

***
### 3. Copy your `config.plist` to the `RELEASE` folder
[[images/finder03.png]]  
1. first, copy `config.plist` into the `RELEASE` folder  
2. then double click the `OC-tool`  

***

### 4. Note any errors  
[[images/finder04.png]]  

Here `HfsPlus.efi` is enabled in `config.plist` but there is no repo to build it from.   

***

### 5. Correct the errors  
[[images/finder05.png]]  

Place `HfsPlus.efi` in the `extras` folder then double click `OC-tool` to continue  

***

### 6. Tool will pull and build needed resources  
[[images/finder06.png]]  

Tool will create `resources` folder  
Build required resources  
Create an `EFI` folder and copy them in  

***

### 7. Done  
[[images/finder07.png]]

When finished, OC-tool will open up to the `EFI` folder  
Keep note of any warnings, for example shown here is the warning that the `Sample.plist` structure has changed. You will need to check and update your `config.plist` file.  

***

### Running tool after changes  
[[images/finder08.png]]

On subsequent runs, OC-tool will check for updates, then create a new `EFI` based on any changes made in `config.plist`
Shown here `IntelMausi.kext` was enabled, `HfsPlus.efi` and `AppleGenericInput.efi` were disabled.  

***

### Done
[[images/finder09.png]]
  
[[images/finder10.png]]