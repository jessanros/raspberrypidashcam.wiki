Welcome to the raspberrypidashcam wiki!

### Steps
 - Install Raspbian Stretch with desktop and recommended software
 - Install and calibrate 5 inch HDMI Touch Screen for Raspberry Pi
 - - https://www.ebay.com/itm/5-inch-HDMI-Touch-Screen-TFT-LCD-Panel-Module-Shield-800X480-For-Raspberry-Pi-/311872272215
 - Install OpenAuto to easily install Android Auto on your Raspberry Pi
 - - https://github.com/f1xpl/openauto.git
 - (Optional) Create your own Wifi Hotspot to connect to your car wirelessly. I used a common USB Wifi dongle
 - - https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md
 - Connect the Raspberry Pi camera. The software provided will manage the camera for you!
 - - Don't forget to turn on Camera using raspi-config!
 - - https://www.ebay.com/itm/5MP-Camera-Sensor-Module-Board-1080P-Webcam-Video-For-Raspberry-Pi-3-Model-B-B/113729175785?epid=13023257937&hash=item1a7ac980e9:g:o3MAAOSw7bla~ohe
 - Make sure everything loads on start up!
 - - I found the best way is to modify LXDE autostart file
 - - - sudo nano /etc/xdg/lxsession/LXDE-pi/autostart
 - - Add any lines that you would run on the command line after a @ sign
 - - - for example @sh /home/pi/cam/launch.sh
