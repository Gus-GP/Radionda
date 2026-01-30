# Radionda
An SDR-based signal detection system that monitors radio frequencies and alerts users through Arduino-controlled peripherals

## Hardware
This project utilizes the following hardware components:

- Raspberry Pi 4 (Raspberry Pi OS 64-bit & 32GB SD)
- NESDR Mini 2 R820T2 SDR & DVB-T
- Arduino Uno

## Set up procedure

- Image a 32 GB SD Card with Raspberry Pi OS 64-bit using the raspberry pi imager

### Linux Environment Setup

#### Step 1: Update All Packages
First, update all packages to ensure you have the latest software:

```
sudo apt update && sudo apt upgrade -y
```

#### Step 2: Install Dependencies
Install the required packages for compiling RTL-SDR drivers:

```
sudo apt install git cmake libusb-1.0-0-dev build-essential -y
```

#### Step 3: Clone and Build RTL-SDR Software
Download and compile the RTL-SDR drivers:

```
git clone https://gitea.osmocom.org/sdr/rtl-sdr.git
cd rtl-sdr/
mkdir build
cd build
cmake ../ -DINSTALL_UDEV_RULES=ON -DDETACH_KERNEL_DRIVER=ON
make
sudo make install
sudo ldconfig
sudo cp ../rtl-sdr.rules /etc/udev/rules.d/
```

#### Step 4: Reboot
Reboot to apply all changes:

```
sudo reboot
```

#### Step 5: Test Your NESDR Mini 2
After rebooting and reconnecting via SSH, plug in your NESDR Mini 2 to a USB port and test it:

```
rtl_test
```

You should see output similar to the following, indicating that your device is detected and functioning correctly:

```
rtl_test
Found 1 device(s):
  0:  Realtek, RTL2838UHIDIR, SN: 00000001

Using device 0: Generic RTL2832U OEM
Detached kernel driver
Found Rafael Micro R820T tuner
Supported gain values (29): 0.0 0.9 1.4 2.7 3.7 7.7 8.7 12.5 14.4 15.7 16.6 19.7 20.7 22.9 25.4 28.0 29.7 32.8 33.8 36.4 37.2 38.6 40.2 42.1 43.4 43.9 44.5 48.0 49.6 
[R82XX] PLL not locked!
Sampling at 2048000 S/s.

Info: This tool will continuously read from the device, and report if
samples get lost. If you observe no further output, everything is fine.

Reading samples in async mode...
^CSignal caught, exiting!

User cancel, exiting...
Samples per million lost (minimum): 0
Reattached kernel driver
```


