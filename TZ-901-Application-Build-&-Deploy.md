# Toolchain

# Firmware Package
## File Usage
Full package rootfs is released for factory, repair or major changes.
Application patch package is released for end-user firmware upgrade(also minor changes).
All of these files/directories are placed in /qdutil/sdfuse/(SD Card) or /Firmware/qdutil/sdfuse(Internal Flash) when obtaining a firmware upgrade.
## Full Package Root File System(rootfs)
File/Directory List
* lut/ - lookup tables for EPD waveform
* AS090B11_image.pak - screen display when boot-up
* as090b11_mbr.bin - MBR file for flash partition
* AS090B11S01011000.rev - kernel version
* checksum.md5 - md5 checksum data
* rescue.bin - rescue image
* rootfs.tar.gz - system/application files
* rootfs3.tar.gz - custom settings
* rootfs8.tar - dictionary files
* u-boot-all.bin - u-boot image
* upfw_post_script.sh - firmware update script
* zImage - kernel image

## Application Patch Package
File/Directory List
* lut/ - lookup tables for EPD waveform
* AS090B11_image.pak - screen display when boot-up
* AS090B11S01011000.rev - kernel version
* rootfs2.tar.gz - application files
* rootfs3.tar.gz - custom settings
* upfw_post_script.sh - firmware update script
* zImage - kernel image

## MD5 Checksum
To check whether file is damaged or not. "checksum.md5" file is generated when packing a release patch and verified when firmware updating. 
* linux command: md5sum * > checksum.md5


# App Panel