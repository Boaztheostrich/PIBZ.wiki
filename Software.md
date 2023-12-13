


# Raspbian Install
Install Raspberry Pi Imager From the [Raspberry Pi Website](https://www.raspberrypi.com/software/)

Once installed you should see a screen like this:

![image](https://github.com/Boaztheostrich/PIBZ/assets/81034456/bf5cd235-e173-4bcc-b826-0be6e7faaf76)

Click "Choose OS" than select the **Bullseye Flavor** of Raspberry Pi OS (64 bit)

(The latest Raspberry Pi OS at time of writing is Bookworm, **which does not work with this touchscreen in my testing**)

There are multiple options for Bullseye, I used full in my testing.

![image](https://github.com/Boaztheostrich/PIBZ/assets/81034456/4b2ff0f8-9817-4237-a766-e295393c5057)
(The top option in the photo, the exact name may be different depending when you read this)

(Note you may have to scroll down and push "Raspberry Pi OS (Legacy)" to see all of the options)
![image](https://github.com/Boaztheostrich/PIBZ/assets/81034456/510d51e3-5a68-467b-9224-0c01b25f8a62)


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

Telling you that all data on the SD Card will be removed, if you have anything you want to save **do it now.**

Once pressed the writing process will take some time.


# First Boot

### Update (optional but recommended)

With every new installation of an operating system I suggest running a system update, this can be done two different ways in the latest Raspbian OS operating systems.

1. Clicking on the blue download icon in the upper right corner.
(if you don't see the blue download icon you may be up to date already)

	You will need to type in the password you created earlier.

	It will take a few minutes to update depending on your network connection and the speed of your SD Card

2. Through the terminal
Either click the terminal icon or go to terminal using (Control+Option+T / Control+Alt+T)
type in:
	```	
	sudo apt update
	```
	Press enter
	```
	sudo apt upgrade
	```
	Press enter

## PIBZ Script

After updating go to terminal (Control+Option+T / Control+Alt+T)

and copy paste the following.

```
git clone https://github.com/Boaztheostrich/PIBZ.git
```

From here you can either continue to type in the commands as you have been doing or you can copy paste them in.

If you are comfortable typing in terminal commands skip down to **Driver Install**

If you would rather copy paste the commands:

go to the file explorer and find the PIBZ folder

Find the README.md

Right click the README.md file and open it in text editor

There will be a link to https://github.com/Boaztheostrich/PIBZ/wiki/Software

Using the browser navigate to this url, you will now be able copy paste the commands.


I suggest docking one window to the right and one to the left this can be done with control + option + left or right arrow key on mac (control + alt + arrow key on windows)

**Note** you can't do Control or Command V into the terminal right click and push paste






# Driver Install

Copy paste into terminal (Control+Option+T / Control+Alt+T) line by line, **pressing enter after each line**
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


Your system will now reboot at which point the touch screen will work! But everything will be upside down depending on how you want the display.

If you would like the display rotated 180 degrees (flipped on the vertical axis) run the below commands in terminal:

```
cd LCD-show/
```
```
sudo ./MPI4008-show 180
```

After this reboot your display should be properly rotated (depending on your preferences) and touch should work!

## Touch Calibration (if needed)
In my experience the default calibration is pretty good, but if you find it to be off in your install you can resolve this by installing a calibration tool.

Open the terminal (Control+Option+T / Control+Alt+T)

and paste in the following line:

```
sudo apt-get install xinput-calibrator
```

This will add a new menu option under Preferences called "Calibrate Touchscreen"

![image](https://github.com/Boaztheostrich/PIBZ/assets/81034456/58f8a50f-659a-4415-8164-f7d1636071d6)

Running this will present you with a calibration where you are asked to touch the crosses with a stylus.

Following calibration you are a given some text to copy to /ect/X11/xorg.conf.d/99-calibration.conf

This can be done by opening a new terminal window and pasting in the following line:

```
sudo nano /ect/X11/xorg.conf.d/99-calibration.conf
```

Then in the "sh" window use the mouse or keyboard to select the calibration text then right click and push copy to copy the text.

In the second terminal window you need to first delete the previous calibration using the backspace key, then right click and push paste.

To save these changes press control+x, then Y, then Enter

I would recommend pasting the following to reboot after:

```
Sudo Reboot
```

# Config Changes
If you run the camera code without changing the Pi's default configuration it will display a memory error, we can resolve this by changing the Pi's configuration by editing the config.txt.

1. Open a terminal window (Control+Option+T / Control+Alt+T)
2. Paste the following line and press enter
	```
	cd /boot
	```
3. Next past this line and press enter
	```
	sudo nano config.txt
	```
4. You will be greated by a large text document which can be overwhelming at first the value we are looking to change is the following:
	```
	# Enable DRM VC4 V3D driver
	#dtoverlay=vc4-kms-v3d
	max_framebuffers=2
	```
5. Change the above text to:
	```
	# Enable DRM VC4 V3D driver
	dtoverlay=vc4-kms-v3d, cma-320
	max_framebuffers=2
	```
	To clarify you are removing the # before dtoverlay and adding the ", cma-320" line
6. To save these changes press control+x, then Y, then Enter
7. Run the following line to apply your changes
	```
	sudo reboot
	```
8. You will now have a functional camera but the display will be rotated, this can be solved by left clicking on the Raspberry Pi in the top left corner and clicking "Screen Configuration"

![image](https://github.com/Boaztheostrich/PIBZ/assets/81034456/aff57961-c245-49c0-aec7-2a815c266c2a)

9. Once open right click on the screen, mouse over, orientation, and left click right

![image](https://github.com/Boaztheostrich/PIBZ/assets/81034456/0d54b6ed-a0fa-40cd-8950-738992992ae6)

Next press apply, and then ok.

Test the touchscreen, and if it is functional you are ready to proceed with the camera code!

# Camera Code

Click on the Raspberry Pi in the top left corner, and then mouse over "Programming" and then "Thonny"

Once in Thonny click the Load button

Navigate to PIBZ

Then click on "button_V3.py"

Now press run and you should see a preview window

Pressing the shutter button should add a photo to a new folder created under you desktop directory named "images"

That file will be titled "pibz_65" with 65 representing the number of photo it is. (we can change that to zero if you care about that value being accurate)

To do this first delete that first photo by right clicking on it and moving it to trash

then go back to the PIBZ folder in your file explorer and right click on the "picture_count.txt" file

Open it with the text editor, and change the value to 0, then save the file and rerun the "button_V3.py" file in Thonny

**Congratulations, you are now a proud owner of a PIBZ**

---
If you have any trouble feel free to reach out by creating an issue, or leaving a comment on YouTube, I would love to see your builds tag me @boaztheostrich on insta if you want to share!
