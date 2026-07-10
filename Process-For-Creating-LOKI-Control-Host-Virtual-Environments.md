# LOKI - Process for Creating Control Host Python Virtual Environments
When debugging LOKI systems, or correcting issues where there it not time to produce a new image, it can sometimes be necessary to alter the Python code that is running on the system.
Because the *adapters are installed with pip as part of the image generation* process, this is *not as straightforward as just symlinking another directory*.
Changes also do not persist reboots without scripts to re-perform changes.

There are two general ways to have updated code run from a clone of the control repository at runtime before:
- **Manually symlinking individual source files** into the `/usr/lib/` installed location in the image. This is quicker but requires very manual choice of files, and can only really be performed with a script
- **Creating a virtual environment in the control mount**. This is the most 'evolved' solution as it will install all files automatically. In addition, the means to use the environment are already in the image (a config file switch). However, *creating the environment* in a way where it both works and is editable by users on the control host without the LOKI system locking the files is surprisingly *complex and error prone*.

The *virtual environment method is the better one*, but is can be more difficult to configure correctly than one might expect- hence this document.
## Access Issues
Virtual environments cannot simply be read-only directories; the system utilising it actually had to be able to write to the area, which means they also don't play well if being used by more than one system.
## Steps

> [!NOTE]
> **These are only example commands**
> 
> These examples use test application `babyd`- your directory is likely to differ.

1. Create the virtual environment from the connected LOKI board, in a detector-specific directory. Do this as the `loki` user so that it is able to source the environment (this may mean you need to update permissions of the detector specific directory)
	- `--system-site-packages` means that any modules not replaced will still be used from the image's installed resources
	```bash
	petalinux-custom:/controlhost/babyd/loki_rev2_ser6$ python3 -m venv --system-site-packages dev-env
	```
2. Source the environment from LOKI
	```bash
	petalinux-custom:/controlhost/babyd/loki_rev2_ser6$ source dev-env/bin/activate
	(dev-env) petalinux-custom:/controlhost/babyd/loki_rev2_ser6$
	```
3. Install the adapter as a relative path - *this assumes that you already have a local copy of an `odin-control` adaptor*
	- This can be shared between detectors if desired
	- You will not be able to use the `-e` editable path if the directory is not be writeable by `loki`. To make sure it is, change to the `src` directory and run `chmod a+w .`, so that the install can create files on install. This may have unpredictable results when used with multiple systems.
		- Changes therefore may not take effect until you restart the service completely
                - This must be executed from something that can already access (write) the files - i.e. the host, not LOKI
	- You will need to specify `--no-deps`. **Make sure `--no-deps` comes first**.
	- You can repeat this for other modules you want in your virtual environment if you have cloned them to the control host mountpoint, such as `odin-devices` if you are using a branch that is not build in.
```bash
(dev-env) petalinux-custom:/controlhost/babyd/loki_rev2_ser6$ pip3 install --no-deps -e ../sequences-clone/babyd-embedded/control/
Processing /controlhost/babyd/sequences-clone/babyd-embedded/control
Installing collected packages: babyd
  Running setup.py install for babyd ... done
Successfully installed babyd-0.0.0
WARNING: You are using pip version 19.2.3, however version 24.0 is available.
You should consider upgrading via the 'pip install --upgrade pip' command	
```

> [!NOTE]
> From this point forward, you can use your virtual environment to manually run `odin-control`.
> The following steps concern using this virtual environment for services that automatically run from boot.

4. Alter the detector config file for the instance(s) you wish to use this environment (in the control host mount) so that it will use it when running the detector from boot. Remember that the path is from LOKI's point of view.
	```conf
	#<instance name>-config.conf

	# Use a virtual environment hosted on this control host for this specific detector
	conf_ODIN_DETECTOR_PYVENV_ENABLE=1
	conf_ODIN_DETECTOR_PYVENV_PATH='/controlhost/babyd/loki_rev2_ser6/dev-env'
	```

5. Set the correct static resources path.

6. Reboot the detector. After reboot you should see the boot log confirming the use of the external environment:
	```bash
	Wed Apr 24 05:11:22 2024: Using Python virtual environment at /controlhost/babyd/loki_rev2_ser6/dev-env
	```
## General Rules
- Ideally create separate environments for each LOKI device, to avoid any conflicts
- Don't create the venv as root, or the default user won't be able to use it