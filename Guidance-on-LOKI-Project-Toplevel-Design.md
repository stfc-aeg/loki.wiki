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

### Yocto Recipe Layer
#TODO likely separate article, summarise and link

The Yocto recipe layer is a directory that specifies how the application-specific code should be baked into the Linux image. The is combined with general layers for the hardware provided by the vendor, as well as additional layers for supporting the LOKI infrastructure. In a typical LOKI application repository, this layer is used to create recipe derived from an odin-control base recipe to install the custom adapter into the image such that resources end up in a predictable place, and everything is executed automatically.

A good example of how this can work is in the [BabyD repository](https://github.com/stfc-aeg/babyd-embedded/tree/main/meta-babyd).

1. Create the parent directories from your project root. The name `meta-<project>` is just a convention, but the other directories and files must have the same names to overlay properly.
```bash
mkdir meta-<project>
mkdir meta-<project>/conf
mkdir meta-<project>/recipes-apps
touch meta-<project>/petalinuxbsp.conf
touch meta-<project>/user-rootfsconfig
touch meta-<project>/layer.conf
```
2. Edit the main config file. `layer.conf` describes the contents of this layer as well as how it overlays. These settings should work fine, but remember to replace "<project>" with whatever your project's name is.
```conf
# layer.conf

# We have a conf and classes directory, add to BBPATH
BBPATH .= ":${LAYERDIR}"

# We have recipes-* directories, add to BBFILES
BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
	${LAYERDIR}/recipes-*/*/*.bbappend"

BBFILE_COLLECTIONS += "<project>"
BBFILE_PATTERN_<project> = "^${LAYERDIR}/"
BBFILE_PRIORITY_<project> = "9"
LAYERVERSION_<project> = "1"
LAYERSERIES_COMPAT_<project> = "zeus"
```
3. Create an odin-detector recipe instance (see [external guide]())

4. Add the recipe name to the `layer.conf` so that it will always be brought into the Linux image without being a dependency.
```conf
IMAGE_INSTALL_APPENDS = " <project>-detector"
```

5. Update your makefile (see [below](Guidance-on-LOKI-Project-Toplevel-Design/writing-the-makefile)) to include the user layer in your LOKI build.

### Control Layer
#TODO likely separate article, summarise and link
#TODO [[Zynq Control - Guidance on Carrier Class Creation]]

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
