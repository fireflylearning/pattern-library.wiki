Welcome to the [Firefly](http://fireflylearning.com) pattern library documentation.

## What is the pattern library?

The pattern library is a self-contained project written in [node js](https://nodejs.org/en/). It allows us to break front end code into small reusable chunks. We call these chunks **patterns** or **blocks**. These two terms are interchangeable; they both mean the same thing.

Blocks can be written in either as `.xsl` (XSLT) or `.rt` (Angular) templates.

A [Gulp](http://gulpjs.com/) process is then used to build the blocks. The pattern library comes complete with its own web interface to view and test the blocks. It will also package blocks and assets for use in Firefly.

Essentially, **the pattern library is an attempt to introduce one source of truth for all front-end code within Firefly.**  This isn't _quite_ the case, as we'll see later on, but a noble cause I'm sure you'll agree!

## Table of Contents

1. [Types of pattern (aka Blocks)](1.-Types-of-Pattern-(aka-Blocks))
2. [Folder Setup](2.-Folder-setup)
3. [Gulp commands](3.-Gulp-commands)
4. [Writing a pattern (aka Block)](4.-Writing-a-pattern-(aka-block))
5. [Wiring a pattern into Firefly](5.-Wiring-a-pattern-into-Firefly)
6. [Styling](6.-Styling)
7. [Branches](7.-Branches)