# LME

![GitHub stars](https://img.shields.io/github/stars/Simit6155/LME?style=for-the-badge&logo=github)
![GitHub forks](https://img.shields.io/github/forks/Simit6155/LME?style=for-the-badge&logo=github)
![GitHub issues](https://img.shields.io/github/issues/Simit6155/LME?style=for-the-badge&logo=github)
![Last commit](https://img.shields.io/github/last-commit/Simit6155/LME?style=for-the-badge&logo=github)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

## About

LME (Luna Machine Executable) is a small compiler I wrote in C++ to learn how compilers work.

It takes a `.lme` file containing something like:

```
cik 42;
```

and compiles it into a Linux executable. When you run it, the program exits with code `42`.

`cik` means exit in Turkish. It's currently the only command in the language.

## How it works

The compiler has three main parts:

- **Tokenizer:** Splits the source code into tokens.
- **Parser:** Takes the tokens and builds a parse tree.
- **Generator:** Generates x86-64 assembly from the tree.

After generating the assembly, the compiler uses NASM and LD to create an executable called `out`.

## Requirements

- C++ compiler (g++)
- CMake
- NASM
- LD (binutils)
- Linux or WSL on x86-64

On Ubuntu/WSL:

```bash
sudo apt update
sudo apt install build-essential cmake nasm
```

## Quick test

You can get the prebuilt binary and `test.lme` from the [Releases](../../releases) page.

Make sure NASM and LD are installed.

```bash
chmod +x luna
./luna test.lme
./out
echo $?
```

Output:

```
42
```

## Building from source

```bash
git clone https://github.com/Simit6155/LME.git
cd LME

mkdir build
cd build
cmake ..
make
```

Go back to the project folder and compile the test file:

```bash
cd ..
./build/luna test.lme
./out
echo $?
```

## Writing your own program

Create a file called `myprogram.lme`:

```
cik 7;
```

Compile and run it:

```bash
./build/luna myprogram.lme
./out
echo $?
```

Output:

```
7
```


## Current state

Right now the only supported syntax is:

```
cik <number>;
```

There are no variables, functions, loops or arithmetic operations yet.

I mainly made this project because I wanted to understand how a compiler takes source code and turns it into an actual executable.

## License

[MIT](LICENSE)
