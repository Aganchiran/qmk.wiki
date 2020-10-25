### Setting up the environment

1. Clone the repository in a local directory (e.g. D:/Projects/Corne-ble/qmk).
2. Download the SDK for the nRFMicro (nRF5_SDK_15.0.0_a53641a.zip) https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/
3. Extract the SDK in the same directory where is the project (e.g. D:/Projects/Corne-ble/nRF5_SDK_15.0.0_a53641a). It is possible to set it in a different directory but then the build.cmd script must also be changed (or specify the route every time with the arguments).
4. Install MSYS2 following the installation guide https://www.msys2.org/
5. In the MSYS2 console go to <YOUR_PATH>/qmk/utils and execute msys2_install.sh. In the first promt press enter, in the second press enter too, in the third press 'y' and then enter, in the forth press 'a' and then enter, and in the 5th, 6th and 7th press 'y' and then enter again.
6. Install WSL with a linux distribution (e.g. Ubuntu 20.04 LTS) https://docs.microsoft.com/es-es/windows/wsl/install-win10

### Compiling
To compile, open a MSYS2 console and execute build_both.cmd. It is possible to just drag and drop the file in the console and hit enter. The script has 4 optional parameters <keymap> <keyboard> <project_path> <sdk_path>.

