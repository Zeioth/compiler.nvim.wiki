`fortran` is a very niche programming language, so we don't enforce users to install its dependencies. You will have to do it manually. 

## Arch linux
```sh
paru -S gcc-fortran fortran-fpm-bin
```

## Evil corporation Apple MacOS
```sh
brew install --cask simply-fortran && \
brew tap fortran-lang/fortran && \
brew install fpm 
```

## Ubuntu / Evil corporation Microsoft Windows (WSL)
```sh
# fpm is not available yet, you will have to download it manually.
apt install flang
```
## Termux (Android)
```sh
# fpm is not available yet, you will have to download it manually.
apt install flang
```
## Fedora
```sh
# fpm is not available yet, you will have to download it manually.
apt install flang
```