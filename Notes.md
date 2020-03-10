Camera LED modes:
https://www.raspberrypi.org/forums/viewtopic.php?f=43&t=190314
* In /boot/config.txt add line disable_camera_led=2
* "If 2, the camera LED GPIO will go low on a frame start, and high on frame end."
* We trigger on low->high = frame end.

Change camera LED GPIO pin and mode in dt-blob:
https://www.raspberrypi.org/documentation/configuration/pin-configuration.md
* Get latest copy of dt-blob.dts here: https://github.com/raspberrypi/firmware/blob/master/extra/dt-blob.dts.
* Different for each version of RPi - edit correct section for your RPi.
* On RPi4b, add CAMERA_0_LED, pin5, internal, output, normally high
* Copy over dt-blob.dts to your RPi - can use WinSCP from Windows.
* Make sure you have the Device Tree compiler installed: "sudo apt-get install device-tree-compiler".
* Go to location of your dt-blob.dts and run "sudo dtc -I dts -O dtb -o /boot/dt-blob.bin dt-blob.dts.".
* Reboot

Install Python SPI library:
https://www.raspberrypi-spy.co.uk/2014/08/enabling-the-spi-interface-on-the-raspberry-pi/

Vimba:
* Download Vimba: https://www.alliedvision.com/en/products/software.html
* Install and setup path: https://cdn.alliedvision.com/fileadmin/content/documents/products/software/software/Vimba/appnote/Vimba_installation_under_Linux.pdf
* Install VimbaPython: https://github.com/alliedvision/VimbaPython
* Install OpenCV using "sudo apt install python3-opencv", not pip3
* (sudo apt-get install libjasper-dev)?
* (sudo apt-get install libatlas-base-dev)?

