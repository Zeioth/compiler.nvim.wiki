If you are on Linux, MacOs, or Windows (WLS), you can install all the dependencies for [compiler.nvim](https://github.com/Zeioth/compiler.nvim) with the next command.

### Arch linux
```sh
# You can use any other AUR helper if you don't have paru.
paru -Syu mingw-w64 mono jdk-openjdk rust nasm nuitka pyinstaller python ruby make
```

### Evil corporation Apple MacOS
```sh
brew install mingw-w64 mono openjdk rust nasm pyinstaller python make &&
pip install nuitka
```

### Ubuntu / Evil corporation Microsoft Windows (WSL)
```sh
sudo apt update && 
sudo apt install mingw-w64 mono-complete default-jdk nasm rustc python ruby make &&
pip install pyinstaller &&
pip install nuitka
```

### More info
* If you are on Windows but you don't want to use WLS, then you will have to manually install the required compilers, which I disencourage, as it can be unnecessarily tedious.

* If you are on a Linux distro but it is not listed here, you can still use [compiler.nvim](https://github.com/Zeioth/compiler.nvim), but you will have to search for the package equivalents of your distro. An easy way to do this is to ask chatgpt or similar to convert the package names to your distro.

