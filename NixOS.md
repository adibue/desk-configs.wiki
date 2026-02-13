# NixOS

Basically a KB that applies to [NixOS](https://nixos.org/) and most likely every distro based on it, like [GFS OS](https://www.gaminglinux.fr/glf-os/en/).

## Basic configuration

The configuration is defined in `/etc/nixos/configuration.nix`.  
To apply changes, run `sudo nixos-rebuild switch` afterwards.  
For GLF OS, `glf-switch` is another way to apply changes.

### Setting a hostname

Set the desired hostname in `networking.hostName`, e.g. `networking.hostName = "nixos-myhost";`.
