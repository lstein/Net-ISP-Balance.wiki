# Distro Specific Notes

## Arch Linux

### IP Forwarding

You may need to add the following in systemd-networkd's interface configuration file if your distro meets the criteria listed in the note at the below reference.

IPForward=kernel

Reference: https://wiki.archlinux.org/index.php/Internet_sharing#Enable_packet_forwarding

### File Locations

Arch Linux stores files in /etc/balance.