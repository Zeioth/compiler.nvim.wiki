If you are on Linux, MacOs, or Windows (WLS), you can install all the dependencies for [compiler.nvim](https://github.com/Zeioth/compiler.nvim) with the next command.


### Arch linux
```sh
# You can use any AUR helper
paru -Syu mingw-w64 dotnet dotnet-sdk jdk-openjdk rust go nasm nuitka pyinstaller python ruby perl lua make
```

### Evil corporation Apple MacOS
```sh
brew install mingw-w64 dotnet openjdk rust go nasm pyinstaller python perl lua make &&
pip install nuitka
```

### Ubuntu / Evil corporation Microsoft Windows (WSL)
```sh
sudo apt update && 
sudo apt install mingw-w64 dotnet-sdk-7.0 default-jdk nasm rustc golang-go python ruby perl lua5.3 make &&
pip install pyinstaller &&
pip install nuitka

# Extra step: 
# To install dotnet-sdk on Ubuntu you have to manually install their public key like this
wget https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb -O packages-microsoft-prod.deb && sudo dpkg -i packages-microsoft-prod.deb && rm packages-microsoft-prod.deb
sudo apt-get update && sudo apt-get install -y dotnet-sdk-7.0
```

### Termux (Android)
``` sh
pkg install -y mingw-w64 dotnet-sdk openjdk-17 rust golang nasm nuitka pyinstaller python ruby perl lua make
```

### How can I check if I have all the dependencies?

```lua
:lua require("compiler") -- To ensure compiler.nvim is loaded
:checkhealth compiler
```

### More info
* If you are on Windows but don't want to use WSL, you will need to manually install the required compilers. However, it is advised against doing so as it can be unnecessarily tedious.

* If you are on a Linux distro but it is not listed here, you can still use [compiler.nvim](https://github.com/Zeioth/compiler.nvim), but you will have to search for the package equivalents of your distro. An easy way to do this is to ask chatgpt or similar to convert the package names to your distro.

