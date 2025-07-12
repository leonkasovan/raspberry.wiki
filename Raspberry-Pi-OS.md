Download Image Source:  
https://downloads.raspberrypi.com/raspios_lite_arm64/images/raspios_lite_arm64-2025-05-13/2025-05-13-raspios-bookworm-arm64-lite.img.xz  

Setting `sudo nano /boot/firmware/config.txt`
```
arm_64bit=1
usb_max_current_enable=1 # will force the Pi5 to allow full current to USB devices and disable the confimr boot from USB prompt
os_check=0 # Skip check for The installed operating system (OS) does not indicate support for Raspberry Pi 5
arm_boost=1           # Enable turbo mode (auto-boost when needed)
```
