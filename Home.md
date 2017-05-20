DCDARKNET 2017 Badge Development Environment Setup
--------------------------------------------------

You will need a machine with 64 bit CPU (Nothing More then 5 years old)
And at least 3 Gigs of Ram, You will have Java issues while running eclipse if it's under 2 Gigs.
(Otherwise, you will need to make a swap space at least 4 Gig big)

I have Downloaded adn installed Ubuntu mate 16.04.02
<br />
You can download it here
<br />
http://cdimage.ubuntu.com/ubuntu-mate/releases/16.04.2/release/ubuntu-mate-16.04.2-desktop-amd64.iso
<br />
Download Size: 1.7 GB
<br />
SHA256 Checksum: 39cb4d4069dd79a9104b8c1c5d0d4a5b009779eec55fafeceafcf43c7ebcaba4
<br />
<br />
I am assuming that you have a clean hard drive, and that you have installed Linux before.
<br />
Under the circumstances that you have not ever installed Linux,
<br />
This site will give you a walk through
<br />
http://www.everydaylinuxuser.com/2014/11/the-ultimate-ubuntu-mate-installation.html
<br />
<br />
After you have installed Ubuntu, you will want to log into your machine,
<br />
Next to avoid the problem of Hard coding our usernames into the code,
<br />
We are going to make a dedicated "darknet_agent" account with administrator permissions.
<br />
<br />
Open a terminal and type
<br />

```
sudo useradd darknet_agent --create-home --groups sudo
```
<br />
Then we want to set the password, You can set it to whatever you want, but as an example I a using "1Darknet!"
<br />
<br />

```
sudo passwd darknet_agent 

1Darknet!

1Darknet!
```

<br />
Then you will sign out of your default user, and sign into the darknet_agent account
<br />
We are going to be using this site to be our guide
<br />
<br />
http://gnuarmeclipse.github.io/
<br />
So we will be going to this page,
<br />
http://gnuarmeclipse.github.io/install/
<br />
So it looks like we need to install things in this order
<br />
<br />
* 1 Arm Toolchain
<br />
* 2 Windows Build Tools
<br />
* 3 SEGGER j-Link
<br />
* 4 OpenOCD
<br />
* 5 QEMU
<br />
* 6 Java
<br />
* 7 Eclipse & CDT
<br />
* 8 Plug-ins
<br />
* 9 Workspace preferences
<br />
* 10 Eclipse Project Import
<br />

## Step 1: Arm Toolchain ##

<br />

### Step 1.1: Arm Toolchain Setup and Download ###

<br />
First we will go to this website
<br />
http://gnuarmeclipse.github.io/toolchain/install/
<br />
<br />
We will go down to the Download Section:
<br />
It takes us to a link of
<br />
https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads
<br />
<br />
We are going to download the "Linux 64-bit" version
<br />
File: gcc-arm-none-eabi-6-2017-q1-update-linux.tar.bz2 (95.60 MB)
<br />
<br />
So open a terminal and type
<br />

```
cd ~
```

<br />
Then to download the file we need type
<br />

```
wget https://developer.arm.com/-/media/Files/downloads/gnu-rm/6_1-2017q1/gcc-arm-none-eabi-6-2017-q1-update-linux.tar.bz2
```

<br />

### Step 1.2: toolchain Install ###

<br />
After that has downloaded,
<br />
go to the section "GNU/Linux"
<br />
We read
<br />
>DO NOT install the ARM GCC package that comes with your distribution,
>especially if it is newer than the one provided by Launchpad,
>since generally it is not supported, and debugging sessions might fail.
<br />
So they recommend installing it in the users home, type this into your terminal
<br />

```
mkdir -p ${HOME}/opt

cd ${HOME}/opt

tar -xjf ~/gcc-arm-none-eabi-6-2017-q1-update-linux.tar.bz2

chmod -R -w ${HOME}/opt/gcc-arm-none-eabi-6-2017-q1-update
```

<br />
if all went well it should now be installed
<br />
Lets check the compiler
<br />

 ```
${HOME}/opt/gcc-arm-none-eabi-6-2017-q1-update/bin/arm-none-eabi-gcc --version
```

<br />
if it comes back with this message you have it installed correctly
<br />

```
arm-none-eabi-gcc (GNU Tools for ARM Embedded Processors 6-2017-q1-update) 6.3.1 20170215 (release) [ARM/embedded-6-branch revision 245512]
Copyright (C) 2016 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

<br />
They recommend
<br />
"DO NOT add the toolchain path to the user or system path!"
<br />
so we are done with the toolchain install!
<br />
<br />

## Step 2 Windows Build Tools ##

<br />

### this is windows specific ###

<br />
We are working on linux,so we skip this for now.
<br />
<br />

## Step 3: SEGGER J-Link ##

<br />

### Step 3.1: SEGGER J-Link Prep and Download ###

<br />
First we are going to go to
<br />
http://gnuarmeclipse.github.io/debug/jlink/install/
<br />
And we go down to the section "GNU/Linux"
<br />
And they direct us to
<br />
https://www.segger.com/downloads/jlink
<br />
and we see the option for "J-Link Software and Documentation Pack"
<br />
We click on it and it gives us download options
<br />
and we are going to download "J-Link Software and Documentation pack for Linux, DEB Installer, 64-bit"
<br />
Click on the Blue "Download" button
<br />
Then to download the needed file
<br />
Click the Box that accepts their EULA, and click the "Download software" button
<br />
It should save to your Downloads folder
<br />
<br />

### Step 3.1: SEGGER J-Link Install ###

<br />
Lets navigate to your downlaod folder, In your terminal type

```
cd ~/Downloads/
```

<br />
Now lets try to install
<br />

```
 sudo dpkg -i ~/Downloads/JLink_Linux_V614h_x86_64.deb
```

<br />
Now it gives us this feedback
<br />

```
Selecting previously unselected package jlink.
(Reading database ... 250254 files and directories currently installed.)
Preparing to unpack .../JLink_Linux_V614h_x86_64.deb ...
Removing /opt/SEGGER/JLink ...
/opt/SEGGER/JLink not found (OK)
Unpacking jlink (6.14.8) ...
Setting up jlink (6.14.8) ...
```

<br />
So it looks like it installed
<br />
The J-Link executables are installed in /usr/bin
<br />
To test and make sure things installed correctly
<br />
open your terminal
<br />

```
/usr/bin/JLinkGDBServer
```

<br />
and it should give you this in the terminal
<br />

```
SEGGER J-Link GDB Server V6.14h Command Line Version

JLinkARM.dll V6.14h (DLL compiled May 10 2017 18:39:37)

-----GDB Server start settings-----
GDBInit file:                  none
GDB Server Listening port:     2331
SWO raw output listening port: 2332
Terminal I/O port:             2333
Accept remote connection:      yes
Generate logfile:              off
Verify download:               off
Init regs on start:            off
Silent mode:                   off
Single run mode:               off
Target connection timeout:     0 ms
------J-Link related settings------
J-Link Host interface:         USB
J-Link script:                 none
J-Link settings file:          none
------Target related settings------
Target device:                 unspecified
Target interface:              JTAG
Target interface speed:        1000kHz
Target endian:                 little

Connecting to J-Link...
Connecting to J-Link failed. Connected correctly?
GDBServer will be closed...
Shutting down...
Could not connect to J-Link.
Please check power, connection and settings.darknet_agent@HP-Pavilion-dv7-Notebook-PC:/usr/bin$ /usr/bin/JLinkGDBServer
SEGGER J-Link GDB Server V6.14h Command Line Version

JLinkARM.dll V6.14h (DLL compiled May 10 2017 18:39:37)

-----GDB Server start settings-----
GDBInit file:                  none
GDB Server Listening port:     2331
SWO raw output listening port: 2332
Terminal I/O port:             2333
Accept remote connection:      yes
Generate logfile:              off
Verify download:               off
Init regs on start:            off
Silent mode:                   off
Single run mode:               off
Target connection timeout:     0 ms
------J-Link related settings------
J-Link Host interface:         USB
J-Link script:                 none
J-Link settings file:          none
------Target related settings------
Target device:                 unspecified
Target interface:              JTAG
Target interface speed:        1000kHz
Target endian:                 little

Connecting to J-Link...
Connecting to J-Link failed. Connected correctly?
GDBServer will be closed...
Shutting down...
Could not connect to J-Link.
Please check power, connection and settings
```

<br />
So we are done with the jlink installation
<br />
<br />

## Step 4: OpenOCD ##

<br />

### Step 4.1: OpenOCD Setup and Download ###

<br />
So we go to this link
<br />
http://gnuarmeclipse.github.io/openocd/install/
<br />
We then go down the page to the "GNU/Linux" section
<br />
The repository with all the releases website is
<br />
https://github.com/gnuarmeclipse/openocd/releases
<br />
We are using
<br />
https://github.com/gnuarmeclipse/openocd/releases/tag/gae-0.10.0-20161028
<br />
Now lets open a terminal
<br />

```
cd ~/Downloads/
```

<br />
So lets download it

```
wget https://github.com/gnuarmeclipse/openocd/releases/download/gae-0.10.0-20161028/gnuarmeclipse-openocd-debian64-0.10.0-201610281609-dev.tgz
```

<br />
Now we will want to make a directory to install openocd,
open your terminal and type
<br />

```
sudo mkdir -p /opt/gnuarmeclipse

cd /opt/gnuarmeclipse
```

<br />
<br />

### Step 4.2: OpenOCD Install ###

<br />
Now to install the program,  in your terminal
<br />

```
sudo tar xvf ~/Downloads/gnuarmeclipse-openocd-debian64-0.10.0-201610281609-dev.tgz

```

<br />
It will scroll a lot of text on the screen,
but should end with
<br />

```
openocd/0.10.0-201610281609-dev/scripts/target/zynq_7000.cfg
openocd/0.10.0-201610281609-dev/scripts/target/к1879xб1я.cfg
openocd/0.10.0-201610281609-dev/scripts/test/
openocd/0.10.0-201610281609-dev/scripts/test/selftest.cfg
openocd/0.10.0-201610281609-dev/scripts/test/syntax1.cfg
openocd/0.10.0-201610281609-dev/scripts/tools/
openocd/0.10.0-201610281609-dev/scripts/tools/firmware-recovery.tcl
openocd/0.10.0-201610281609-dev/scripts/tools/memtest.tcl
```

<br />
it is recommended to use this location, since by default the plug-in searches for the executable in this location.
<br />
To check if OpenOCD starts and is recent, use:
<br />

```
/opt/gnuarmeclipse/openocd/0.10.0-201610281609-dev/bin/openocd --version
```

<br />
And it should return with
<br />

```
GNU ARM Eclipse 64-bits Open On-Chip Debugger 0.10.0-dev-00498-gbbfb673 (2016-10-28-17:01)
Licensed under GNU GPL v2
For bug reports, read
	http://openocd.org/doc/doxygen/bugs.html
```

<br />
<br />

### Step 4.3: OpenOCD Post Install Hardware Setup ###

<br />
On linux you need to make sure that we configure the UDEV and USB access.
<br />
We can fix the udev rule by opening the terminal and typing
<br />

```
sudo cp /opt/gnuarmeclipse/openocd/0.10.0-201610281609-dev/contrib/99-openocd.rules /etc/udev/rules.d/

sudo udevadm control --reload-rules
```

<br />
On to Testing On The Nucleo Board!!!!
<br />
plug your STM32Nucleo into the machine, and open a terminal,
<br />

```
sudo /opt/gnuarmeclipse/openocd/0.10.0-201610281609-dev/bin/openocd -f board/st_nucleo_f3.cfg
```

<br />
It should put this in the screen, if it's working
<br />

```
GNU ARM Eclipse 64-bits Open On-Chip Debugger 0.10.0-dev-00498-gbbfb673 (2016-10-28-17:01)
Licensed under GNU GPL v2
For bug reports, read
	http://openocd.org/doc/doxygen/bugs.html
adapter speed: 1000 kHz
adapter_nsrst_delay: 100
Info : The selected transport took over low-level target control. The results might differ compared to plain JTAG/SWD
none separate
srst_only separate srst_nogate srst_open_drain connect_deassert_srst
Info : Unable to match requested speed 1000 kHz, using 950 kHz
Info : Unable to match requested speed 1000 kHz, using 950 kHz
Info : clock speed 950 kHz
Info : STLINK v2 JTAG v28 API v2 SWIM v17 VID 0x0483 PID 0x374B
Info : using stlink api v2
Info : Target voltage: 3.241497
Info : stm32f3x.cpu: hardware has 6 breakpoints, 4 watchpoints
```

<br />
and you will have to hold ctrl+c to stop the running program
<br />
We need to install the plug-in's to0 be able to use this in eclipse,
<br />
But we need to install Eclipse first....
<br />
http://gnuarmeclipse.github.io/openocd/install/
<br />
at the bottom of the page we will have to come back too!
<br />
<br />

### Step 4.4: OpenOCD OpenOCD Debugging Plug-in ###

<br />
The OpenOCD debugging plug-ins are not included in these packages,and need to be installed
<br />
http://gnuarmeclipse.github.io/plugins/install/
<br />
So on to the next session
<br />
<br />

## Step 5: Java ###

<br />

### Step 5.1: Java Verify Installation ###

<br />
http://gnuarmeclipse.github.io/plugins/install/
<br />
what java version do you have installed? Type this command in your terminal,
<br />

```
java -version
```

<br />
and it returns
<br />

```
openjdk version "1.8.0_121"
OpenJDK Runtime Environment (build 1.8.0_121-8u121-b13-0ubuntu1.16.04.2-b13)
OpenJDK 64-Bit Server VM (build 25.121-b13, mixed mode)
```

<br />
This means you are set and ready to go!
<br />

## Step 6: Eclipse ###

<br />

### Step 6.1: Eclipse Setup and Download ###

<br />
So according to the page
<br />
http://gnuarmeclipse.github.io/plugins/install/
<br />
we are ready to install eclipse
<br />
They say if you use the newest Neon (Which is Neon.3) there in an issue,
<br />
and that you should run Mars, but absolutely nothing earlier then Luna.
<br />
so we go to the site
<br />
http://www.eclipse.org/downloads/eclipse-packages/
<br />
and lets install the newest version of eclipse, If we have a problem,
<br />
we will step back a version.
<br />
Open a terminal, and type
<br />

```
cd ~/Downloads/
```

<br />
Then you will use wget to download the file
<br />

```
wget http://eclipse.mirror.rafal.ca/oomph/epp/neon/R2a/eclipse-inst-linux64.tar.gz
```

<br />
<br />

### Step 6.2: Eclipse Install ###

Traditionally Eclipse does not need an installer, Eclipse is distributed as a plain archive.
<br />
To install Eclipse, simply unpack the archive at a place of your choice and start using it.
<br />
>Note 1: on GNU/Linux be sure you manually install the Eclipse;
<br />
>DO NOT try to install it via the Synaptics package manager, or similar,
<br />
>usually you get an older version and the CDT plug-ins are not included.
<br />
<br />
>Note 2: Contrary to other tools, Eclipse does not need administrative rights,
<br />
>does need not be installed in a system location,
<br />
>and does not need not be a single instance on a system.
<br />
>Actually you are encouraged to install multiple instances of Eclipse,
<br />
>possibly one for each project type,
<br />
>to avoid mixing plug-ins from different sources in case different project types.
<br />
<br />
So lets install it in the home folder opt, like we did with "gcc-arm-none-eabi-6-2017-q1-update"
<br />

```
cd ~
```

<br />
Then extract it from our downloads to our location
<br />

```
sudo tar xvf ~/Downloads/eclipse-inst-linux64.tar.gz

cd ~/eclipse-installer/
```

<br />
Now from here you have to open a file browser,
<br />
go to ~/eclipse-installer
<br />
and click on the "eclipse-inst" and it will start a gui,
<br />
you want to click the install selection for
<br />
"Eclipse IDE for C/C++ Developers"
<br />
then point it to the path
<br />
/home/darknet_agent/opt/eclipse
<br />
after it has finished installing it will start up,
<br />
<br />

## Step 7: Plug-In ##

<br />

### Step 7.1: Plug-In Install ###

<br />
Next we need to install the plug-ins.
<br />
In the top right of the menu bar,
<br />
Click "Help"
<br />
then near the bottom of the list,
<br />
Click "Install New Software"
<br />
Next a window will pop up,
<br />
Under the listing of "Work with" click the drop down arrow tab,
<br />
and select "Neon - http://download.eclipse.org/releases/neon"
<br />
This will take about 2 minutes for it to look for all the available packages.
<br />
If the Group items by category is enabled, expand the Programming Languages group
<br />
select the C/C++ Development Tools feature
<br />
It will ask if you want to restart eclipse,
<br />
click yes,
<br />
After it reopens, on the menu bar, Click Help again,
<br />
Then Click the "Eclipse Marketplace"
<br />
IN the Search Menu type "GNU ARM"
<br />
As of this writing the version that you will install is "GNU ARM Eclipse 3.4.1"
<br />
Click the install button,
<br />
Check every box available to you and click confirm,
<br />
You will have to accept and continue the install a couple of times,
<br />
you will need to restart again
<br />

## Step 8: Workspace preferences ##

<br />

### Step 8.1: Workspace preferences Eclipse Tool Paths Setup ###

Now you need to set the global tools paths
<br />
With eclipse open, On the top menu bar
<br />
go to the "Window" (Which is right next to the help)
<br />
then click the Preferences
<br />
Click the triangle next to the "C/C++",
<br />
Click the Triangle next to the "Build",
<br />
Then Click on the Global Tools Paths
<br />
in the window, there is a field next to "Build Tools Folder"
<br />
This is where you will put the path for the Build Tools
<br />
It should be left blank for linux
<br />
The "Toolchain folder" field should have this
<br />
/home/darknet_agent/opt/gcc-arm-none-eabi-6-2017-q1-update/bin
<br />
You can now click "Apply" and "Ok" to close the window
<br />

### Step 8.2: Workspace preferences Eclipse Debug setup ###

<br />
Next you will want to click on the "Run" menu,
<br />
Then Click the Debug Configuration,
<br />
On the Left side menu, click the "GDB OpenOCD Debugging"
<br />
Then click on the "new" button (It looks like a peice of paper with a plus in the top right corner)
<br />
Name it "firmware-onbadge Debug"
<br />
Then click the "Debug" Tab,
<br />
Under the "OpenOCD Setup", In the "Config options"
<br />
Enter the path of OpenOCD with the argument "-f"
<br />
It has this in the field right now
<br />

```
-f "${openocd_path}/${openocd_executable}
```

<br />
We want to paste this in there instead
<br />

```
-f "$/opt/gnuarmeclipse/openocd/0.10.0-201610281609-dev/scripts/interface/stlink-v2.cfg" -f "$/opt/gnuarmeclipse/openocd/0.10.0-201610281609-dev/scripts/target/stm32f3x.cfg"
```

<br />
Click apply and close...
<br />

## Step 9: Eclipse Project Import ##

<br />
With Eclipse open, click on the "File",
<br />
Click "Import"
<br />
Click the triangle next to the "General"
<br />
Click the "Existing Project into Workspace",
<br />
Then Click the "Next",
<br />
"Select root directory" should have a blank field, Click then "Browse" Button,
<br />
<br />
## Last Steps Coming soon ##
