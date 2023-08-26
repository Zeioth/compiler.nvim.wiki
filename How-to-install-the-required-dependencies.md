If you are on Linux, MacOs, or Windows (WLS), you can install all the dependencies for [compiler.nvim](https://github.com/Zeioth/compiler.nvim) with the next command.


### Arch linux
```sh
# You can use any AUR helper
paru -Syu mingw-w64 dotnet dotnet-sdk mono jdk-openjdk rust go nasm r nuitka pyinstaller python ruby perl lua dart flutter make
```

### Evil corporation Apple MacOS
```sh
brew tap dart-lang/dart flutter/flutter homebrew/cask &&
brew install mingw-w64 dotnet mono openjdk rust go nasm r pyinstaller python perl lua dart make &&
pip install nuitka && brew install --cask dotnet-sdk flutter
```

### Ubuntu / Evil corporation Microsoft Windows (WSL)
```sh
sudo apt update && 
sudo apt install mingw-w64 dotnet-sdk-7.0 mono-complete default-jdk nasm r-base rustc golang-go python ruby perl lua5.3 make &&
pip install pyinstaller &&
pip install nuitka &&
sudo snap install dart flutter --classic

# Installing dotnet-sdk on Ubuntu/WSL require these extra steps
wget https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb -O packages-microsoft-prod.deb && sudo dpkg -i packages-microsoft-prod.deb && rm packages-microsoft-prod.deb
sudo apt-get update && sudo apt-get install -y dotnet-sdk-7.0

# Installing dart and flutter on Ubuntu/WSL require these extra steps
sudo snap install dart flutter --classic

```

### Termux (Android)
``` sh
pkg install -y mingw-w64 dotnet-sdk mono openjdk-17 rust golang nasm r nuitka pyinstaller python ruby perl lua dart flutter make

# Note: If a package is not available on the termux repos, you will have to install it manually (or ignore it, if you need it).  This is likely too happen with flutter and dotnet.
```

### How can I check if I have all the dependencies?

```lua
:lua require("compiler") -- To ensure compiler.nvim is loaded
:checkhealth compiler
```

### More info
* If you are on a Linux distro but it is not listed here, you can still use [compiler.nvim](https://github.com/Zeioth/compiler.nvim), but you will have to search for the package equivalents of your distro. An easy way to do this is to ask chatgpt or similar to convert the package names to your distro.

