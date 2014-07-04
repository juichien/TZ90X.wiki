# Development Environment Setup
1. Install Ubuntu (either on VirtualBox or native)
 1. recommended system: 4GB RAM (allocated for VirtualBox) with 128 GB HD space
1. Install G++ (using Ubuntu Package Manager)
1. Install development libraries needed for Qt
 1. cat and run `Libraries4fullQt`
1. Compile Qt 4.7.2 as embedded Qt
 1. run ./configure -embedded -prefix <your qt embedded dir>
 1. if configuration is successful, run make.
1. Compile Qt 4.7.2 as desktop Qt
 1. run ./configure -prefix <your qt desktop dir>
 1. run make
 1. Compile and install Qt’s tool: qvfb
  1. qvfb can be located at <qt dir>/tools/qvfb
1. Install Qt Creator
1. Load tzuchidonationbook2.pro into Qt Creator
 1. src can be located at src/apps/TzuchiDonationBook2 in tz901’s src
1. Launch qvfb -width 768 -height 1024
1. run TzuchiDonationBook2 -qws

#Libraries4fullQt
    apt-get install libx11-xcb-dev libxcb-xtest0-dev libxext-dev libglib2.0-dev libsm-dev libxv-dev
    libxinerama-dev libxcursor-dev libxrandr-dev libxi-dev libfontconfig1-dev libssl-dev libasound2-dev 
    libao-dev libaudio-dev libcups2-dev libgstreamer0.10-dev libgstreamermm-0.10-dev libdbus-1-dev 
    libpulse-dev libgles2-mesa-dev libopenvg1-mesa-dev libicu-dev libjpeg8-dev libpng12-dev libxtst-dev

# Create Workspace
Below is a script to create a workspace for TZ-90X:

    mkdir -p /tmp/storage/Internal
    mkdir -p /tmp/storage/MicroSD
    mkdir -p /tmp/storage/edisk
    chown roland:roland /tmp/storage/Internal
    chown roland:roland /tmp/storage/MicroSD
    chown roland:roland /tmp/storage/edisk
    mkdir -p /tmp/storage/Internal/export
    mkdir -p /tmp/storage/Internal/import
    cp -r sample-workspace/* /tmp/storage

(Note: change "roland" to your account, otherwise you cannot write the worksapce)
(Note: you can put your sample books and other files in sample-workspace)


# Tzuchi Host
The host (of Tzuchi services) used by the system is stored in `~/asusebook/public/baseUrl`
The default value is `ebook.tzuchi.net`
The code to get Tzuchi host is stored in: `src/apps/template/utility.*`
(Note: most code will call functions in `utility.*` to get Tzuchi host, except some obsolete code)

# Tzuchi Registration
Load the TzuchiRegistration project into Qt Creator and launch it to complete the registration process. 
The key (got from server) is stored in `~/asusebook/bookstore/key.txt`

# Tzuchi Donation
Pre-steps before running TzuchiDonationBook2:

1. registration
1. setup `uat-ebook.tzuchi.net` url
1. fake thru smartcard
1. load fake data
 1. first thing first, run cmake version with fd (fake data) and this will generate a whole set of data, copy this from TzuchiDonationBook2 to TzuchiDonationBook
 2. open qt-creator and open project TzuchiDonationBook2, also need to add system package libssl to compile.
 3. run and see?? why do we need data in TzuchiDonationBook folder, aren’t we running TzuchiDonationBook2?
