Cleanroom is a system for building Linux systems based on Arch Linux. All package names will therefore be Arch packages.

# Build Machine Setup
The build machine may be a seperate server or you can build images on the actual machine you intend to deploy the Cleanroom image on.

You will need a folder or subvolume on a BTRFS volume somewhere to proceed.

This is your base folder.

### Dependencies
You will also need make sure you have the following packages installed:

*  borg
* btrfs-progs
* sbsigntools
* squashfs-tools
* dosfstools
* qemu
* devtools
* ovmf

### Work Directory Setup
Create a new folder 'work' in your base folder.

That will be your work directory going forward.

Clrm should not write outside of the work directory, but please consider running the whole thing in a VM or a container to make sure it really does not break anything on your system!

### Borg Repository Setup

Create a new borg repository in your base folder. The name must be 'borg_repository' for the examples to work.

`borg init borg_repository --encryption=authenticated`

Give 'foobar' as a passphrase (or whatever else you want)

Then export that passphrase to the environment.

`export BORG_PASSPHRASE=foobar`

### Environment Variables

You will need to set up the following environment variables. It is recommended that you include these in your .bash_profile on your build machine. Obviously, there are security implications to including you BORG_PASSPHRASE in that file; you will need to decide for yourself if that is a reasonable option.

`export CLRM_BASE=/absolute/path/to/your/clrm-checkout`

`export BASE_DIR=/absolute/path/to/your/base-folder`

### Building the Example Image

In order to test your setup, it is recommended that you try and build the system-example image in the examples folder of the Cleanroom project.

Then run the following command as root:

```
"${CLRM_BASE}/clrm" \
    --systems-directory="${CLRM_BASE}/examples" \
    --work-directory="${BASE_DIR}/work" \
    --clear-storage \
    --clear-scratch-directory \
    --repository-base-directory="${BASE_DIR}" \
    system-example
```