## Installation of Raspi OS Legacy 64 bit - !Bullseye!
###     retropie - as hostname
###     retropie - as name
###     raspberry - als Passwort
###     Language settings - Europa/Berlin - de

## First boot might take a while
    ### - connect to wifi (sudo raspi-conifg or gui)
    sudo apt update; sudo apt upgrade
    ### - [enable ssh on raspi (raspi-config)]

## Installation of the Matrix repo
    curl https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/main/rgb-matrix.sh >rgb-matrix.sh
    sudo bash rgb-matrix.sh
    Inputs: **y - 2 - y - 1 - y**
    INSTALLATION: y
    which hardware: 2
    additional module: y
    Quality or sound: 1
    Are your setting right: y
    After installation it asks to reboot: y
