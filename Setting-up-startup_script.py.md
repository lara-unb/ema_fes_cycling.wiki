Don't you just wish you could turn on your Raspberry Pi and get all systems running automatically, without the need of a mouse/keyboard/screen? Better yet, if something goes wrong, have everything restart too? Well, if that's what you're looking for, you're in the right place. This is a brief tutorial describing how we set up our Raspberry Pi to automagically run our scripts living in a specific USB flash drive.

There are a few steps to get set this up:

1. Create your custom `startup_script.py`
2. Include an entry in `fstab` so that the USB flash drive is mounted at a specific path
3. Set up `udev` rules so hardware is mounted at a specific path
4. Configure `crontab` to run your script on startup

## Create your custom `startup_script.py`

The sample script below assumes we have a list of scripts we want to run and keep alive. Using the `Popen` module from Python, we start new processes for each script and check every 100 ms if each one of them is still running... If not, we open a new process from the same script source

`from subprocess import Popen, PIPE`
`import time`
 
`running_procs = [`
    `Popen(['python','/media/EMA_TRIKE/ema_trike_mp/main.py'], stdin=PIPE, stdout=PIPE, stderr=PIPE)`
`]`

`print 'ema_trike running' `
 
`while running_procs:`
    `for proc in running_procs:`
        `retcode = proc.poll()`
        `if retcode is not None: # Process finished.`
            `print 'ema_trike stopped. restarting...'`
            `running_procs.remove(proc)`
            `running_procs.append(Popen(['python','/media/EMA_TRIKE/ema_trike_mp/main.py'], stdin=PIPE, stdout=PIPE, stderr=PIPE))`
    `else: # No process is done, wait a bit and check again.`
        `time.sleep(.1)`
        `continue`
 
    `# Here, `proc` has finished with return code `retcode``
    `if retcode != 0:`
        `"""Error handling."""`
    `handle_results(proc.stdout)`

## Include an entry in `fstab` so that the USB flash drive is mounted at a specific path
## Set up `udev` rules so hardware is mounted at a specific path
## Configure `crontab` to run your script on startup