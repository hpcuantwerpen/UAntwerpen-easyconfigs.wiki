# UAntwerp-developed modules

## Buildtools

This module bundles a number of useful tools for building software. We update it everytime a new build set / foss/Intel toolchain is started and name it <year>[a|b] in analogy to the toolchains being installed. This ensures sufficiently frequent updates of the build tools while avoiding having too many modules that are only useful to a limited number of users.

The module files have extensive documentation on the included tools so that module keyword allows users to find out that they should use buildtools instead of, e.g., CMake.

We simply compile these tools with the system compiler and against the system libraries to make them as toolchain independent as possible.