This document includes the step-by-step process for converting to NixOS
## Setup
1. Obtain the latest GNOME (64 bit, Intel/AMD) ISO from the website
2. Flash this ISO to a 16GB USB Thumb drive using Balerena Etcher (Found on all existing installs of NixOS on algorave devices)
3. Plug USB drive into computer to convert, and turn it on,
## Not previously Linux
5. Spam press F2
6. Get Mr Eggleton to enter admin password to unlock bios
7. Disable secure boot **IMPORTANT** and make sure it's set to the UEFI Bios
8. Continue to step 9
## General
9. Spam press F12
10. Select the USB Thumb drive
11. boot into the NixOS installer
12. Login to SUTC-BYOD network using the next WiFi credential on the list
13. Re-open installer and progress through setup, using Algorave as the username, passwordless boot and the password `!Lg2r3v4` ensuring to wipe everything and select SWAP **AND MINIMAL WHEN PROMPTED FOR GUI*
14. Once install is complete, reboot
15. Use the following command with the same password you used in previous step `nmcli device wifi connect SUTC-BYOD password <PASSWORD HERE>`
16. Escalate to root
17. CD to `/etc/nixos`
18. Ammend `git` and `gh` to the list of packages in `configuration.nix`
19. run `nixos-rebuild switch`
20. Authenticate with github using `gh auth login`
21. delete `configuration.nix`
22. move `hardware-configuration.nix` to the parent directory
23. run `gh repo clone UTCSheffield/Algrovave-NixOS .`
24. copy the `hardware-configuration.nix` file to current directory (`/etc/nixos`)
25. Run `nixos-rebuild switch` again
26. Reboot
27. Success!