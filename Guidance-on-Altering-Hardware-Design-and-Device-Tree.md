# LOKI - Guidance on Altering Hardware Design

- [Summary](#summary)
- [Changing Constraints](#changing-constraints-pinouts)
- [Adding Custom Hardware](#adding-custom-hardware)
- [Modifying the LOKI Device Tree](#modifying-the-loki-device-tree)
- [Software Drivers for Custom IP](#software-drivers-for-custom-ip)

## Summary
#TODO What you might need to do- nothing, pinmaps, even custom firmware
## Changing Constraints (Pinouts)
#TODO
## Adding Custom Hardware
#TODO
## Modifying the LOKI Device Tree
Much of the device tree is auto-generated when you add IP to the hardware design (it is imported and processed by the PetaLinux tools from the XSA file).
Therefore, in the first instance try building the project without further modification to see what appears automatically (check the `loki/os/petalinux-custom/images/linux/system.dts` file after a completed build.

However, you may still want to add nodes to provide additional configuration.
One common reason for this is to **add custom pin names to AXI GPIO**.

### Step 1 - Create a new device tree appending recipe, and a custom DTS Include file
The device tree is compiled by PetaLinux, and much of its configuration is either automatic based on information from the XSA, or from information in the core LOKI layer.
You will be adding information to the tree, and slightly modifying the recipe with a `.bbappend` file, which simply adds on to the original.

Create the new recipe in this specific location:
```bash
mkdir $YOURLAYERPATH/recipes-bsp/
mkdir $YOURLAYERPATH/recipes-bsp/device-tree
touch $YOURLAYERPATH/recipes-bsp/device-tree/device-tree.bbappend
mkdir $YOURLAYERPATH/recipes-bsp/device-tree/files
```

Now, create a file that will contain your modifications to the device tree. This example will be for modifying a pin name.
```bash
touch $YOURLAYERPATH/recipes-bsp/device-tree/files/custom-pins.dtsi
```

Now we can populate the contents of the append file to include this DTSI (DTS include) file.
```conf
# Contents of device-tree.bbappend
FILESEXTRAPATHS_prepend := "${THISDIR}/files:"

SRC_URI += "file://custom-pins.dtsi \
            "

do_configure_append() {
    # Add an include line to the base device tree for our extra definition
    sed -i '2i /include/ "custom-pins.dtsi"' ${WORKDIR}/system-user.dtsi
}
```

> [!NOTE]
> This line will include the custom DTSI file after the main system one, meaning the modifications in the LOKI DTSI will be applied **after** it, and as such will override it.
> 
> To apply your changes last and override *everything* otherwise generated, use this line instead:
> `sed -i -e  '$a/include/ "<YOUR FILENAME HERE>"' ${WORKDIR}/system-user.dtsi`

### Step 2 - Add the Device Tree Modification
The new `.dsti` file will allow you to modify the device tree using the standard DTS include rules. Note that this will be based on a tree you might not have seen, so it is easier if you have already compiled and checked the contents of the `system.dts` output file to get an idea of what to expect.

In this example, we have a new AXI GPIO peripheral that will appear under the `amba_pl@0` node, and we know it will appear with a node named `gpio@80010000`.
Therefore, we can create our new addon field `gpio-line-names`, which will sit alongside any automatically generated fields from the processing:

```conf
/ {
  amba_pl@0 {
     gpio@80010000 {
       gpio-line-names = "TEST_PIN_1","TEST_PIN_2","TEST_PIN_3";
     };
```

This will name the first three pins on the bus.

The first and last lines are very important.
Any contents in this file goes between `/ {` on the first line and `};` on the last.

> [!WARNING]
> The location in the tree is very important and can change. For example, old systems using the 2020 tools often placed the GPIO peripheral under `/amba_pl` or `amba`. In 2023 it has been found to end up in `/axi`.
> 
> The best way to discover where to put your modifications is to **look at the output tree of your system first**, either the `.dts` file created during the build or by using the SYSFS on a booted system at `/sys/firmware/devicetree/base/<path>`.

### Step 3 - Build the Image
Use `make` as normal to build the image.
When it is done, you can check the output text device tree file at `loki/os/petalinux-custom/images/linux/system.dts`, where the modifications you have made should appear.

When the image is loaded onto a board, you should be able to see your modifications:
```bash
# gpioinfo
gpiochip0 - 32 lines:
        line   0: "TEST_PIN_1"       unused input active-high
        line   1: "TEST_PIN_2"       unused   input  active-high
        line   2: "TEST_PIN_3"       unused   input  active-high
```

## Software Drivers for Custom IP
The structure of the IP information received from the hardware build is as follows:
```bash
.
├── data
│   ├── fw_sw_mux.mdd
│   └── fw_sw_mux.tcl
└── src
    ├── fw_sw_mux.c
    ├── fw_sw_mux.h
    ├── fw_sw_mux_selftest.c
    └── Makefile
```

These files do not require manual import; they will be included in the XSA hardware export, and will be imported into the PetaLinux build automatically (to `hw-description/drivers/`).

### Device Tree Modifications

Without any further intervention, the device tree eventually compiled will already include entries for the IP include in the hardware design like this:
```properties
fw_sw_mux@80050000 {
	clock-names = "s00_axi_aclk";
	clocks = <0x03 0x47>;
	compatible = "xlnx,fw-sw-mux-1.1";
	reg = <0x00 0x80050000 0x00 0x10000>;
	xlnx,s00-axi-addr-width = <0x04>;
	xlnx,s00-axi-data-width = <0x20>;
	phandle = <0x80>;
};
```
*Note the `compatible` string*

To expose this to userspace, it is typical to use UIO ('Userspace IO').
For this to work, the device must be initialised as a UIO device, which requires a change to the `compatible` string in the DTSI device tree input file in the PetaLinux build.

In addition, the UIO system needs to be enabled in the PetaLinux kernel configuration (this was actually already the case), and an additional line needs adding to the bootargs, which are also in the DTSI file:

```properties
/ {
  chosen {
    bootargs = "earlycon clk_ignore_unused   uio_pdrv_genirq.of_id=generic-uio";
    xlnx,eeprom = &eeprom;
  };
};

&fw_sw_mux_0 {
  compatible = "generic-uio";
};
  
&fw_sw_mux_1 {
  compatible = "generic-uio";
};
```

The `compatible` string must be changed for every instance of the IP.
This will fail if the IP was not included in the hardware design.

> [!INFO]
> The name of the block (e.g. `fw_sw_mux_0`) matches the name of the IP block in Vivado. If you have a name that is not found in the hardware design, the OS build will fail at the point it tries to compile the device tree.

This will result in an updated final device tree:
```properties
fw_sw_mux@80050000 {
	clock-names = "s00_axi_aclk";
	clocks = <0x03 0x47>;
	compatible = "generic-uio";
	reg = <0x00 0x80050000 0x00 0x10000>;
	xlnx,s00-axi-addr-width = <0x04>;
	xlnx,s00-axi-data-width = <0x20>;
	phandle = <0x80>;
};
```
### Probing UIO Devices
Once UIO devices are set up, they will appear in the system under `/dev/uioN`.

To find out more information about each device (for example, which IP it is associated with), you can use the SYSFS:
```bash
root@petalinux-custom: ~ # cat /sys/class/uio/uio0/name  
fw_sw_mux
root@petalinux-custom: ~ # cat /sys/class/uio/uio0/maps/map0/
addr    name    offset  size
root@petalinux-custom: ~ # cat /sys/class/uio/uio0/maps/map0/*
0x0000000080040000
fw_sw_mux@80040000
0x0
0x0000000000010000
```

### Digilent's PWM as an Example - C Drivers
Digilent produces a firmware called `PWM`, which can be found [here](https://github.com/Digilent/Petalinux-Arty-Z7-20/tree/master/Arty-Z7-20/project-spec/hw-description/drivers/PWM_v1_0) with the corresponding `data` and `src` directories build into their system.
Remember that this does not require manual import- it will have appeared from the XSA import.

The entry in the device tree (same repo) DTSI is:
```properties
&PWM_0 {
	compatible = "generic-uio";
};
```

The recipe, which can be found [here](https://github.com/Digilent/digilent-apps/tree/ccb954d4f2d8e81350f35317097da682d7fa886b/libpwm) installs a library from the separate Digilent [libpwm repository](https://github.com/Digilent/libpwm/tree/master), which implements control **using UIO**.
As is mentioned in the README, this relies on the use of `libuio`, and requires that the person using the driver knows the correct UIO number and UIO map number.

### Python UIO Drivers
Once the UIO device has been installed, it can be accessed in userspace.
To do this in the LOKI project, drivers are being written using the [py-uio](https://github.com/mvduin/py-uio) module.
This modules allows for the easy access to device registers, which can be mapped with the use of `ctypes` structures.
For example, for the `fw_sw_mux`:

```python
from uio.utils import fix_ctypes_struct
from ctypes import c_uint8, c_uint16, c_uint32

@fix_ctypes_struct
class _fw_sw_mux_Cfg( ctypes.Structure):
    _fields_ = [
        ("REG0", c_uint32),
        # 1 bit per output, 32 bits. 0 is Software control, 1 is firmware control.

        ("REG1", c_uint32),
        # Reserved

        ("REG2", c_uint32),
        # Reserved

        ("REG3", c_uint32),
        # Reserved
    ]
```

These fields can then be mapped onto a UIO device:

```python
from uio.device import Uio

class fw_sw_mux():
    def __init__(self, path):
        uio_device = Uio(path)
        self.cfg = uio_device.map(_fw_sw_mux_Cfg)
```

From here, the fields can be directly written and read.
For instantiation, you need only the UIO number of the device.

In this example, you could instantiate the driver and set the value of the register 0 like so:
```python
FSM = fw_sw_mux('/dev/uio0')
FSM.cfg.REG0 = 0xFEED
```

From here, it is trivial to build up further layers of the driver with more advanced functionality.
When operating on parts of registers rather than the full value, read-modify-write processes will be needed.

> [!TIP]
> **You can also nest structures.**
> 
> This can be useful if your register map includes several repeated parts for different 'channels'.
> For example, if the end of the above register map then had a repeating set of paired registers, you could define the pair:
> ```python
> @fix_ctypes_struct
> class _settings_pair( ctypes.structure):
>     _fields_ = [
>         ("pair_reg0", c_uint32),
>         ("pair_reg1", c_uint32),
>     ]
> ```
> Then include a number of these in the original map:
> ```python
>     _fields_ = [
>         ...
>         ("channels", _settings_pair * 5),
>         ...
>     ]
> ```
> From here, access would be via `FSM.cfg.channels[<0/1/2/3/4>].pair_reg0`.

> [!NOTE]
> If your driver is running on LOKI, the `py-uio` module will need to be installed.
> A Yocto recipe has already been included for this, so you must simply specify ` py-uio` in the `RDEPENDS` of your driver's recipe.

The full driver from this example can be found in the [GARUD repository](https://github.com/stfc-aeg/garud-embedded/tree/main/meta-garud/recipes-apps/garud-firmware-utils/files/garud_firmware_utils).