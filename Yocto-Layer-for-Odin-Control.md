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
mkdir recipes-apps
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