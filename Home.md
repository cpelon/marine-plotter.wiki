
<img width="1655" alt="Screenshot 2023-10-23 at 5 19 09 PM" src="https://github.com/cpelon/marine-plotter/assets/1221883/3f40dc5b-0de9-4f01-82c0-fc39608e879d">

I am building an marine chartplotter for my 1996 Tiara 3100 Open. The current plan is to use a Raspberry Pi 4 with [OpenCPN](https://github.com/OpenCPN/OpenCPN), [SignalK](https://github.com/SignalK), Maiana AIS, and other open source marine chartplotter software. 

OpenCPN
https://opencpn.org/wiki/dokuwiki/doku.php?id=opencpn:developer_manual:developer_guide:compiling_linux
sudo apt install libglew-dev
sudo apt-get install python3-launchpadlib
sudo add-apt-repository ppa:wxformbuilder/wxwidgets
git clone https://github.com/OpenCPN/OpenCPN.git

GPS
install gpsd, then run gpsmon

PICAN Hat
Setup instructions: https://seabits.com/set-up-signal-k-and-grafana-on-raspberry-pi-with-pican-m-nmea-2000-board/
View data in terminal: candump can0

Analog Engine Data
https://github.com/SignalK/SensESP