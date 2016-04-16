Our build system currently supports the following compilers:

- Microsoft Visual Stuidio
- Cygwin
- MinGW
- Linux g++/clang++
- OSX clang++

We use [CMake](https://cmake.org/) to generate our project files. If you're not sure which platforms your environment supports, open a command line / terminal / shell and run `cmake --help`. To get the engine compiling and running on your platform:

1. Clone the repository
2. Make an `engine/build` folder
3. Open a command line / terminal / shell inside the build folder
4. Run CMake:
 - MSVC 32-bit: `cmake -G "Visual Studio XX YYYY" ..` where XX is your version of MSVC and YYYY is its year
 - MSVC 64-bit: `cmake -G "Visual Studio XX YYYY Win64" ..` where XX is your version of MSVC and YYYY is its year
 - Cygwin: `cmake -G "Unix Makefiles" ..`
 - MinGW: `cmake -G "MinGW Makefiles" ..`
 - Linux g++/clang++: `cmake -G "Unix Makefiles" ..`
 - OSX clang++: `cmake -G "Unix Makefiles" ..`
5. Make your project:
 - MSVC: Open the project file in `engine/build` in Visual Studio and select Build > Build Solution
 - Cygwin: Run `make`
 - MinGW: Run `mingw32-make`
 - Linux g++/clang++: Run `make`
 - OSX clang++: Run `make`
6. The executable will be placed in `engine/bin`

Troubleshooting:
- If you try to use MSVC and CMake fails, make sure you have the Visual C++ engine installed in MSVC. Try making a new Visual C++ project in MSVC and it should prompt you to install the appropriate components.