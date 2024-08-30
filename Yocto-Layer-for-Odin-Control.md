# Creating a Yocto Layer for an application Odin-Control Instance

## Creating the Yocto Layer

The Yocto recipe layer is a directory that specifies how the application-specific code should be baked into the Linux image. The is combined with general layers for the hardware provided by the vendor, as well as additional layers for supporting the LOKI infrastructure. In a typical LOKI application repository, this layer is used to create recipe derived from an odin-control base recipe to install the custom adapter into the image such that resources end up in a predictable place, and everything is executed automatically.

A good example of how this can work is in the [BabyD repository](https://github.com/stfc-aeg/babyd-embedded/tree/main/meta-babyd).

1. Create the parent directories from your project root. The name `meta-<project>` is just a convention, but the other directories and files must have the same names to overlay properly.
```bash
mkdir meta-<project>
cd meta-<project>
```

```bash
mkdir conf
touch conf/petalinuxbsp.conf
touch conf/user-rootfsconfig
touch conf/layer.conf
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
3. Create an odin-detector recipe instance (see [Creating a Recipe for an Odin-Control Instance](#creating-a-recipe-for-an-odin-control-instance)), by convention called `<project>-detector`.

4. Add the recipe name to the `layer.conf` so that it will always be brought into the Linux image without being a dependency.
```conf
IMAGE_INSTALL_APPENDS = " <project>-detector"
```

5. Update your repository environment file to include the location of the new user layer (see [Repository Configuration Files](Guidance-on-LOKI-Project-Toplevel-Design#repository-configuration-files) for more information). In `repo.env`:
```conf
yocto_user_layer_0=$(shell pwd)/meta-<project>
```

## Creating a Recipe For an Odin-Control Instance
An instance of `odin-control` is the combination of `odin-control` adapter(s), configuration files(s), sequences for `odin-sequencer` (optional) any other supporting files.
To make this easier -and to standardise installation locations- a base recipe from which application-specific recipes can be derived has been created.
This means that everything to do with automatically starting the process, system outputs and static resource target locations are all handled.

This guide assumes that you have already created an `odin-control` adapter for your project, and that it is present in the repository's `/control` directory, or is in another known repository.

### Basic File Structure
The recipe must be created inside a subdirectory `recipes-apps` in the user layer. This step takes place assuming the user is CD'ed into `/meta-<project>/`
```bash
mkdir recipes-apps
mkdir recipes-apps/detector
cd recipes-apps/detector
```

Create a directory for any files that the recipe will need to import later:
```bash
mkdir files
```

Create the recipe file itself (update the name to match your project):
```bash
touch <project>-detector.bb
```

### Adding the Control Source
If your control code is in 