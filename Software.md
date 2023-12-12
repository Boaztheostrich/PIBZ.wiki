# Raspbian Install
Install Raspberry Pi Imager From the [Raspberry Pi Website](https://www.raspberrypi.com/software/)

Once installed you should see a screen like this:

![image](https://github.com/Boaztheostrich/PIBZ/assets/81034456/bf5cd235-e173-4bcc-b826-0be6e7faaf76)

Click "Choose OS" than select Raspberry Pi OS (64 bit)

![image](https://github.com/Boaztheostrich/PIBZ/assets/81034456/2b232262-4603-42bd-aeb1-26f53a80afd6)

(The top option in the photo, the exact name may be different depending when you read this)

Next click "Choose Storage" 

Depending what drives you have installed you may have multiple options

**Be Careful in choosing the Micro SD Card**

In my case this is labeled as Generic Mass-Storage Media - 31.9 GB but it will vary based on your exact card

![image](https://github.com/Boaztheostrich/PIBZ/assets/81034456/d2d0b5f2-a986-4a23-ac5d-f29112426dcf)

Next I would suggest you click the gear icon which will bring you to a menu like this:

![image](https://github.com/Boaztheostrich/PIBZ/assets/81034456/1eb6dfd5-a3b0-4013-b783-e53c21c0f99b)

These are listed as "advanced options" but they are just a simple way to set Wifi and Username before logging on.
(If you see a popup offering to fill in your wifi from system keychain, that is safe to do and may save you some time)

Once you have entered the relevant details push save at the bottom of the page and finally push write

You will get one final warning shown below:

![image](https://github.com/Boaztheostrich/PIBZ/assets/81034456/b0c8520b-533f-45d9-a9ec-3da24236439a)

Telling you that all data on the SD Card will be removed, if you have anything you want to save do it now.

Once pressed the writing process will take some time.


# First Boot

With every new installation of an operating system I suggest running a system update, this can be done two different ways in the latest Raspbian OS operating systems.

The first is by clicking on the blue download icon in the upper right corner.

You will need to type in the password you created earlier.

It will take a few minutes to update depending on your network connection and the speed of your SD Card



The second is through the terminal



After updating go to terminal (Control+Option+T / Control+Alt+T)

and copy paste the following.

```
git clone https://github.com/Boaztheostrich/PIBZ.git
```

go to the file explorer and find the PIBZ folder

Find the README.md

Then go to the software wiki, from there you can just copy paste the rest of the commands


I suggest docking one window to the right and one to the left this can be donw with control option left or right arrow key







you can't do Control or command V right click and push paste






# Driver Install

Copy paste into terminal (Control+Option+T / Control+Alt+T) line by line
```
sudo rm -rf LCD-show
```
```
git clone https://github.com/goodtft/LCD-show.git
```
```
chmod -R 755 LCD-show
```
```
cd LCD-show/
```
```
sudo ./MPI4008-show
```

## Your System Won't Boot Until You Modify config.txt
Unplug power from your Pi

Than remove the SD Card from your device

Reinsert SD Card into your computer than use Textedit (or Notepad) to replace the text inside config.txt with the following
```
# For more options and information see
# http://rpf.io/configtxt
# Some settings may impact device functionality. See link above for details

# uncomment if you get no picture on HDMI for a default "safe" mode
#hdmi_safe=1

# uncomment the following to adjust overscan. Use positive numbers if console
# goes off screen, and negative if there is too much border
#overscan_left=16
#overscan_right=16
#overscan_top=16
#overscan_bottom=16

# uncomment to force a console size. By default it will be display's size minus
# overscan.
#framebuffer_width=1280
#framebuffer_height=720

# uncomment if hdmi display is not detected and composite is being output
hdmi_force_hotplug=1

# uncomment to force a specific HDMI mode (this will force VGA)
#hdmi_group=2
#hdmi_mode=51

# uncomment to force a HDMI mode rather than DVI. This can make audio work in
# DMT (computer monitor) modes
#hdmi_drive=2

# uncomment to increase signal to HDMI, if you have interference, blanking, or
# no display
#config_hdmi_boost=4

# uncomment for composite PAL
#sdtv_mode=2

#uncomment to overclock the arm. 700 MHz is the default.
#arm_freq=800

# Uncomment some or all of these to enable the optional hardware interfaces
#dtparam=i2c_arm=on
#dtparam=i2s=on
#dtparam=spi=on

# Uncomment this to enable infrared communication.
#dtoverlay=gpio-ir,gpio_pin=17
#dtoverlay=gpio-ir-tx,gpio_pin=18

# Additional overlays and parameters are documented /boot/overlays/README

# Enable audio (loads snd_bcm2835)
dtparam=audio=on

# Automatically load overlays for detected cameras
camera_auto_detect=1

# Automatically load overlays for detected DSI displays
display_auto_detect=1

# Enable DRM VC4 V3D driver
dtoverlay=vc4-kms-v3d, cma-320
max_framebuffers=2

# Run in 64-bit mode
arm_64bit=1

# Disable compensation for displays with overscan
disable_overscan=1

[cm4]
# Enable host mode on the 2711 built-in XHCI USB controller.
# This line should be removed if the legacy DWC2 controller is required
# (e.g. for USB device mode) or if USB support is not required.
otg_mode=1

[all]

[pi4]
# Run as fast as firmware / board allows
arm_boost=1

[all]
hdmi_force_hotplug=1
hdmi_force_edid_audio=1
dtparam=i2c_arm=on
dtparam=spi=on
enable_uart=1
display_rotate=3
max_usb_current=1
config_hdmi_boost=7
hdmi_group=2
hdmi_mode=51
hdmi_mode=51
hdmi_drive=2
hdmi_cvt 480 800 60 6 0 0 0
dtoverlay=ads7846,cs=1,penirq=25,penirq_pull=2,speed=50000,keep_vref_on=0,swapxy=0,pmax=255,xohms=150,xmin=200,xmax=3900,ymin=200,ymax=3900
```
On Reboot open terminal (Control+Option+T / Control+Alt+T) and paste the following
```
sudo apt-get install -y xinput-calibrator
```

Looking under Configuration???? You should have an option for touch calibration, run that.

You now need to select and than right click on the text than click copy


example
```
Section "InputClass"
  Identifier "calibration"
  MatchProduct "ADS7846 Touchscreen"
  Option "Calibration" "4005 95 183 3924"
  Option "SwapAxes" "1"
  Driver "evdev"
EndSection
```
```
Sudo nano /usr/share/X11/xorg.conf.d/99-calibration.conf
```
Right click than click paste

Control + X, Yes, Enter

You should now have a functional touchscreen.

# Camera Code

