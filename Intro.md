[Back](https://github.com/Acry/ncc/wiki)

Basically, ncc is a tool designed to provide static program analysis
data of C source code with GNU-Building Stack.

That is program flow and usage of variables.

It helps with statically program analysis, Code Review and Refactoring.

Why?
Some big programs out there are by default obfuscated, either due to extreme size, programming style, hacks upon hacks and other crazyness.

In order to do program analysis correctly, there has to be compilation of expressions, and thus ncc is really a compiler (supporting zero architectures).

At the same time, ncc is small and easy to understand so you can hack it and add custom features and extensions at any stage of the compilation, to match what you expect and consider useful as output.

Most common GNU extensions are supported and there has been an effort be practically useful in the GNU system (which is not easy because the GNU system is very gcc-friendly).

The goal is to be able to replace 'ncc' in Makefiles and work with the big
open source projects.

[Get ncc](https://github.com/Acry/ncc/wiki/fetch-ncc)