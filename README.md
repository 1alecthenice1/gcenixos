# gcenixos

A Nix flake that defines a **NixOS virtual machine for Google Cloud's ARM64 (T2A) instances**.

> **Status:** experimental, last updated June 2025. This was an early step toward the cloud build server used in [lineage-rango-android-native-nix](https://github.com/1alecthenice1/lineage-rango-android-native-nix).

## What it sets up

- Google Compute Engine support from NixOS's own image module
- The disk layout declared in code with [disko](https://github.com/nix-community/disko): a 1 GB EFI boot partition and an ext4 root on the NVMe disk
- UEFI boot with systemd-boot
- SSH login with key only for a `builder` user, and Nix flakes turned on

The configuration is `nixosConfigurations.vm` in `flake.nix`.
