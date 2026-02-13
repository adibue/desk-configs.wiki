# NixOS

Basically a KB that applies to [NixOS](https://nixos.org/) and most likely every distro based on it, like [GFS OS](https://www.gaminglinux.fr/glf-os/en/).

## Basic configuration

The configuration is defined in `/etc/nixos/configuration.nix`.  
To apply changes, run `sudo nixos-rebuild switch` afterwards.  
For GLF OS, `glf-switch` is another way to apply changes.

### Setting a hostname

Set the desired hostname in `networking.hostName`, e.g. `networking.hostName = "nixos-myhost";`.

## Additional packages

Find packages available for Nix in the [package library](https://search.nixos.org/).  
The `nix-shell` can be used to give a package a try without installing it permanently (e.g. `nix-shell -p chromium`).

For installing a package permanently, add it to `environment.systemPackages`.  
An example on how this would look like for `chromium`:

```nix
  environment.systemPackages = [
    pkgs.chromium
  ];
```
