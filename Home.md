# VLSV File Format

## TODO
* Fix tables
* add figure to plugin compilation guide

## Table of Contents
* [Introduction](https://github.com/fmihpc/vlsv/wiki#introduction)
* [Compiling VLSV Library](https://github.com/fmihpc/vlsv/wiki/Compiling-VLSV-Library)
* [Compiling VisIt Plugin](https://github.com/fmihpc/vlsv/wiki/Compiling-VisIt-Plugin)
* [Data and File Format](https://github.com/fmihpc/vlsv/wiki/Data-and-File-Format)
* [Coordinate Systems](https://github.com/fmihpc/vlsv/wiki/Coordinate-Systems)
* [HOWTO: Write a Multi-domain Mesh](https://github.com/fmihpc/vlsv/wiki/HOWTO:-Write-a-Multi-domain-Mesh)
* [HOWTO: Write Multi-domain variables](https://github.com/fmihpc/vlsv/wiki/HOWTO:-Write-Multi-domain-Variables)

## Introduction

VLSV file format was created for writing domain-decomposed meshes, and variables defined on their zones, efficiently in parallel using message passing interface (MPI). Here is a list of features:
* Data written in parallel using collective MPI calls
* Parallel visualization with VisIt
* Scalability tested up to tens of millions of zones per mesh
* Multiple meshes per file
* Stretched Cartesian, Cylindrical, and Spherical coordinate systems
* Arbitrary coordinate scaling for visualization purposes (for example, from meters to Earth radii)
* User-defined axis labels and units
