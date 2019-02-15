1. Build in WSL (Windows Subsystem Linux)
* To install WSL, refer to [wsl/install-win10](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
* recommendation: Ubuntu 16.04

2. Install toolchain
Run:

`sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa`<br>
`sudo apt update`<br>
`sudo apt install gcc-arm-embedded`<br>
`sudo apt install build-essential`

3. get source code and Build

Run:

`git clone https://github.com/sp-axio/axio-builder-tpm-with-axiobootmanager.git`<br>
`cd axio-builder-tpm-with-axiobootmanager`<br>
`make all`

4. flash
* axsign.exe and axtool.exe is located in `dist/axtool/windows/`.
* `dist/axtool/linux_64bit/axsign` works well in WSL.
* Because Serial port support in WSL is not perfect, you have to use axtool.exe ouside WSL.

`make axio-builder-tpm.bin.00000000.sig`<br>
`cp axio-builder-tpm.bin.00000000.sig /mnt/c/Users/{your user name}/Desktop`<br>
`cp dist/axtool/windows/axtool.exe /mnt/c/Users/{your user name}/Desktop`

Open command prompt and Run:

`cd Desktop`<br>
`axtool.exe -t builder_stm32 -f axio-builder-tpm.bin.00000000.sig COM{your COM port number}`
