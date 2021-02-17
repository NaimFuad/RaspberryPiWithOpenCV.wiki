#Headless Setup

If you dont have an external display to be connected to the Raspberry Pi, you can simply use this headless setup in order to setup your Wifi credential and get connected to the Raspberry Pi desktop environment through SSH connection or VNC for desktop.

## Prerequisite
1. Text Editor - [Notepad++](https://notepad-plus-plus.org/downloads/)
2. VNC Viewer - [Real VNC ](https://www.realvnc.com/en/connect/download/viewer/)
3. SSH Client - [Putty](https://www.putty.org/)
4. IP Scanner - [Advanced IP Scanner](https://www.advanced-ip-scanner.com/)

### Steps
1. Download and install Notepad++
2. Plug in SD Card to PC
3. On SD card create a blank file and name it as _wpa_supplicant.conf_ **right click > New > Text Document > delete name including .txt extension > rename it as wpa_supplicant.conf**
4. Open the file using Notepad++
5. Copy the following into file and rename the ssid and psk

`ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev`

`update_config=1`

`country=<Insert 2 letter ISO 3166-1 country code here>`

`network={`

 `ssid="<Name of your wireless LAN>"`

 `psk="<Password for your wireless LAN>"`

`}`

6. Create a blank file and name it as ssh (without any extension