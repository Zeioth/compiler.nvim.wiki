`fortran` is a very niche programming language, so we don't enforce users to install its dependencies. You will have to do it manually. 

## Arch linux
```sh
paru -S gcc-fortran fortran-fpm-bin
```

## Evil corporation Apple MacOS
```sh
brew install gcc && \
brew tap fortran-lang/fortran && brew install fpm
```

## Ubuntu / Evil corporation Microsoft Windows (WSL)
```sh
# fpm is not available yet, you will have to download it manually.
apt install gcc-defaults
```
## Termux (Android)
```sh
# fpm is not available yet, you will have to download it manually.
apt install gcc-default
```
## Fedora
```sh
# fpm is not available yet, you will have to download it manually.
apt install gcc-gfortran
```