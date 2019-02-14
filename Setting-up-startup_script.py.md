Don't you just wish you could turn on your Raspberry Pi and get all systems running automatically, without the need of a mouse/keyboard/screen? Better yet, if something goes wrong, have everything restart too? Well, if that's what you're looking for, you're in the right place. This is a brief tutorial describing how we set up our Raspberry Pi to automagically run our scripts living in a specific USB flash drive.

There are a few steps to get set this up:

1. Create your custom `startup_script.py`
2. Include an entry in `fstab` so that the USB flash drive is mounted at a specific path
3. Set up `udev` rules so hardware is mounted at a specific path
4. Configure `crontab` to run your script on startup

## Create your custom `startup_script.py`
## Include an entry in `fstab` so that the USB flash drive is mounted at a specific path
## Set up `udev` rules so hardware is mounted at a specific path
## Configure `crontab` to run your script on startup