This tutorial was made when you need a portable Ubuntu system with ROS running in a portable storage device.

Before following any steps in this tutorial first you need to have the following items:
* Computer/Notebook with at least 2 USB ports.
* USB Pendrive (8GB or more) - Used to put the Ubuntu Installer
* External storage Device - **Recommended USB3.0 or 3.1 connection interface**:
  * USB Pendrive (64GB or more)
  * External HD (500GB or more)
  * **Recommended option:** External SSD (128GB or more) - You can buy an SATA SSD and external USB adaptor (3.0+)

## Step 1: Create a bootable USB installer stick 

First you need to download Ubuntu Desktop Image using the links below (source Ubuntu.com):
* **(Recommended)** Version 64Bit 18.04.4 LTS: [Link from Ubuntu.com](http://releases.ubuntu.com/18.04.4/ubuntu-18.04.4-desktop-amd64.iso)
* Version 64Bit 16.04.6 LTS: [Link from Ubuntu.com](http://releases.ubuntu.com/16.04.6/ubuntu-16.04.6-desktop-amd64.iso)

After download the image follow the tutorial below to burn the image on a USB stick:
* Windows tutorial: [Link from Ubuntu.com](https://ubuntu.com/tutorials/tutorial-burn-a-dvd-on-macos#1-overview)
* MacOS tutorial: [Link from Ubuntu.com](https://ubuntu.com/tutorials/tutorial-create-a-usb-stick-on-windows#1-overview)

## Step 2: Installing Ubuntu on your External Device

First you need to open this tutorial in your cellphone or another computer because now we will use the computer BIOS to iniciate the Ubuntu Installer from USB stick you just created. To know how to access your BIOS settings and BOOT choose configuration when the computer is starting search on Google your Motherboard model or Notebook model/serial number. 

Follow the next steps:
* Connect both Pendrive USB with the installer and the external storage device. 
* Restart your computer and press the designated buttons to open BOOT setup.
* Choose the USB storage (Pendrive) in the boot menu as your boot option.
  * If you cant find any USB storage option search on google how to change your `BIOS configuration` to have the option `USB-awake enabled` and `UEFI BOOT` with `Legacy enabled`. 
* After Ubuntu Installer start choose the option to `Install Ubuntu`.
* Use the following tutorial, [Tutorial link](https://askubuntu.com/questions/343268/how-to-use-manual-partitioning-during-installation), to manual partitioning Ubuntu during installation. See the next important information:
  * In **Step 3** change your `Device for Boot loader installation` to be your External Storage Device (really important)
  * If you have a big external storage device (128GB or more) and want to make an extra partition to be like an USB pendrive (that could be seeing in Windows and Ubuntu) make your `/home` in **Step 6** half the space left. After the install you make the left space as an NTFS partition (using GParted or using Computer Management on Windows - _Search Google how to do it_) 

# Step 3: Install ROS:

Go to the page [1.Installing on PC](https://github.com/lara-unb/ema_fes_cycling/wiki/1.-Installing-on-PC#step-2-install-ros) in this wiki and follow to tutorial from **Step 2**.


