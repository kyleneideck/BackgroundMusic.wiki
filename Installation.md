Installation of BackgroundMusic is pretty simple but can be a little tricky if this is your first time. 

## Installation via Terminal

+ To begin, download the .zip folder from the Code page of [BackgroundMusic](https://github.com/kyleneideck/BackgroundMusic.git) 
![Download Location](http://i728.photobucket.com/albums/ww283/BPPPhoto/DL%20Location.png)

+ Unzip the file and open the folder.  

+ Open Terminal.app (found in the Mac Utilities Folder at /Applications/Utilities)

+ In Terminal, type the path to the folder you have just unzipped and hit return (this may be in your downloads folder, if so, the path should be as follows):

`cd /Users/YourHomeFolderName/Downloads/BackgroundMusic-master`

_The "**YourHomeFolderName**" must be replaced with your own home folder name! You can find this by navigating to /Users and looking for the name with a house icon next to it (likely your own name!)_

+ Type the following command and then hit return:

`./build_and_install.sh`

+ You will be prompted to continue, type `y` and then hit return. You may also be prompted for your password. Enter it and hit return. 

***
#### AT THIS TIME YOU MAY BE PROMPTED WITH AN ERROR
This install requires that you have XCode installed on your computer and the developer tools downloaded. The error may look like this: 
> ERROR: The Xcode Command Line Tools don't seem to be installed on your system.
> If you have Xcode installed, you should be able to install them with
>     xcode-select --install
> If not, you'll need to install Xcode (~9GB), because xcodebuild no longer works without it.
> Looking for Xcode...
> It looks like you have Xcode installed to
> /Applications/Xcode.app

+ If you have XCode installed (in the example above, the last few lines note that you do or not), you will need to open a new terminal window (Type Command+N to open a new window) and then type: 

`xcode-select --install` 

+ You will be able to download the tools using this command. This may take a few minutes. 

+ After this install is done, you can return to your other Terminal window and type the following command and hit return:

`./build_and_install.sh` 

+ Then type **y** to accept and continue. You may also be prompted for your password, enter it and hit return.

**To download XCode, search for it in the Mac App Store, or download it [here](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12).**
***

+ **At this time the script will run and you will see its progress in the Terminal window. When "Done." is displayed, it should fully function.**

### killall coreaudioid

At times the install may require one additional command to be used if it does not work immediately. Simply type the following command and hit enter: `sudo killall coreaudiod`

After this, launch BackgroundMusic from your Applications folder, and you're ready to go! 