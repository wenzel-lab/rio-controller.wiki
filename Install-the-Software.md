# Raspbian OS

## Write your SD Card
To set up and use the Raspberry Pi board, you must install an operating system first. Raspbian or Raspberry Pi OS is a Debian-based computer operating system for Raspberry Pi board. There are several versions, for the workstation, Raspberry Pi OS 32-bit must be installed.
> **Coming soon:** a pre-built SD card image that contains a full operating system with all the necessary software pre-installed. 

**What you need:**
* A computer with Internet
* A MicroSD card
* A SD card reader (OPTIONAL - Some computers have an integrated SD card reader) 
* A SD card adapter (OPTIONAL - Some SD card readers come with a MicroSD card port)

**How you do:**
* Download the latest .img file from [Raspberry Pi website](https://www.raspberrypi.com/software/operating-systems/).
* Use an adapter to connect your MicroSD card to your computer.
* Use a program such as [Etcher](https://www.balena.io/etcher) or [Raspberry Pi imager](https://www.raspberrypi.com/software/) to flash the .img file onto your MicroSD card.

More detailed information on how to install a Raspberry Pi operating system image onto an SD card can be found [here on the Raspberry Pi website](https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system).

**First boot:**

Connect your Pi to a display, mouse, keyboard, and power. When the Pi first boots, you will be asked to complete a quick setup before rebooting.

# Web App Interface
Once you have installed and configured the Raspberry Pi OS, you can install the Web App Interface:

## **STEP 1 - Enable SPI and Camera**

**Method 1:** Use the graphical tool "Raspberry Pi Configuration". This is found under Menu > Preferences > Raspberry Pi Configuration. Then you simply need to select the "Interfaces" tab and set SPI and Camera to "Enabled".

**Method 2:** From the command line or Terminal window start by running `sudo raspi-config`. This will launch the raspi-config utility:
- Select “Interfacing Options”.
- Highlight the "SPI" option and activate **Select**.
- Select and activate **Yes**.
- Highlight and activate **Ok**.
- When prompted to reboot highlight and activate **Yes**.
- Repeat the previous steps to enable the "Camera".

## **STEP 2 - Install Libraries**

The Python libraries that allow the Webb App Interface to work on your PI are the followings:

```
Flask 1.0.2
Flask-socketio 4.3.2
Werkzeug 0.14.1
Jinja2 2.10
Markupsafe 1.1.0
itsdangerous 0.24
eventlet 0.33.3
spidev 3.6
RPi.GPIO 0.7.1
picamera 1.13
Pillow 9.4.0
```
**Method 1:** Use the terminal window and install each of the above libraries with `pip install`. Example: `pip install Flask==1.0.2`

**Method 2:** Download [requirements.txt](https://github.com/wenzel-lab/open-microfluidics-workstation/blob/master/module-pi/requirements.txt) file and copy it into your Home folder on your Pi. Use the terminal window and install all the libraries with `pip install -r requirements.txt` 

## **STEP 3 - Run the Web App Interface**

Download the [zip file](https://github.com/wenzel-lab/open-microfluidics-workstation/blob/master/module-pi/webapp.zip), copy it, and extract the web app folder into your Home folder.

**Method 1:** Go to the web app folder and double click on `pi_webapp.py`. A programming editor will open the Python file, then run the code.

**Method 2:** Use the terminal window, then `cd webapp` and `python pi_webapp.py`

Use a browser and go to `https://0.0.0.0:5000` to use the Web App Interface