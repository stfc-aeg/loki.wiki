# LOKI - Guidance on Top-level Project Architecture

## Introduction
#TODO What LOKI is, the hardware it relates to, and what is already defined in the base project (use diagrams!). General concepts like what odin-control is.

## Typical Application Repository Architecture

#TODO A top level diagram of the parts

### The LOKI Submodule

### Constraints Directory - Defining Pinouts
#TODO likely separate article, summarise and link

### Control Layer

The control layer includes the python code and any related files for an `odin-control` adapter for the application. By convention, this is created in the `./control` directory, which is where the `setup.py` is located. There are alternative options here: for example, the HEXITEC-MHz LOKI project builds its control instance from a separate repository completely.

Instances of adapters used to control LOKI systems should be derived from a base carrier class packaged with the LOKI core project. For more information on this, see [Guidance on odin-control Adapter Creation](./Guidance-on-Carrier-Class-Creation).

### Yocto Recipe Layer

The Yocto recipe layer is a directory that specifies how the application-specific code should be baked into the Linux image. The is combined with general layers for the hardware provided by the vendor, as well as additional layers for supporting the LOKI infrastructure. In a typical LOKI application repository, this layer is used to create recipe derived from an odin-control base recipe to install the custom adapter into the image such that resources end up in a predictable place, and everything is executed automatically.

See the main guide here: [Yocto Layer for Odin Control](./Yocto-Layer-for-Odin-Control) (this guide assumes control software is already present in the `./control` directory, or elsewhere in some repository.

### User Interface
#TODO likely separate article, summarise and link

## Writing the Makefile
#TODO Base the structure off of an example
#TODO Justfication for choices

Create `Makefile` in the top level of the repository, using the following example:
```make
LOKI_DIR=./loki/

# Include project autoconf params here:

# Any machine-specific params (such as the Yocto tmpdir) should be in machine.env
# This file will be ignored by git.
ifneq (,$(wildcard ./machine.env))
        include machine.env
        export
endif

# Any repo-specific params (such as nested directories) should be in repo.env
# This file will be included in the repo
ifneq (,$(wildcard ./repo.env))
        include repo.env
        export
endif

# Run the configuration using the autoconf params
include ${LOKI_DIR}/config.mk

block_design=./loki/design/block_design/zusys_bd.tcl

constraints_src_dir=$(shell pwd)/garud-constraints/
constraints_filename=_l_garud-constraints.xdc
constraints_dst_dir=${LOKI_DIR}/design/constraints/${platform_module_shortname}/

.PHONY: all os hardware software project

${constraints_dst_dir}/${constraints_filename}: loki-configure-hw ${constraints_src_dir}/${constraints_filename}
        $(info Adding project constraints from ${constraints_src_dir}/${constraints_filename} to ${constraints_dst_dir}/${constraints_filename} as a symlink)

        # Using a symlink works because it will simply create it if it does not exist. The timestamp will be based on the
        # file it points to, which doesn't matter; the times being identical will just mean that if the symlink exists and
        # points to something, it will not be re-created.
        $(shell ln -s -f ${constraints_src_dir}/${constraints_filename} ${constraints_dst_dir}/${constraints_filename})

        $(info $(shell ls -lah ${constraints_dst_dir}${constraints_filename}))

project: loki-configure-hw ${constraints_dst_dir}/${constraints_filename}
        # Instead of actually building the hardware, just make the project in Vivado and stop
        $(MAKE) -C ${LOKI_DIR} project

hardware: project
        $(MAKE) -C ${LOKI_DIR} hardware

software: loki-configure-sw hardware
        $(MAKE) -C ${LOKI_DIR} software

os: loki-configure-os software
        $(MAKE) -C ${LOKI_DIR} os

mostlyclean:
        $(MAKE) -C ${LOKI_DIR} mostlyclean

clean:
        $(MAKE) -C ${LOKI_DIR} clean

distclean:
        $(MAKE) -C ${LOKI_DIR} distclean

clobber:
        $(MAKE) -C ${LOKI_DIR} clobber
```

Ensure that:
- The `constraints_src_dir` and `constraints_filename` match the constraints location for your project.

## Repository Configuration Files
#TODO Why I've used two different env files
#TODO environment variables you would want to use in the configuration
#TODO How using `git describe` works, and how it doesn't

## Building the Project
#TODO How to build the project with the above
#TODO How to clean the project
#TODO Where the build artifacts end up
#TODO Quirks....


## Examples of Different Techniques - HEXITEC-MHz vs BabyD