You can install all the dependencies with the next commands.

- [arch](#arch-linux)
- [macos](#evil-corporation-Apple-MacOS)
- [ubuntu and windows](#ubuntu--evil-corporation-microsoft-windows-wsl)
- [android](#termux-android)
- [checking you did it well](#checking-you-did-it-well)

### Arch linux
```sh
# You can use any AUR helper
paru -S --needed "mingw-w64-gcc" "dotnet-runtime" "dotnet-sdk" "aspnet-runtime" "mono" "jdk-openjdk" "dart" "kotlin" "elixir" "npm" "nodejs" "typescript" "make" "go" "nasm" "r" "nuitka" "python" "ruby" "perl" "lua" "pyinstaller" "swift-language"
```

### Evil corporation Apple MacOS
```sh
brew tap dart-lang/dart flutter/flutter homebrew/cask && brew install mingw-w64 dotnet mono openjdk rust go nasm r pyinstaller python perl lua dart kotlin elixir node typescript swift make && pip install nuitka && brew install --cask dotnet-sdk flutter
```

### Ubuntu / Evil corporation Microsoft Windows (WSL)
```sh
sudo apt update && sudo apt install mingw-w64 dotnet-sdk-7.0 mono-complete default-jdk nasm r-base rustc golang-go python ruby perl lua5.3 kotlin elixir nodejs npm make && sudo npm install -g typescript && pip install && pip install nuitka && sudo snap install dart flutter --classic && wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh && chmod +x ./dotnet-install.sh && ./dotnet-install.sh && rm -f ./dotnet-install.sh && wget https://swift.org/builds/swift-5.5-release/ubuntu2004/swift-5.5-RELEASE/swift-5.5-RELEASE-ubuntu20.04.tar.gz && tar -xzf swift-5.5-RELEASE-ubuntu20.04.tar.gz && sudo mv swift-5.5-RELEASE-ubuntu20.04 /opt/swift && export PATH=/opt/swift/usr/bin:"${PATH}"
```

### Termux (Android)
``` sh
pkg install -y clang binutils openjdk-17 rust golang nasm python ruby perl lua53 dart kotlin make elixir nodejs mono swift && npm install -g typescript && pip install nuitka
```
You will have to manually install flutter, r, and dotnet as there is currently no termux package for them.

### Checking you did it well

```lua
:lua require("compiler") -- To ensure compiler.nvim is loaded
:checkhealth compiler
```

### More info
* If you are on a Linux distro but it is not listed here, you can still use [compiler.nvim](https://github.com/Zeioth/compiler.nvim), but you will have to search for the package equivalents of your distro. An easy way to do this is to ask chatgpt or similar to convert the package names to your distro.

### The list of shame
Certain distros don't ship certain packages (yet). So you won't be able to use those compilers unless you find a way install them manually.

| OS     | missing packages   |
|--------|--------------------|
| Ubuntu | pyinstaller, swift |
