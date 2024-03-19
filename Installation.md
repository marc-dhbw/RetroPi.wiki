## 1. Installation of Raspi OS Legacy 64 bit - !Bullseye!
Download the Raspberry Pi Imager to install and format the SD-card.

For the OS you have to go to Raspberry Pi OS and search for the Legacy 64 bit with the Bullseye version.

Then pick the SD-card you want to format.

Before you hit write, you should adjust the extended options and configure retropie as hostname and as name, pick a password and adjust the Language settings.

* retropie - as hostname
* retropie - as name
* raspberry - als Passwort
* Language settings - Europa/Berlin - de

## 2. First boot might take a while
* connect to wifi (`sudo raspi-conifg` or gui)
* `sudo apt update; sudo apt upgrade`
* [enable ssh on raspi (raspi-config)]

## 3. Installation of the Matrix repo
    curl https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/main/rgb-matrix.sh >rgb-matrix.sh
    sudo bash rgb-matrix.sh
* Inputs: **y - 2 - y - 1 - y**
* INSTALLATION: y
* which hardware: 2
* additional module: y
* Quality or sound: 1
* Are your setting right: y
* After installation it asks to reboot: y
