# Introduction

Slipe does not actually run C# on MTA. What it does instead is it compiles the C# code you write to Lua code. It does this using an [open source C# to Lua compiler](https://github.com/yanghuan/CSharp.lua).  

This means that any C# code you write will need to be able to be executed using native Lua functions and MTA's Lua functions. So every C# method you call needs to be backed by a Lua function.

# Project layout

## Native C#
A set of C#'s classes have been implemented in Lua, these are found in the [Slipe/Lua/System](https://github.com/mta-slipe/Slipe-Core/tree/master/Slipe/Lua/System) directory of the repo. Any native C# class or method not defined there can not be called from C# code.

## MTA Functions
Besides C#'s native classes the project also has the ability to call MTA's Lua functions. These MTA functions have both a [Lua definition](https://github.com/mta-slipe/Slipe-Core/tree/master/Slipe/Lua/MTA) and an [MTA definition](https://github.com/mta-slipe/Slipe-Core/tree/master/Source/MTACore). The MTA definition of these functions is purely there for autocompletion and compilation purposes.

## MTA Wrapper classes
These native C# methods and MTA functions are combined in a object oriented C# wrapper. The goal is to be able to use these classes like you normally would any other classes in a regular C# application. Without having any of the quirks of knowing you're writing code that compiles to Lua.

The code for these wrappers are included in the [Source](https://github.com/mta-slipe/Slipe-Core/tree/master/Source) directory.

## MTA Resource
The aforementioned [Source](https://github.com/mta-slipe/Slipe-Core/tree/master/Source) directory also contains two Resource projects. These are the client and server side parts of your actual resource. This is the place to implement your gamemode / script's logic. For the purposes of this repository those projects contain random bits of code to test the wrapper's functionality.

## .slipe
In order to successfully compile the C# source code to Lua the compiler needs some additional configuration settings, all of these settings are stored in the `.slipe` file in the root directory of the project. Most of this file can be manipulated using the [Slipe CLI](https://github.com/mta-slipe/Slipe-CLI), by using the commands described in that repo's readme. The `.slipe` file is a json file, more information on the structure of that file can be found [here](https://github.com/mta-slipe/Slipe-Core/wiki/.slipe-file)



