If you are on linux/WLS, you can install all the dependencies for [compiler.nvim](https://github.com/Zeioth/compiler.nvim) with the next command:

### Arch linux
```sh
# This is WIP, only for arch linux. Please be patient.
# During the next days I'll write them for ubuntu/WSL/arch.

# Only on the AUR → pyinstaller
paru -Syu mingw-w64 mono jdk-openjdk rust nasm nuitka pyinstaller python ruby make
```

### Ubuntu / WSL
```sh
sudo apt update && 
sudo apt install mingw-w64 mono-complete default-jdk nasm rustc python ruby make &&
pip install pyinstaller &&
pip install nuitka
```

* If you are on a distro not listed here, you can still use [compiler.nvim](https://github.com/Zeioth/compiler.nvim), but you will have to search for the package equivalents of your distro. An easy way is to ask chatgpt to convert the package names to your distro.

* If you are on windows but don't want to use WLS, then you will have to manually install the required compilers, which I don't advise, as it can be unnecessarily difficult.