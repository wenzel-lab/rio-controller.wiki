# Strobe Illumination Concept
Strobe illumination is a method used to capture high speed motion by, instead of using a high speed camera, a strong light is flashed against the subject for a fraction of a second in an otherwise unlit environment.  The camera will thus be exposed to light only for this brief moment and would be similar to using a professional camera with an exposure time setting of the period for which the light was illuminated.  Since LEDs and strobes can be illuminated and shut off instantaneously, the exposure time achievable is nearly infinitely short.  The more sensitive the camera and more powerful the light, the shorter exposure times can be achieved and thus faster motion can be captured.

# Camera Selection
The following factors should be considered:
* Global shutter or rolling shutter
* Strobe signal output
* Pixel size / sensor size / sensitivity
* Hardware strobe output and global clear input
* Optics
* Colour or mono

## Rolling Shutter
The more common and cheaper cameras use a rolling shutter.  This means that each line in turn is cleared/zeroed, then collects light (exposure) for a set period, then gets read back.  This means that each line is in a different state of light integration.  A good explanation can be found [here](https://picamera.readthedocs.io/en/release-1.13/fov.html#theory-of-operation), under "exposure time".  If strobe illumination is used in an otherwise dark environment, this would result in an image that is part lit and part dark.  There are ways to make strobe lighting work with rolling shutters:
* Some camera boards, such as the Arducam B0031 with OV5642 sensor feature a global reset input (FSIN).  This will clear all lines simultaneously and start exposure of the whole image.  A strobe can then be fired during this frame and the image collected with the rolling shutter during the next frame.  This would require an external circuit to manage the global reset input and strobe timing.  This method requires two frames per image.  One for exposure, the next for reading back.
* Long exposure times.  Allow the rolling shutter to clear an entire frame, fire the strobe, then collect the image during the next rolling shutter.  Similarly, this requires two frames per image.  The camera exposure time setting has to be at least the time required to read back an entire frame plus the illumination time of the strobe.

