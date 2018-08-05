CMake is it's own can of worms, but it works and it allows us to do cross platform development reliably. Also great LLVM integration.

## LLVM Install Location

Most important thing is hooking up your LLVM install or build directory to CMake. One of the options is `LLVM_INSTALL_PREFIX`, basically set this to the top-level director in the LLVM install location or build directory and it should be able to find the `.cmake` files if they exist. This is our goal, obviously everybody' build environment is different, so talk to us if it doesn't work, we want to help :)