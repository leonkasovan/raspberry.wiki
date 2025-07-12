Download Image Source:  
https://dietpi.com/downloads/images/DietPi_RPi5-ARMv8-Bookworm.img.xz

Setting `sudo nano /boot/firmware/config.txt`
```
hdmi_drive=2 #This force an HDMI mode and enables HDMI audio in DMT modes
arm_64bit=1
usb_max_current_enable=1 # Get rid of power adaptor
os_check=0               # Skip check for The installed operating system (OS) does not indicate support for Raspberry Pi 5
arm_boost=1              # Enable turbo mode (auto-boost when needed)
dtoverlay=vc4-kms-v3d    # Enable KMS mode and its audio
```
