**Follow the instructions from top to bottom**

## Software Install

1.  Download image file from [Repository Releases](https://github.com/spoojary02/Work_MeterGateway/releases).
2.  Write image to Micro-SD Card:
    *   Windows: [win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)
    *   Ubuntu: right click image file and select **Open With >> Disk Image Writer**.

## Hardware Setup

1.  Put Micro-SD Card in Raspberry Pi: metal contacts facing toward the board and to the back end of the socket
2.  Connect the red and black terminals in the back to the respective wires from the meter
3.  Connect the USB power cable of the meter to a USB power source.
4.  Connect coaxial power supply cable to the terminal in the back.
5.  Plug the power into the Z-Wave unit.

## Network Setup

1.  Go into your router.
2.  Initiate WPS sequence on the router.
3.  Press the black button on the back of the gateway until WPS succeeds.
4.  For the Z-Wave Unit, repeat the WPS process, or use a Ethernet cable.

## Gateway Configuration

1.  Using the router's DHCP table, figure out the gateway's local IP address.
2.  SSH into the gateway (use tools like [Putty](http://www.putty.org/)).
3.  In SSH, move to /etc: **cd /etc**
4.  Open meter.cfg in text editor: **vi meter.cfg**
5.  Enter the meter ID below the last line.  

    <u>The file should look like this:</u>  
    60  
    Meter ID (if any)  
    ...  
    for all meter IDs.

6.  Exit from vi (Type on keyboard in that order, ignoring spaces and commas): **[esc], :, w, q, [enter]**

## Z-Wave Setup

1.  Using the router's DHCP table, figure out the Z-Wave Unit's local IP address.
2.  Go into the Z-Wave Unit: **Username: root, Password: 1234**
3.  Go into the Z-Wave Configuration Section: **Username: admin, Password: admin**
4.  Go to: **Device Configuration >> Include Device**
5.  Open the cover of the Z-Wave Sensor.
6.  Click Include Device button.
7.  Press the button on the Z-Wave sensor.
8.  Once the sensor and the unit pairs, change the name to an appropriate name: **>> Devices**
9.  Make an appropriately named room: **>>Rooms**
10.  Change all devices to belong to this room: **>>Devices**
11.  Make Scenes for each sensor: **>>Scenes**
12.  Make Triggers for all sensors: **>>Triggers**

## Cloud Setup

1.  Register for a SAYA account
2.  Log into the SAYA server with your registered email and account at [sayacoral.saya.life](sayacoral.saya.life)
3.  From the list of customers, select your account and click on **Customer Details**
4.  Go to: **>>Configure Devices**
5.  Enter: **Meter ID, Gateway MAC, Z-Wave MAC**
6.  Select: **Set**

## App Setup

1.  Download the app from _Google Play Store_ or _Apple App Store_
2.  Open the app and log in with your SAYA account's registered email and SAYA account password.