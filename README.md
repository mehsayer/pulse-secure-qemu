# Installing Pulse Secure VPN client on ARM64 (aarch64) RPM-based Linux distribution

So, without further ado...

Install native (aarch64) dependencies

```sh
sudo dnf install qemu-user-static-x86 acl dmidecode dejavu-fonts-all
```

Choose an x86_64 install root location, e.g., `/opt/x86_64-installroot` and install x86_64 dependencies. Note, that Pulse Secure depends on `webkit2gtk3` package which is no longer available in RHEL, CentOS, AlmaLinux as of major vesrion 10. and Fedora as of version 42, hence the `--releasever=9` argument.

```sh
sudo dnf --installroot=/opt/x86_64-installroot --forcearch=x86_64 --releasever=9 --nogpgcheck install gdk-pixbuf2 gdk-pixbuf2-modules gdk-pixbuf2-modules-exrtra librsvg2
```

Install Pulse Secure x86_64 dependencies.

```sh
sudo dnf --installroot=/opt/x86_64-installroot --forcearch=x86_64 --releasever=9  --allowerasing --setopt=install_weak_deps=False --nogpgcheck install <PS_PACKAGE>
```
Where `PS_PACKAGE` is a Pulse Secure x86_64 Linux RPM package, that, I'm sure you know where to find. Note, taht the above command should install Pulse Secure dependencies while the installation of the package itself is expected to fail due to the absence of `systemd` in the install root. This is exactly what we need. However, if the package ends up installed somehow, make sure to remove it before proceeding.

```sh
rpm --root /opt/x86_64-installroot -e pulsesecure
```


Install Pulse Secure
```sh
sudo rpm -Uvh --ignorearch --nodeps <PS_PACKAGE>
```

Stop and disable pulse secure service
```sh
sudo systemctl disable --now pulsesecure.service
```

Or, if the above command fails

```sh
sudo systemctl stop pulsesecure.service
```

Remove all the crap installed by the Pulse Secure package. You might also not need a half of what's in `/opt/pulsesecure` but that's up to you to decide, just don't touch the `/opt/pulsesecure/lib` directory.

```sh
sudo rm -f /etc/systemd/system/pulsesecure.service
sudo rm -f /usr/share/applications/pulse.desktop
sudo rm -f /opt/pulsesecure/bin/startup.sh
```

You may also try and remove everything except `lib64` and `/usr/lib64` from that x86_64 install root and see if doing so doesn't break anyting.

Copy the files from `opt` and `usr` directories of this repository to their corresponding locations on your aarch64 Linux machine. Make sure the files are owned by `root` and that you are comforatbale with the access policies (permissions, ACLs, etc.).

Start the Pulse Secure service

```sh
sudo systemctl enable --now pulsesecure.service
```
Or, if you dont want the service to be enabled

```sh
sudo systemctl start pulsesecure.service
```

Update the GDK pixbuf loaders cache
```sh
/opt/pulsesecure/bin/pulsesecure_qemu pixbuf-loaders-cache-update
```
Finally, start the client, with `/opt/puslesecure/bin/pulsesecure_qemu gui` for GUI or `/opt/puslesecure/bin/pulsesecure_qemu cli` for CLI. You can also find the GUI launcher in whatever application drawer that you're using.











