_Please Note: This page is a work in progress_

****** Command List: 

**_export_directory** <DIRECTORY> compression=<zstd> compression_level=<5> repository=<REPOSITORY_PATH>
          Export a directory from cleanroom.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_export_directory.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_export_directory.py)


**_pacman_write_package_data**
          Write pacman package data into the filesystem.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_pacman_write_package_data.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_pacman_write_package_data.py)


**_restore <STATIC>** [pretty=<PRETTY>]
          Set the hostname of the system.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_restore.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_restore.py)


**_setup**
          Implicitly run before any other command of a system is run.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_setup.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_setup.py)


**_store**
          Store a system.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_store.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_store.py)


**_strip_documentation_hook**
          Strip away documentation files (hook).

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_strip_documentation_hook.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_strip_documentation_hook.py)


**_teardown**
          Implicitly run after any other command of a system is run.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_teardown.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_teardown.py)


**_test**
          Implicitly run to test images.
          
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Note: Will run all executable files in the "test" subdirectory of the systems directory and will pass the system name as first argument._

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_test.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/_test.py)


**add_hook** <HOOK_NAME> <COMMAND> <ARGS>* [message=<MESSAGE>] [<KWARGS>]
          Add a hook running command with arguments.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/add_hook.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/add_hook.py)


**append** <FILENAME> <CONTENTS>
          Append contents to file.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/append.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/append.py)


**based_on** <SYSTEM_NAME>)
          Use <SYSTEM_NAME> as a base for this system. Use "scratch" to start from a blank slate.
          
          Note: This command needs to be the first in the system definition file!

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/based_on.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/based_on.py)


**chmod** <MODE> <FILE>+
          Chmod a file or files.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/chmod.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/chmod.py)


**chown** <FILE>+ [user=<USER>] [group=<GROUP>] [recursive=False]
          Chmod a file or files.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/chown.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/chown.py)


**copy** <SOURCE>+ <DEST> [ignore_missing=False] [from_outside=True] [to_outside=True] [recursive=False] [force=False]
          Copy a file within the system.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/copy.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/copy.py)


**create** <FILENAME> <CONTENTS> [force=True] [mode=0o644] [user=UID/name] [group=GID/name]
          Create a file with contents.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/create.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/create.py)


**create_efi_kernel** <EFI_KERNEL> kernel=<KERNEL> initrd_directory=<INITRD_PARTS_DIRECTORY> commandline=<KERNEL_COMMANDLINE>
          Create a efi kernel with built-in initrd.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/create_efi_kernel.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/create_efi_kernel.py)


**create_initrd** <INITRD_FILE>
          Create an initrd.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/create_initrd.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/create_initrd.py)


**create_os_release**
          Create os release file.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/create_os_release.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/create_os_release.py)


**crypto_uuid** <UUID> <NAME>
          Set the UUID of the crypto partition and the NAME to bind to it.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/crypto_uuid.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/crypto_uuid.py)


**debootstrap** suite=<SUITE> mirror=<MIRROR> [variant=<VARIANT>] [include=<INCLUDE>] [exclude=<EXCLUDE>]
          Run debootstrap to install a <SUITE> in <VARIANT>from <MIRROR>. Include <INCLUDE> and exclude <EXCLUDE> packages.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/debootstrap.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/debootstrap.py)


**ensure_hwdb**
          Make sure hwdb is installed.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ensure_hwdb.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ensure_hwdb.py)


**ensure_ldconfig**
          Ensure that ldconfig is run.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ensure_ldconfig.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ensure_ldconfig.py)


**ensure_no_kernel_install**
          Set up system for a read-only /usr partition.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ensure_no_kernel_install.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ensure_no_kernel_install.py)


**ensure_no_sysusers**
          Set up system for a read-only /usr partition.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ensure_no_sysusers.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ensure_no_sysusers.py)


**ensure_no_unused_shell_files**
          Clean out files for shells that are not installed.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ensure_no_unused_shell_files.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ensure_no_unused_shell_files.py)


**ensure_no_update_service**
          Set up system for a read-only /usr partition.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ensure_no_update_service.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ensure_no_update_service.py)


**export** REPOSITORY [efi_key=<KEY>] [efi_cert=<CERT>] [efi_size=0M] [swap_size=0M] [extra_partitions=p1,p2,...] [image_format=(raw|qcow2)] [repository_compression=zstd] [repository_compression_level=5] [skip_validation=False] [usr_only=True]
          Export a filesystem image.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/export.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/export.py)


**firejail_apps** <APP>+
          Firejail applications.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/firejail_apps.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/firejail_apps.py)


**groupadd** <NAME> [force=False] [system=False] [gid=<GID>]
          Add a group.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/groupadd.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/groupadd.py)


**groupmod** <NAME> [gid=<GID>] [rename=<NEW_NAME>] [password=<CRYPTED_PASSWORD>] [root_directory=<CHROOT>]
          Modify an existing user.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/groupmod.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/groupmod.py)


**install_certificate** <CA_CERT>+
          Install CA certificates.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/install_certificate.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/install_certificate.py)


**k8s_node** cluster_name=<STRING> cluster_id=<INT> node_id=<INT> [outside_match=<MACAddress=52:54:00:12:<cid>:<nid>>] [cluster_match=<MACAddress=52:54:00:13:<cid>:<nid>>] [gateway=<10.0.2.2>] [dns=<10.0.2.3>] [ntp=<10.42.0.1>]
          Set up cluster node network.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/k8s_node.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/k8s_node.py)


**mkdir** <DIRNAME>+ [user=uid] [group=gid] [mode=0o755] [force=False]
          Create a new directory.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/mkdir.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/mkdir.py)


**move** <SOURCE> [<SOURCE>] <DEST>  [ignore_missing_sources=False] [from_outside=False] [to_outside=False] [force=False]
          Move file or directory.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/move.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/move.py)


**net_firewall_configure**
          Set up basic firewall.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/net_firewall_configure.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/net_firewall_configure.py)


**net_firewall_enable**
          Enable previously configured firewall.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/net_firewall_enable.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/net_firewall_enable.py)


**net_firewall_open_port** <PORT> [protocol=(tcp|udp)] [comment=<TEXT>]
          Open a port in the firewall.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/net_firewall_open_port.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/net_firewall_open_port.py)


**normalize_kernel_install**
          Handle different kernel flavors in Arch.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/normalize_kernel_install.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/normalize_kernel_install.py)


**pacman** <PACKAGES> [remove=False] [overwrite=GLOB] [assume_installed=PKG]
          Run pacman to install <PACKAGES>.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pacman.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pacman.py)


**pacstrap** <PACKAGES> config=<config>
          Run pacstrap to install <PACKAGES>.
          Hooks: Will runs _setup hooks after pacstrapping.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pacstrap.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pacstrap.py)


**pkg_amd_cpu**
          Install everything for amd CPU.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_amd_cpu.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_amd_cpu.py)


**pkg_avahi**
          Setup MDNS using avahi.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_avahi.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_avahi.py)


**pkg_gnome**
          Install the Gnome desktop environment

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_desktop.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_desktop.py)


**pkg_fonts**
          Set up some extra fonts.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_fonts.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_fonts.py)


**pkg_glusterfs**
          Setup glusterfs.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_glusterfs.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_glusterfs.py)


**pkg_intel_cpu**
          Install everything for intel CPU.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_intel_cpu.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_intel_cpu.py)


**pkg_intel_gpu**
          Set up Intel GPU.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_intel_gpu.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_intel_gpu.py)


**pkg_intel_kms**
          Set up Kernel Mode Setting for Intel GPU.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_intel_kms.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_intel_kms.py)


**pkg_nginx** http=False https=True
          Setup nginx web server.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_nginx.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_nginx.py)


**pkg_postgresql**
          Setup postgresql.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_postgresql.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_postgresql.py)


**pkg_quasselcore**
          Setup quasselcore.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_quasselcore.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_quasselcore.py)


**pkg_systemd_homed** <PRIVATE_KEY_DATA> <PUBLIC_KEY_DATA>
          Setup systemd-homed.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_systemd_homed.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_systemd_homed.py)


**pkg_tmux**
          Setup tmux.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_tmux.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_tmux.py)


**pkg_usbguard**
          Install usbguard

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_usbguard.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_usbguard.py)


**pkg_xorg**
          Set up Xorg.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_xorg.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/pkg_xorg.py)


**register_container** <SYSTEM> description=<DESC> timeout=3m after=<SYSTEM>(,<SYSTEM>)* requires=<SYSTEM>(,<SYSTEM>)*enable=False
          Register a container with a system.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/register_container.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/register_container.py)


**remove** <FILE_LIST> [force=True] [recursive=True] [outside=False]
          remove files within the system.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/remove.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/remove.py)


**run** <COMMAND> [<ARGS>] [inside=False] [shell=False] [returncode=0] [stdout=None] [stderr=None]
          Run a command inside/outside of the current system.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/run.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/run.py)


**sed** <PATTERN> <FILE>
          Run sed on a file.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/sed.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/sed.py)


**set** <KEY> <VALUE> [local=True]
          Set up a substitution.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/set.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/set.py)


**set_hostname** <STATIC> [pretty=<PRETTY>]
          Set the hostname of the system.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/set_hostname.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/set_hostname.py)


**set_locales** <LOCALE> [<MORE_LOCALES>] [charmap=UTF-8]
          Set the system locales.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/set_locales.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/set_locales.py)


**set_machine_id** <ID>
          Set the machine id of the system.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/set_machine_id.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/set_machine_id.py)


**set_root_device** <DEVICE>
          Set the device of the root partition.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/set_root_device.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/set_root_device.py)


**set_timezone** <TIMEZONE>
          Set up the timezone for a system.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/set_timezone.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/set_timezone.py)


**sign_efi_binary** <FILE> [key=<KEY>] [cert=<CERT>] [outside=False] [keep_unsigned=False]
          Sign <FILE> using <KEY> and <CERT>.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/sign_efi_binary.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/sign_efi_binary.py)


**ssh_allow_login** <USER> <PUBLIC_KEYFILE> options=<OPTIONS>
          Authorize <PUBLIC_KEYFILE> to log in as <USER>.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ssh_allow_login.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ssh_allow_login.py)


**ssh_install_private_key** <USER> <KEYFILE>
          Install <KEYFILE> as private key for <USER>.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ssh_install_private_key.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/ssh_install_private_key.py)

**sshd_set_hostkeys** <HOSTKEY_DIR>)
          Install all the ssh_host_*_key files found in <HOSTKEY_DIR> for SSHD.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/sshd_set_hostkeys.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/sshd_set_hostkeys.py)


**strip_development_files**
          Strip away development files.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/strip_development_files.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/strip_development_files.py)


**strip_documentation**
          Strip away documentation files.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/strip_documentation.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/strip_documentation.py)


**strip_license_files**
          Strip away license files.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/strip_license_files.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/strip_license_files.py)


**symlink** <SOURCE> <TARGET> [work_directory=BASE]
          Create a symlink.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: [/cleanroom-team/cleanroom/tree/master/cleanroom/commands/symlink.py](/cleanroom-team/cleanroom/tree/master/cleanroom/commands/symlink.py)


**systemd_cleanup**
          Make sure /etc/systemd/system is empty by moving files and links to the appropriate /usr directory.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: /cleanroom-team/cleanroom/tree/master/cleanroom/commands/systemd_cleanup.py


**systemd_enable** <UNIT> [<MORE_UNITS>] [user=False]
          Enable systemd units.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: /cleanroom-team/cleanroom/tree/master/cleanroom/commands/systemd_enable.py


**systemd_harden_unit** <UNIT> [<UNITS>] [CapabilityBoundingSet="IGNORE"][NoNewPrivileges=True] [PrivateDevices=True] [PrivateTmp=True] [PrivateUsers=True] [ProtectControlGroups=True] [ProtectHome="true"] [ProtectKernelModules=True] [ProtectKernelTunables=True] [ProtectKernelLogs=True] [ProtectSystem="full"] [RemoveIPC=True] [RestrictAddressFamilies="AF_UNIX AF_INET AF_INET6"] [RestrictRealtime=True] [SystemCallArchitecture="native"] [SystemCallFilter="@system-service"]
          Apply hardening override to a systemd unit.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: /cleanroom-team/cleanroom/tree/master/cleanroom/commands/systemd_harden_unit.py


**systemd_set_default** <TARGET>
          Set the systemd target to boot into.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: /cleanroom-team/cleanroom/tree/master/cleanroom/commands/systemd_set_default.py


**tar** <SOURCE> <TARGET> [to_outside=False] [compress=False] [work_directory=<DIR>]
          Create a tarball.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: /cleanroom-team/cleanroom/tree/master/cleanroom/commands/tar.py


**useradd** <NAME> [comment=<COMMENT>] [home=<HOMEDIR>] [gid=<GID>] [uid=<UID>] [groups=<GROUP1>,<GROUP2>] [lock=False] [password=<CRYPTED_PASSWORD>] [shell=<PATH>] [expire=<EXPIRE_DATE>]
          Modify an existing user.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: /cleanroom-team/cleanroom/tree/master/cleanroom/commands/useradd.py


**usermod** <NAME> [comment=<COMMENT>] [home=<HOMEDIR>] [gid=<GID>] [uid=<UID>] [rename=<NEW_NAME>] [groups=<GROUP1>,<GROUP2>] [lock=False] [password=<CRYPTED_PASSWORD>] [shell=<PATH>] [expire=<EXPIRE_DATE>], [append=False]
          Modify an existing user.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Definition in: /cleanroom-team/cleanroom/tree/master/cleanroom/commands/usermod.py
