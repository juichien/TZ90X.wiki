# Toolchain
1. [Download](https://drive.google.com/file/d/0B2OxAr5x5QSJSXJlTmoyZ015eXM/edit?usp=sharing) and extract the tool chain file. Create link to tool chain path.
    
        $sudo ln -s ${extract_folder}/toolchain/4.2.2-eabi /usr/local/arm/
    
1. [Download](https://drive.google.com/file/d/0B2OxAr5x5QSJay1xcG9xN3h3Y0k/edit?usp=sharing) and copy cmake.sh and TZ-devshell files and save in the build folder. Modify src path in cmake.sh file.
    
        cmake -Wno-dev ${DEFINE} -D _CMAKE_TOOLCHAIN_PREFIX=arm-unknown-linux-gnueabi- ../../src
    
1. Build source code
    
        $./cmake.sh
        $make
        $make install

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

* rootfs[5-9].tar.gz are reserved for Tzuchi.

## MD5 Checksum
To check whether file is damaged or not. "checksum.md5" file is generated when packing a release patch and verified when firmware updating. 
* linux command: md5sum * > checksum.md5


# App Panel
1. Create desktop file 
  1. Naming rule
    * Base name: should be the application binary file name
    * Suffix name: .desktop
    * Example: for application binary 'TzuchiDonationBook2', the desktop file name is 'TzuchiDonationBook2.desktop'
  1. File content:
    
          [Desktop Entry]
          GenericName=New Donation Book
          GenericName[zh_CN]=新劝募本
          GenericName[zh_TW]=新勸募本
          Exec=LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PWD/tts $PWD/TzuchiDonationBook/TzuchiDonationBook2
    
  1. Save the file in 'src/apps' folder
  1. Modify 'src/CMakeList.txt' and append this desktop file in this files list of "INSTALL" command. The desktop file will install in the '/usr/local/asus/bin/eeebook/res/application' folder.

1. Add launch button in application panel
  1. Launch button icon file
    * Path: src/eeebook/res/home (Install path '/usr/local/asus/bin/eeebook/res/home')
    * Size: 100 x 100
    * Transparent background PNG image
  1. Modify src/eeebook/home/applicationtable.cpp
    * Append application binary name in 'slPNames' variables, the icon file name in 'slIcons' and display name in 'slLabels'.
    * The append order is the display order in application panel.
  1. Modify language translation files
    * Section: <name>ApplicationTable</name>
    * Tranditional Chinese: src/eeebook/res/home/homepage_zh_TW.ts
    * Simple Chinese: src/eeebook/res/home/homepage_zh_CN.ts
    * English: src/eeebook/res/home/homepage_en_US.ts

   