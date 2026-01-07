# Installing Pulse Secure VPN client on ARM64 (aarch64) RPM-based Linux distribution

The following guide is created and tested on AlmaLinux 10 and is expected to be valid for any major RHEL derivative or Fedora.


So, without further ado...

1. Install native (aarch64) dependencies
	```sh
	sudo dnf install qemu-user-static-x86 acl dmidecode dejavu-fonts-all
	```

2. Choose an x86_64 install root location, e.g., `/opt/pulsesecure/x86_64` and install Pulse Secure x86_64 dependencies.
	```sh
	sudo dnf --installroot=/opt/pulsesecure/x86_64 --forcearch=x86_64 --releasever=9 --allowerasing --setopt=install_weak_deps=False --nogpgcheck install gdk-pixbuf2 gdk-pixbuf2-modules gdk-pixbuf2-modules-exrtra librsvg2 glib2 gtkmm30 libXScrnSaver libbsd libcurl nss-tools webkit2gtk3
	```

	> :exclamation: **NOTE**
	> Pulse Secure depends on either `webkit2gtk3` or `webkit2gtk4.0` package which is no longer available in RHEL, CentOS, Rocky Linux, AlmaLinux, etc., as of major vesrion 10 (hence the `--releasever=9` argument), and Fedora as of version 43 (use `--releasever=42`, `webkit2gtk4.0` package).


3. Install the Pulse Secure RPM package, then remove its RPMDB record.
	```sh
	sudo rpm -Uvh --ignorearch --nodeps PS_PACKAGE
	sudo rpm -e --justdb PS_PACKAGE
	```

	Where `PS_PACKAGE` is a Pulse Secure x86_64 Linux RPM package. I'm sure you know where to find one.

4. Stop and disable pulse secure service
	```sh
	sudo systemctl stop pulsesecure.service
	sudo systemctl disable pulsesecure.service
	```

5. Remove the following files installed by the Pulse Secure RPM package package.
	```sh
	sudo rm -f /etc/systemd/system/pulsesecure.service
	sudo rm -f /usr/share/applications/pulse.desktop
	sudo rm -f /opt/pulsesecure/bin/startup.sh
	```

6. Create `/opt/pulsesecure/etc/qemurc` file with the following contents
	```sh
	PS_X86_64_ROOT=/opt/pulsesecure/x86_64
	```
	Following is the complete list of environment variables that may be present in the  `/opt/pulsesecure/etc/qemu_env.conf` file.

	|Name                   |Description                                     |Default Value|
	|---                    |---                                             |--- |
	|PS_X86_64_ROOT         |x86_64 installation directory                   | N/A|
	|PS_LD_LIBRARY_PATH     |Library path for x86_64 Pulse Secure executables|`$PS_X86_64_ROOT/usr/lib:$PS_X86_64_ROOT/usr/lib64`|
	|PS_GIO_MODULE_DIR      |GIO Modules Directory                           |`$PS_X86_64_ROOT}/lib64/gio/modules`|
	|PS_GDK_PIXBUF_MODULEDIR|GdkPixbuf loaders directory                     |`$PS_X86_64_ROOT/lib64/gdk-pixbuf-2.0/2.10.0/loaders`|
	|PS_WAIT_STARTUP        |Pulse Secure service startup timeout, seconds   |`5`|
	|PS_SVC_PIDF            |Pulse Secure service PID file                   |`/var/run/dsAccessService.pid`|


6. Copy the files from `opt` and `usr` directories of this repository to their corresponding locations on your aarch64 Linux machine. Make sure the files are owned by `root`.

7. Start the Pulse Secure service
	```sh
	sudo systemctl enable --now pulsesecure.service
	```
	Or, if you dont want the service to be enabled

	```sh
	sudo systemctl start pulsesecure.service
	```

8. Update the GDK pixbuf loaders cache
	```sh
	/opt/pulsesecure/bin/pulsesecure_qemu pixbuf-loaders-cache-update
	```

9. Finally, start Pulse Secure client
	```sh
	 /opt/puslesecure/bin/pulsesecure_qemu gui
	```

	You can also find the GUI launcher in whatever application drawer that you're using.











