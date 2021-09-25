# pathbuilder documentation!

## Introduction
Pathbuilder is a tool for openSCAD that make the creation of complex 2D shapes easier with a syntax similar to the one used for svg path. Pathbuilder supports the complete svg command set (except arc not complete yet)  and several extra commands to make the creation of 2d shapes as easy as possible.

Insert filets or Chamfers at any point. Set the current angle and extend a line with the forward command to a set distance or up to a line or poly line.

Typically the svg path syntax is represented in a single string.

With pathbuilder there are two ways to use the command set. All commands in a single sting or a chain of commands.

As a single string you can litterally take the path from a .svg file and use it as is.

However the power of openSCAD  is of course in its parametric design capabilities. It is possible of course to use the str command from openSCAD to construct a path string

But you can also call all the pathbuilder commands directly in your code. These commands are chained and a polygon is drawn at the end of the command sequence. You can pass in your parameters directly into pathbuilder commands as they are normal openSCAD modules.

Each method has its own benefits. The command string is able to return either a point list or a shape depending how the string is passed to pathbuilder.

A point list as output has the benefit that the list can be used and manipulated as deskredt. Module based commands can not return a value so they always produce a polygon at the end.

:list: stuff