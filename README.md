# os-respin-examples

A collection of example configurations for building custom live Linux ISOs using Debian's `live-build` and Fedora's `livecd-creator`.

- Debian Testing (`live-build_example/`):
  a KDE Plasma setup with third-party repos (vscode, boot-repair), customized GRUB/ISOLINUX bootloaders, live hooks (Flatpak, JetBrains Toolbox, Calamares), /etc/skel dotfiles, and persistence scripts.
- Fedora 41 (`livecd-creator_example/`):
  a declarative Cinnamon live image using Kickstart files with /etc/skel Cinnamon spices configs and a live hooks script (Flatpak, MS core fonts).
