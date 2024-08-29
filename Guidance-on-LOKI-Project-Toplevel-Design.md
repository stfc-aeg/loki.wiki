# LOKI - Guidance on Top-level Project Architecture

## Introduction
#TODO What LOKI is, the hardware it relates to, and what is already defined in the base project (use diagrams!). General concepts like what odin-control is.

## Typical Application Repository Architecture
#TODO Emphasis that these are guidelines
#TODO Emphasis that these could be different repositories, or combined together!

#TODO A top level diagram of the parts

### The LOKI Submodule
### Constraints Directory - Defining Pinouts
#TODO likely separate article, summarise and link

### Control Layer

The control layer includes the python code and any related files for an `odin-control` adapter for the application. by convention, this is created in the `./control` directory, which is where the `setup.py` is located.

Instances of adapters used to control LOKI systems should be derived from a base carrier class packaged with the LOKI core project. For more information on this, see [Guidance on odin-control Adapter Creation](./Guidance-on-Carrier-Class-Creation).

### Yocto Recipe Layer

The Yocto recipe layer is a directory that specifies how the application-specific code should be baked into the Linux image. The is combined with general layers for the hardware provided by the vendor, as well as additional layers for supporting the LOKI infrastructure. In a typical LOKI application repository, this layer is used to create recipe derived from an odin-control base recipe to install the custom adapter into the image such that resources end up in a predictable place, and everything is executed automatically.

See the main guide here: [Yocto Layer for Odin Control](./Yocto-Layer-for-Odin-Control) (this guide assumes control software is already present in the `./control` directory.

### User Interface
#TODO likely separate article, summarise and link
### Build and Configuration Files
See below.
#TODO needed?
## Examples of Different Techniques - HEXITEC-MHz vs BabyD

## Potential Boundaries of Ownership - who defines what?
#TODO For example, schematic designer defines connections to PL (**following integration guidance**), firmware engineer defines which IO / internal logic these package pins are linked to (EMIO numbers, special pins), software engineer will access these pins / interfaces via known names.
#TODO Another example would be names of the buses for I2C, numbers of select lines
#TODO These are conceptual roles that may be the same person, and vary in depth depending on the application

## Writing the Makefile
#TODO Base the structure off of an example
#TODO Justfication for choices
## Configuration Files
#TODO Why I've used two different env files
#TODO environment variables you would want to use in the configuration
#TODO How using `git describe` works, and how it doesn't
## Building the Project
#TODO How to build the project with the above
#TODO How to clean the project
#TODO Where the build artifacts end up
#TODO Quirks....
