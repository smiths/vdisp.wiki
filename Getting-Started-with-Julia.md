# Julia
Julia is a dynamic, high-level programming language. While it was designed to dethrone Python and R in data science/machine learning, it still remains a general purpose language. It is designed to give users the speed of low-level languages like C/C++, while remaining as simple to understand and learn as Python. Julia achieves its speed through JIT (just-in-time) compilation at runtime using `LLVM` framework.
> *"Julia is a high-level, dynamic programming language, designed to give users the speed of C/C++ while remaining as easy to use as Python"* - from [article](https://www.freecodecamp.org/news/learn-julia-programming-language/). This page will serve as a guide to the first steps in anyone's journey of learning Julia. 

### Why Julia?
Why bother learning a whole new programming language when you are already very comfortable with Python? This is a question I was asking myself prior to beginning this project. I knew Python had a much larger community, more 3rd party libraries, more support, more tutorials - the list goes on. I was ready to completely rule out the use of Julia. After some thorough research, I found out that Julia is a much faster language thanks to its *JIT* compilation. It has great built in functions for linear algebra - no need to import numpy! - and makes great use of available resources like multiple cores. The key point of deciding on using Julia however was its ability to call on subroutines from other languages including `FORTRAN`, `C` and `Python`!

## Table of Contents
* [Great Resources](https://github.com/smiths/vdisp/wiki/Getting-Started-with-Julia#great-resources)
* [Installation](https://github.com/smiths/vdisp/wiki/Getting-Started-with-Julia#installation)
* [Execution](https://github.com/smiths/vdisp/wiki/Getting-Started-with-Julia#execution)
* [Variables](https://github.com/smiths/vdisp/wiki/Getting-Started-with-Julia#variables)
* [Arithmetic](https://github.com/smiths/vdisp/wiki/Getting-Started-with-Julia#arithmetic)
* [Strings and Chars](https://github.com/smiths/vdisp/wiki/Getting-Started-with-Julia#strings-and-chars)
* [Functions](https://github.com/smiths/vdisp/wiki/Getting-Started-with-Julia#functions)
* [Modules](https://github.com/smiths/vdisp/wiki/Getting-Started-with-Julia#modules)
* [Documentation](https://github.com/smiths/vdisp/wiki/Getting-Started-with-Julia#documentation)
* [More Advanced Topics](https://github.com/smiths/vdisp/wiki/Getting-Started-with-Julia#more-advanced-topics)

## Great Resources
Learning a new programming language can be tricky, but the following are great resources to aid in your process of learning Julia.
* [Official Julia Getting Started Guide](https://docs.julialang.org/en/v1/manual/getting-started/)
* [Julia Tutorial on Youtube](https://youtu.be/sE67bP2PnOo) (I *strongly* recommend watching this video)
* [Julia Data Science Basic Full Course](https://youtu.be/lwj-1mclq0U)
* [Julia Inheritance](https://youtu.be/nkSuEkmsB28)

## Installation
Detailed installation instructions can be found on the [wiki homepage](https://github.com/smiths/vdisp/wiki#getting-started-with-vdisp).

### Terminal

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

### Official Binaries

The installation process is fairly simple. Download links can be found on the Julia [website](https://julialang.org/downloads/) with stable releases being available for all major operating systems and architectures. Make sure to *add Julia to PATH* - instructions for each OS found [here](https://julialang.org/downloads/platform/).

### Confirm Your Installation was successful

Enter the `julia` command into your terminal. If your installation was successful, you should be in the Julia terminal with no errors occuring.

## Execution
Julia files are specified with the `.jl` file extension. To compile and execute a Julia file, type the following in the command line:
```
julia [filename]
``` 
> *Note*: if file is not in current working directory you must include the relative path
Passing in command line arguments can be achieved just as easily:
```
julia [filename] arg1 arg2 ...
``` 

## Variables
Like in Python, Julia allows for variables to be declared with implicit types. For example, `x = 5`, `y = "Hello, World!"`, `n = [1, 3, 4]` are all valid declarations. The basic integer and floating point types in Julia are `Int8`, `Int16`, `Int32`, `Int64`, `Int128`, `UInt8`, `UInt16`, `UInt32`, `UInt64`, `UInt128`, `Float16`, `Float32` and `Float64` where `Int` represents a signed integer, `UInt` represents an unsigned integer, `Float` represents a floating point number and the numbers after prefix represent their size in bits. For more info on variables in Julia, visit the [Getting Started](https://docs.julialang.org/en/v1/manual/integers-and-floating-point-numbers/) page in the Julia documentation.

## Arithmetic
Arithmetic operations are just as you'd expect, with some interesting unary prefix operators that you can read more about [here](https://docs.julialang.org/en/v1/manual/mathematical-operations/). Comparisons are also very straightforward except the fact Julia gives them the power to be chained arbitrarily - read more [here](https://docs.julialang.org/en/v1/manual/mathematical-operations/#Numeric-Comparisons). Numeric conversions also work similar to that of Python, with a list of functions available [here](https://docs.julialang.org/en/v1/manual/mathematical-operations/#Numerical-Conversions). Just below those conversions, you can find a list of all the useful mathematical functions built into Julia.

## Strings and Chars
The type `Char` in Julia is 32 bits and can represent any Unicode character in UTF-8 encoding. The type `String` in Julia represents a finite sequence of these Chars. Like Java, these Strings are immutable. String *slicing* and indexing works very similarly to Python - read more [here](https://docs.julialang.org/en/v1/manual/strings/#String-Basics). The key feature the Julia brings to the table is the concept of **triple-quoted string literals** which allow you to define a String over multiple lines of code - read more [here](https://docs.julialang.org/en/v1/manual/strings/#Triple-Quoted-String-Literals). Julia of course supports *regular expressions*, the details of which can be found [here](https://docs.julialang.org/en/v1/manual/strings/#man-regex-literals).

## Functions
Functions in Julia can be defined through one of two main ways: 
```
function f(x, y)
   x + y
end

f(x,y)=x+y
```
> Both function declarations are equivalent
#
The first is the conventional way, using the `function` keyword, and the second is a more compact form. Interestingly, function names can be any unicode character. `∑(x,y) = x + y` is valid syntax.

You may explicitly type functions. For example, `function f(x, y)::Int64`. You may also explicitly type parameters. For example, `function f(x::Int64, y::Int64)`.  Anonymous functions are also possible through Lambda expressions, like `x -> x^2 + 2x - 1` - most commonly used when other functions take in functions as input (Julia has functional programming capabilities!). Arguments can be given default values and can be named just like in Python. Read more about the details of functions in Julia [here](https://docs.julialang.org/en/v1/manual/functions).

## Modules
Modules are used to organize your Julia code into separate units. Each module has a name, and defines its own *exports* and *imports*. *Exports* are what other modules that use this module can call. They are specified with the `export` keyword. *Imports* are all the modules being imported and used in this module. There are two keywords for importing other modules, `using` and `import`. To read about the differences of those two keywords, or any other info on modules in Julia, follow [this link](https://docs.julialang.org/en/v1/manual/modules/).

## Documentation
Julia provides developers with built-in support for documenting functions, types and other objects. Any string appearing right before(no empty line between) and object will be interpreted as a *docstring*. These documentations are interpreted as markdown text through the `Markdown` standard library (see [here](https://docs.julialang.org/en/v1/stdlib/Markdown/#markdown_stdlib) for documentation). For more info on how to document your code and how to access your documentation, check out the [Julia Documentation Page](https://docs.julialang.org/en/v1/manual/documentation/).

## More Advanced Topics
After having reviewed the fundamentals of Julia, and familiarizing yourself with its similarities and differences to languages you already know, you are ready to step into more advanced topics like Julia's [Multi-Threading capabilities](https://docs.julialang.org/en/v1/manual/multi-threading/) or [Networking](https://docs.julialang.org/en/v1/manual/networking-and-streams/). The [Getting Started Guide](https://docs.julialang.org/en/v1/manual/getting-started/) breaks down the learning of Julia into different topics, and is the best resource for studying these advanced topics in-depth.