![](https://github.com/Pittonkris/4180HomeSteamMachine/blob/master/images/IMG_0476.JPEG) 

# **INTRODUCTION**

Welcome to the 4180HomeSteamMachine wiki! This will serve as our team webpage for the final project for ECE 4180.

This is the brain child of **Donald Lawrence, Kristopher Harris Pitton, and Jacob Clayton**. 

## Purpose:

The purpose of this project is to create an at home, opensource game console. We wanted to satisfy three key points:
1. Connecting one or more bluetooth controller
2. Creating our own locally run game
3. Streaming games from another more powerful device

Below is a step by step outline of the process we followed in order to recreate our project

# TUTORIAL 

## What We Used

1. Raspberry Pi 4 + Type C power adapter 
2. Xbox 1 Controller (Gears of War 4 Edition - not important lol )
3. 32 GB Micro SD card
4. Keyboard + Mouse
5. Micro HDMI to HDMI Adapter + HDMI Cord
6. Monitor/TV HDMI compatible

## Operating System Setup

We used Raspberry Pi OS Bullseye Lite image as a base. The process to install this OS is outline in the tutorial linked below

[Raspberry Pi OS Bullseye](https://raspberrytips.com/install-raspbian-raspberry-pi/)

It is important to only install the **LITE** version of the Bullseye OS, as this version does not have a UI which allows us to save processing power not using a base OS UI.
Follow the tutorial above and after the Raspberry Pi imager is downloaded and running make sure to select the LITE OS as shown below. 

![](https://github.com/Pittonkris/4180HomeSteamMachine/blob/master/images/Lite%20OS%20dropdown.png)

The LITE base OS on the microSD will allows us to boot our device.

## Hardware Setup

1. Plug in MicroSD card to Pi
2. Plug in Mouse, Keyboard, and MicroHDMI adapter
![](https://github.com/Pittonkris/4180HomeSteamMachine/blob/master/images/266139678_237518701787829_2494301791583346794_n.jpg)
3. Plug HDMI side of the adapter into an HDMI Cord
4. Plug HDMI into Monitor/TV of your choice
> NOTE if you are trying to run a 4k device, that a Pi4 can struggle with graphics of that size and that you may need to downsize image quality and/or use a DisplayPort adapter to reach certain resolutions. This project is not meant for 4k devices
5. Connect type power adapter to Power on the Pi

## Connect To The Internet

Now that we have our device booted into the LITE terminal we will need to connect our device to the internet. 
We used the raspi-config tool, avaible by default on Rasberry Pi OS lite:

1. Start raspi-config with 

`sudo raspi-config`

2. Go into Network Options > Wi-Fi.

3. Type your SSID and your password.

4. Exit the tool. After a few seconds, your Pi is now connected to the wireless network you chose.
> NOTE if you are trying to connect to Georgia Tech Wifi (good luck) there are several ways, just use GTOther if you HAVE to. You will need to google and find OIT's website for instructions. We do NOT recommend GTOther as the bandwidth is too low, and results in lots of lag time and headaches. Use a personal network.

## Software Setup

We installed Matchbox. Matchbox is an Open Source base environment for the X Window System running on non-desktop embedded platforms such as handhelds, set-top boxes, kiosks and anything else for which screen space, input mechanisms or system resources are limited. This is very handy in trying to create a low system resource gaming system. The command below also installs required dependencies to also help us setup the Bluetooth controller.

1. In terminal type

`sudo apt install xorg matchbox git joystick libusb-1.0-0-dev cabextract python3-pip pygame steamlink supertux`

This will install matchbox and required dependencies to also help us setup the Bluetooth controller.

We also installed Kivy which is an open source Python library for rapid development of applications
that make use of innovative user interfaces.

2. Also Enter

`pip3 install kivy`

3. Clone our [Home Steam Machine](https://github.com/Pittonkris/4180HomeSteamMachine.git) repository to a home folder

`cd ~`

`git clone https://github.com/Pittonkris/4180HomeSteamMachine.git`

4. Open BashRC file 

`nano ~/.bashrc`

5. Enter the following line the at bottom of the file

`xinit /home/pi/4180HomeSteamMachine/boot -- vt$(fgconsole)`

![](https://github.com/Pittonkris/4180HomeSteamMachine/blob/master/images/thumbnail_PastedGraphic-1.png)

The line above in the bashrc file is what starts up the graphics and runs our bootup script that starts our menu.

## Connect Bluetooth controller (Xbox One)

Connecting the Bluetooth controller was a little challenging. We followed the tutorial below.

[Xbox One Bluetooth Controller Setup](https://pimylifeup.com/xbox-controllers-raspberry-pi/)

Instead of using xboxdrv like the article suggests, we decided to use [XOW](https://github.com/medusalix/xow) instead. Follow the instructions in the [README File](https://github.com/medusalix/xow/blob/master/README.md) to compile the driver and get it to launch at startup.

# FUNCTIONALITY

The copied repository that is set up above contains several scripts that complete the experience of this Home Steam Machine.

### Menu
The menu reads from the apps/ folder in your home directory. It executes a run.sh script when an item is selected, making it so you can run either an external application or your own game.

### Boot script

The boot script that is executed at startup by .bashrc starts up the X server and disables unwanted functionality like sleep.

## DODGEDOG

![](https://github.com/Pittonkris/4180HomeSteamMachine/blob/master/images/opening.png)

DODGEDOG is a game created by our group for this project. It is featured in our repository and is a fun proof on concept of the types of games this device can handle.

DODGEDOG features Buzz as our main character, and depicts his eternal struggle with the dreaded U(sic)GA Bulldog. The point of the game is to didge the dog. And in failing to do so you will lose the game. 

![](https://github.com/Pittonkris/4180HomeSteamMachine/blob/master/images/game_over.png)

DODGEDOG Also has a two player feature where in two different buzz characters battle to avoid collision with the evil dawgs.

![](https://github.com/Pittonkris/4180HomeSteamMachine/blob/master/images/Screen%20Shot%202021-12-15%20at%201.10.54%20PM.png)

## Steam Link

Another important aspect of our device is integrating the use of steam link into our system to allow us to stream games from connected steam devices. This requires the install of steam, and steam link for two devices on the same network, and allows one device to stream a running game from generally a more powerful computer. This opens the door to a huge number of games that are always fun to play on PC but were difficult in the past to experience on a TV or in another room away from a desktop.

![](https://preview.redd.it/dy3qr024bms41.jpg?width=3718&format=pjpg&auto=webp&s=83f4c93a1ba1a729b18605d1b0f3fa74e9dcb700)

> NOTE this image is posted by reddit user ABT619 

# FUTURE WORK

In conclusion we completed what we set out to do and wrapped it in one small device.
 
We can connect Bluetooth controllers, play our own written games, and we can stream games from Steam Link compatible devices.

Future Work:
* Testing more advanced games to see the Pi4’s full potential
* Integrating other game streaming services (Nvidia Shield, PlayStation Now)
* Adding smart TV functionality (Apps, Better UI, Video/Movie Streaming Services)
* Finding/making a case
* Creating mount for display devices to create a clean and simplistic look. 

There is plenty of room for improvement, but we are satisfied with our project. We really enjoyed being able to explore this area of interest and create a device that we can use for our personal enjoyment.
