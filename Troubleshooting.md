Most of iBPP problems/errors come from:
- not being able to compile the executable
- files not formatted correctly

For compilation errors, we unfortunately cannot guarantee that the code can be compiled in all operating systems. Using the versions of compilers (`gcc` and `clang`) as described in the [installation steps](https://github.com/cecileane/iBPP/wiki/installation) should help.

Regarding the files, make sure to pay close attention to the format of [input files](https://github.com/cecileane/iBPP/wiki/input).
One hidden rule is that there is a hard limit on the total length of species names. When concatenated, the total length of all species names should not be larger than 60. This is because internal nodes are given names obtained by concatenating the names of their descendants.

**How to get help?** If you run into an error, the easiest way to get help is by opening a [github issue](https://github.com/cecileane/iBPP/issues). Make sure to clearly specify the problem and include a toy example of your files so that we can reproduce the error on our end.