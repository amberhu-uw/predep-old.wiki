This will be pretty hit or miss notes for now

## Platforms

Right now, we are testing on Windows and CentOS Linux. I'd test on Mac, but I don't own one. If there's anyone interested in running our test suite (once we have one) on a mac, feel free to post an issue. CentOS is the only Linux distro I have readily available to test on, but it's not necessarily the one I want to deploy on. Similar situation here for people who could test on Debian, Ubuntu, etc.

As of 8/3/18 it builds fine on VS 2015 & 2017

## Folder Structure

Although not enforced, this guide is based around the following folder structure

[INSERT DIAGRAM HERE]

## Building

We use CMake, which generates native project build files. It's cool look it up. I can write a decent intro to using CMake if need be

If you're building on a remote system for the first time, you probably have `ccmake` which is a command line tool that emulates the GUI version of CMake, the command line argument is the build directory, so be sure to not just put in the current directory

## Parser

The parser is hand rolled, roughly based on the parser from the LLVM Kaleidoscope tutorial (I know, I know, I edited it a bunch to use _better_ style)