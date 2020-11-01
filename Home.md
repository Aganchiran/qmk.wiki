### Setting up the environment

1. Clone the repository in a local directory (e.g. D:/Projects/Corne-ble/qmk).

2. Download the SDK for the nRFMicro (nRF5_SDK_15.0.0_a53641a.zip) https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/

3. Extract the SDK in the same directory where is the project (e.g. D:/Projects/Corne-ble/nRF5_SDK_15.0.0_a53641a). It is possible to set it in a different directory but then the build.cmd script must also be changed (or specify the route every time with the arguments).

4. Install MSYS2 following the installation guide https://www.msys2.org/

5. In the MSYS2 console go to <YOUR_PATH>/qmk/utils, execute msys2_install.sh and install everything:
* Prompt 1: Enter
* Prompt 2: Enter
* Prompt 3: 'y' + Enter
* Prompt 4: 'a' + Enter (A popup will appear in the background asking for admin permissions)
* Prompt 5: 'y' + Enter
* Prompt 6: 'y' + Enter
* Prompt 7: 'y' + Enter

6. Download and install most recent GNU Arm Embedded Toolchain: https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads

7. Go to the system configuration folder of MSYS2 (e.g. C:/msys64/etc) open the file named 'profile' with a plain text editor and add `export PATH=$PATH:<your path to arm-none-eabi-gcc.exe>` at the end of the file (e.g. `export PATH=$PATH:"/c/Program Files (x86)/GNU Arm Embedded Toolchain/9 2020-q2-update/bin"`). It is important to use quotes to escape special characters, forward slashes instead of backslashes and name the disk with a single letter preceeded with a forward slash.

### Compiling
To compile, open a MSYS2 console and execute build_both.cmd (e.g. D:/Projects/Corne-ble/qmk/keyboards/corne_ble/build_both.cmd). If the default structure of the project is mantained it is possible to just drag and drop the file in the console and hit enter. The script has 4 optional parameters `<keymap>` `<keyboard>` `<project_path>` `<sdk_path>`, but usually only the keymap has to be specified.

It is possible to compile the code for only one of the halves by running build.cmd instead of build_both.cmd. This one has 5 parameters `<role>` `<keymap>` `<keyboard>` `<project_path>` `<sdk_path>`, role can be master or slave.

If the project structure is different from default, you may specify it with the parameters `<project_path>` `<sdk_path>` or change its default values in build.cmd:
* `if "%4"=="" set project_path=%root_directory%qmk`
* `if "%5"=="" set sdk_path=%root_directory%nRF5_SDK_15.0.0_a53641a`

### Flashing

To flash the keyboard, go to precompiled folder (e.g. D:/Projects/Corne-ble/qmk/keyboards/corne_ble/precompiled) and copy the firmware of one of the halves, connect the halve you want to flash via USB, press the reset button twice to set the keyboard in flashing mode, wait for the storage of the keyboard to be recognised and paste the firmware into the keyboard. Repeat this process for the other halve.

If you flash the slave before the master they will link auomatically. If not, take the slave, hold the 3 thumb keys and press the reset button once to reset bluetooth bondings. Then do the same for the master.