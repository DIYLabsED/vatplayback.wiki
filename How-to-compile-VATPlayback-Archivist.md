## How to compile VATPlayback's Archivist

The Archivist is a tool for recording VATSIM data, and processing it into a single archive file.
It is written in C++, using Niels Lohmann's [library](https://github.com/nlohmann/json) for JSON parsing, and [cURL](https://github.com/curl/curl) for getting data from VATSIM's API.

<br>

### Things you need
- A C++ compiler
- Archivist source code
- Niels Lohmann's [JSON Library](https://github.com/nlohmann/json)
- [cURL](https://github.com/curl/curl)

<br>

### Setup
Note: I have not tried compiling on Linux or Mac. Tools and commands may be different.

I used [MSYS2](https://www.msys2.org/), which includes G++ (a C++ compiler) and Pacman (a package manager).
Download the installer and follow its instructions to install MSYS2.

To install Lohmann's JSON library and cURL, run the following commands in MSYS2's terminal:
- `pacman -S mingw-w64-x86_64-curl`
- `pacman -S mingw-w64-x86_64-nlohmann-json` (or `pacman -S mingw-w64-i686-nlohmann-json` if you're using an I686-architecture processor)

Clone VATPlayback's [repository](https://github.com/DIYLabsED/vatplayback/). On the `dev` branch, you should see `/src/archivist/archivist.cpp`.

<br>

### Compiling
If you're using VSCode, open the `vatplayback` folder. Pressing `CTRL` + `SHIFT` + `B` should start the build process defined in `/.vscode/tasks.json`. 

If you're using a terminal, `cd` into `/src/archivist`, and run `g++ -std=c++17 -I path-to-MSYS2\mingw64\include archivist.cpp -o archivist `. Replace `path-to-MSYS2` with the path of your MSYS2 installation.

You should now see an executable named `archivist` in `/src/archivist`.

<br>

### Errors
You may get an error saying `#include errors detected.`. In this case, check you are running MSYS2's G++ by running `g++ --version`. You should see something like:
```
g++ (Rev2, Built by MSYS2 project) 14.2.0
Copyright (C) 2024 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

If you don't see `Built by MSYS2 project`, try running your command from MSYS2's terminal, or try adding `path-to-MSYS2\mingw64\bin` (replacing `path-to-MSYS2` with the path of your MSYS2 installation) to your system's environment variables.

