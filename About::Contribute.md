# To Contribute:

This project is developed using the JetBrains CLion IDE. Most builds are tested on a MacBook running macOS 10.11 or a Dell Precision desktop workstation running Ubuntu 16.04 LTS, using either gcc or clang. It is recommended that you download clang also (Download at https://www.jetbrains.com), in order to gain full compatibility.

The entire project can be compiled using [CMake](http://cmake.org). To build, create a new directory in the project root directory, `cd` to the new directory, and type `cmake ../`. After that, go back to the project root, and type in `make && make install`.