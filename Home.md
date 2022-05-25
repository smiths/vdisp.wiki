# VDisp
Welcome to the VDisp wiki! For more information, checkout the project [README](https://github.com/smiths/vdisp/blob/main/README.md) or continue reading our [introduction to VDisp](https://github.com/smiths/vdisp/wiki#what-is-vdisp) below.

## Table of Contents
* [Getting Started with VDisp](https://github.com/smiths/vdisp/wiki#what-is-vdisp)
* [What is Geotechnical Engineering](https://github.com/smiths/vdisp/wiki#what-is-geotechnical-engineering)
* [What is VDisp](https://github.com/smiths/vdisp/wiki#what-is-vdisp)
* [Issues we would like to return to](https://github.com/smiths/vdisp/wiki#issues-we-would-like-to-return-to)

## Getting Started with VDisp
VDisp is developed using the Julia programming language. Julia is a high-level, dynamic programming language developed specifically for applications in data science/machine learning. It was made to be as simple as Python while giving users the speed of a low level language such as C/C++.
### Installing Julia (Terminal)
#### Mac
If you are on Mac and have `Homebrew`, you can simply enter the following command into your terminal:
```
brew install julia
```
> *Note*: There are *a lot* of dependencies

#### Linux
If you are on Linux, you can simply enter the following command into your terminal:
```
sudo apt-get install julia
```
### Installing Julia (Official Binaries | All Platforms)
The installation process is fairly simple. Download links can be found on the Julia [website](https://julialang.org/downloads/) with stable releases being available for all major operating systems and architectures. Make sure to *add Julia to PATH* - instructions for each OS found [here](https://julialang.org/downloads/platform/).

### Confirm Your Installation was successful
Enter the `julia` command into your terminal. If your installation was successful, you should be in the Julia terminal with no errors occuring.

### Setup VSCode
Visual Studio Code is a very powerful editor that can be used for Julia development as well. You can download VS Code [here](https://code.visualstudio.com/download). You will need an extension for Julia syntax highlighting. I recommend the `Julia` extension, that can be found [here](https://marketplace.visualstudio.com/items?itemName=julialang.language-julia). The Julia language and its built in [package manager](https://docs.julialang.org/en/v1/stdlib/Pkg/) make use of a certain type of file called a [TOML](https://toml.io/en/) (Tom's Obvious Minimal Language). Read more about how Julia uses these TOML files in our [README](https://github.com/smiths/vdisp/blob/main/README.md) file. I would recommend you install [this](https://marketplace.visualstudio.com/items?itemName=be5invis.toml) VSCode extension for TOML syntax highlighting.

### Testing VDisp
run `make test`

### Running your First Simulation Using VDisp
TODO

## What is Geotechnical Engineering
Geotechnical engineering is the study of soil behaviour under load force or soil-water interactions. For further readings, navigate to `vdisp/Resources` or follow [this link](https://github.com/smiths/vdisp/tree/main/Resources).

## What is VDisp
VDisp is a software used to simulate 1D settlement ... TODO

## Issues we would like to return to
TODO