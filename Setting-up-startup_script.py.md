Don't you just wish you could turn on your Raspberry Pi and get all systems running automatically, without the need of a mouse/keyboard/screen? Better yet, if something goes wrong, have everything restart too? Well, if that's what you're looking for, you're in the right place. This is a brief tutorial describing how we set up our Raspberry Pi to automagically run our scripts living in a specific USB flash drive.

There are a few steps to get set this up:

1. Create your custom `startup_script.py`
2. Include an entry in `fstab` so that the USB flash drive is mounted at a specific path
3. Configure `crontab` to run your script on startup
4. Set up `udev` rules so hardware is mounted at a specific path (optional)

## Create your custom `startup_script.py`

The sample script below assumes we have a list of scripts we want to run and keep alive. Using the `Popen` module from Python, we start new processes for each script and check every 100 ms if each one of them is still running... If not, we open a new process from the same script source.

```
from subprocess import Popen, PIPE
import time
 
running_procs = [
    Popen(['python','/media/EMA_TRIKE/ema_trike_mp/main.py'], stdin=PIPE, stdout=PIPE, stderr=PIPE)
]

print 'ema_trike running'
 
while running_procs:
    for proc in running_procs:
        retcode = proc.poll()
        if retcode is not None: # Process finished.
            print 'ema_trike stopped. restarting...'
            running_procs.remove(proc)
            running_procs.append(Popen(['python','/media/EMA_TRIKE/ema_trike_mp/main.py'], stdin=PIPE, stdout=PIPE, stderr=PIPE))
    else: # No process is done, wait a bit and check again.
        time.sleep(.1)
        continue
 
    # Here, `proc` has finished with return code `retcode`
    if retcode != 0:
        """Error handling."""
    handle_results(proc.stdout)
```

This script can be saved anywhere, but in this example I kept it in `/home/pi/startup_script.py`.

## Include an entry in `fstab` so that the USB flash drive is mounted at a specific path

In the script above, we consider that there is a script `main.py` at `/media/EMA_TRIKE/ema_trike_mp/`. For that to work as expected, we need to guarantee that the USB flash drive we hold that code in will always be mounted at `/media/EMA_TRIKE` and that main.py is in a folder named `ema_trike_mp`.

That's where [`fstab`](https://help.ubuntu.com/community/Fstab) comes in. The configuration file `/etc/fstab` contains the necessary information to automate the process of mounting partitions. In a nutshell, mounting is the process where a raw (physical) partition is prepared for access and assigned a location on the file system tree (or mount point). To achieve what we want, we can edit `/etc/fstab` using any text editor and add the following line to it:

```
UUID=56F4-0396 /media/EMA_TRIKE vfat uid=1000,gid=1000,umask=007 0 0 nofail
```

For each USB flash drive, you need to add a line like that with their specific UUID. To figure out what that is, run the command `blkid -t TYPE=vfat -sUUID` in the terminal right after plugging it in a USB port.

## Configure `crontab` to run your script on startup

Now that `startup_script.py` is able to reliably find the script it's supposed to keep alive in the same path, we need a way to tell Linux to run it as soon as the system boots. The way we do that is through a [cron](https://help.ubuntu.com/community/CronHowto) job, set through a file called `crontab`.

To edit the root crontab, run the command `sudo crontab -e` in a terminal. You'll probably have to choose an editor, I like to use [nano](https://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/). Adding the following line to the `crontab` will do the trick:

```
@reboot python /home/pi/startup_script.py &
```

What that line is saying is that we want to run the command `python /home/pi/startup_script.py &` right after Linux boots up. The trailing ampersand directs the shell to [run the command in the background](https://bashitout.com/2013/05/18/Ampersands-on-the-command-line.html).

## Set up `udev` rules so hardware is mounted at a specific path

Similar to fstab, [`udev`](http://reactivated.net/writing_udev_rules.html) rules allow us to tell Linux how to deal with specific devices plugged in the USB port. This step isn't absolutely required, but will be helpful if you need to communicate with devices in your script and want them to be reliably mounted to the same path. For EMA Trike I created the following `ema.rules` file, which I keep in the [appropriate folder for custom udev rules](https://linuxconfig.org/tutorial-on-how-to-write-basic-udev-rules-in-linux) (`/etc/udev/rules.d/`):

```
# IMU devices get mounted to /dev/imu
SUBSYSTEM=="tty", ATTRS{idVendor}=="2476", ATTRS{idProduct}=="1020", SYMLINK+="imu"
SUBSYSTEM=="tty", ATTRS{idVendor}=="2476", ATTRS{idProduct}=="1030", SYMLINK+="imu"

# Stimulator devices get mounted to /dev/stimulator
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="HMCYIM2B", SYMLINK+="stimulator"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="HMCX9Q6D", SYMLINK+="stimulator"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="HMQYVD6B", SYMLINK+="stimulator"

# UI devices get mounted to /dev/ui
SUBSYSTEM=="tty", ATTRS{idVendor}=="2341", ATTRS{idProduct}=="0042", ATTRS{serial}=="8533433303235161B0E1", SYMLINK+="ui"
```

What that file does is associate multiple codes that identify a device with a specific path. To figure out what these identifiers (`idVendor`/`idProduct`/`serial`) are for a specific device, run the command `lsusb` or `dmesg | tail` in the terminal right after plugging it in a USB port.

By the way, I also symlink that file to the home folder for visibility, using the command `ln -s /etc/udev/rules.d/ema.rules /home/pi/ema.rules`. Feel free to do that, if you feel like you should.