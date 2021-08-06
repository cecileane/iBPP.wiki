1. Git clone the `iBPP` repository. Go to your terminal, and type:
```
git clone https://github.com/cecileane/iBPP.git
```

2. Navigate to the source directory: `cd iBPP/src/`

3. Compile the executable. This step will depend on your operating system:
    - For Linux users: `gcc -o ibpp -O3 bpp.c tools.c -lm`
    - For Mac users: `clang -o ibpp -O3 bpp.c tools.c -lm`
    - For Windows users, instructions can be found [here](https://github.com/cecileane/iBPP/blob/master/man/winexe.md) (thanks Carlos and Emmanuel Pavon Vazquez from UNAM!)

Note that you can get multiple warnings while compiling, but as long as the `ibpp` executable is created, then the compilation was complete (but see warning below):
```
$ ls
bpp.c       ibpp        paml.h      tools.c     treespace.c treesub.c
```

**Warning:** The code compiles, but does not work with the more recent compilers:
- works well with, for example: `gcc v5` (Linux), or `clang v7.0.2`, `clang v12.0.5` (OSX)
- compiles (an executable is produced) but doesn't work with `gcc v6.1.0` `gcc v6.5` or `gcc v7.5.0` (Unbuntu 18.04)

You can check your version of `clang` (and similarly `gcc`) with `clang --version` in the terminal. To enforce a version of the compiler (say `gcc v5`, you can do `gcc-5 -o ibpp -O3 bpp.c tools.c -lm -std=c89`.


4. Move the executable to a directory in your PATH, typically `~/bin/` to be able to run iBPP from any path: `mv ibpp ~/bin/`. 

Many new versions of Mac OS does not allow users to move files into `/usr/bin/` so you can add the path to the `ibpp` executable in your PATH by modifying the `~/.bash_profile` file. You can open this file by typing `open ~/.bash_profile`, add the line `export PATH=$PATH:/path-to/iBPP/src` and save the file. You then need to type `source ~/.bash_profile` in the terminal.

You can check that your computer can find the `ibpp` executable by typing `ibpp` in the terminal. It will open iBPP, but since you did not specify any control file, it will throw an error and request a path for the control file. You can close by typing `CTRL C` for now.