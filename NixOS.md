# NixOS

## Basic configuration

The configuration is defined in `/etc/nixos/configuration.nix`.
To make edits persistent, run `sudo nixos-rebuild switch` afterwards.

### Setting a hostname

Set the desired hostname in `networking.hostName`, e.g. `networking.hostName = "nixos-myhost";`.
