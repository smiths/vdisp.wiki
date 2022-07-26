# VDisp
Welcome to the VDisp wiki! For more information, checkout the project [README](https://github.com/smiths/vdisp/blob/main/README.md) or continue reading our [introduction to VDisp](https://github.com/smiths/vdisp/wiki#what-is-vdisp) below.

## Table of Contents
* [Getting Started with VDisp](https://github.com/smiths/vdisp/wiki#what-is-vdisp)
* [What is Geotechnical Engineering](https://github.com/smiths/vdisp/wiki#what-is-geotechnical-engineering)
* [What is VDisp](https://github.com/smiths/vdisp/wiki#what-is-vdisp)
* [Issues we would like to return to](https://github.com/smiths/vdisp/wiki#issues-we-would-like-to-return-to)

## Getting Started with VDisp
VDisp is developed using the Julia programming language. Julia is a high-level, dynamic programming language developed specifically for applications in data science/machine learning. It was made to be as simple as Python while giving users the speed of a low level language such as C/C++.

### Installing Julia
Detailed installation instructions can be found in [this section](https://github.com/smiths/vdisp/wiki/Getting-Started-with-Julia#installation) of our *Getting Started With Julia* page.

### Setup VSCode (for future developers and possible contributors)
Visual Studio Code is a very powerful editor that can be used for Julia development as well. You can download VS Code [here](https://code.visualstudio.com/download). You will need an extension for Julia syntax highlighting. I recommend the `Julia` extension, that can be found [here](https://marketplace.visualstudio.com/items?itemName=julialang.language-julia). The Julia language and its built in [package manager](https://docs.julialang.org/en/v1/stdlib/Pkg/) make use of a certain type of file called a [TOML](https://toml.io/en/) (Tom's Obvious Minimal Language). Read more about how Julia uses these TOML files in our [README](https://github.com/smiths/vdisp/blob/main/README.md) file. I would recommend you install [this](https://marketplace.visualstudio.com/items?itemName=be5invis.toml) VSCode extension for TOML syntax highlighting.

### Running your First Simulation Using VDisp

#### Mac/Linux

For systems with the `make` tool installed, the `Makefile` contained in the home directory makes program execution very simple. For first-time setup, run `make precompile`. This will set up the Julia dependencies required to run VDisp on your system. Now you can execute `make` or `make run` to run VDisp. There is also a `make debug` rule, which provides more info in the terminal.

> Note: The first time running VDisp will take longer than normal to execute

### Testing VDisp

run `make test`

## What is Geotechnical Engineering
Geotechnical engineering is the study of soil behaviour under load force or soil-water interactions. For further readings, navigate to `vdisp/Resources` or follow [this link](https://github.com/smiths/vdisp/tree/main/Resources).

## What is VDisp
VDisp is a software used to simulate 1D settlement ... TODO

## Issues we would like to return to
TODO