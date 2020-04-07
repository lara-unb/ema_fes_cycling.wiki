Welcome! (: In this guide, we’ll walk you through how to setup our FES cycling PC system. Then we’ll show you how to operate and monitor everything you need in order to conduct a training session. You’ll need to connect and power a bunch of things, then press some buttons and... That’s it, done! Trust me, it’s somewhat like that, you’ll see.

Considering the mechanical setup was correctly performed, follow the next steps to initialize and operate the system.

`INSERT PICTURES HERE`

## Step 1: Setup

Before we can do anything, we need to ensure things are connected, in the right place, turned on and good to go. Both hardware and software. So, when ready, follow these instructions to make sure everything is prepared for takeoff.

**Hardware**

1. Power the stimulator and the PC then turn them on.
2. Connect the stimulator and the IMU dongle to the USB ports.
3. Check if the emergency button is released and connect it to the stimulator.
4. Secure the emergency button to a convenient spot.
5. Place the adhesive electrodes according to `REF HERE`
6. Attach IMU7 to the trike crank arm as in `REF HERE`

**Software**

Now, on the PC, just open the Terminator app and press `Ctrl+Shift+E` to launch two terminal instances and to vertically split the window.

In the next step, we’ll kick it off bringing all the magic tricks to see our pilots cycling!

## Step 2: Start It

Considering the 10 min passive warm-up with no stimulation has already been performed with the trike pilot, followthese steps to begin the stimulation.  Similarly to the warm-up procedure, someone in front of the trike shouldmanually drive the crank, assisting the pilot while the stimulation intensity is still low.
1. Turn on the IMU and keep the crank arm steady and perpendicular to the ground as in `REF HERE`.
2. Enable Science Mode on the stimulator.
3. On terminal 1 execute: `roslaunch ema_fes_cycling trike.launch`
4. On terminal 2 execute: `rqt`

At this point everything should be up and running. There should be no error messages in the terminal. The second command opens a new window to operate the system and it might be necessary to re-import the standard layout. So now you’re going to remove the perspective and reload it. To do so, follow the next steps.

1. On the top menu bar of the interface window, click on Perspectives and select any other layout from the list. 
2. Come back to the Perspectives menu, select Remove Perspective and click on _EMA_Trike_v2._
3. In the Perspectives menu, click on Import, go to _/home/git/ema_fes_cycling/_ and select the _EMA_Trike_v2_ file. 
4. Now the layout should be similar to `REF HERE`

On the left there are 4 different plots. On top, the crank angle is displayed and the other 3 plots below display the electric current on each channel pair.

The Dynamic Reconfigure section on the right is where you can make some modifications on the fly. This includes enabling/disabling the stimulation channels, increasing/decreasing intensity and changing activation angles. We’ll show you how it works:

1. In the drop-down list, click on ema and select server.
2. Enable the channel pairs being used (all but 5-6) by checking the respective checkboxes.
3. Now, increase the intensity on channels 1-2 to 2 mA by typing 2 on one of the slider labels.
4. Keep increasing the current in steps of 2 mA until 10 mA and observe the plot to see the intensity when each
channel is active.

**WARNING:** The slider will rapidly boost the intensity if you click and hold or if you scroll with two fingers over it. This will cause a sudden peak in the stimulating current, so be careful. This is an unwanted behavior intrinsic to rqt itself and we’re aware of it. So, play it safe, we’re watching you...

Note that there are other ways to modify the intensity. Instead of typing the value you can drag the slider or click on it. It’ll only increase the current two steps at a time as a security measure.

The currents of each channel pair are linked by default and it’s the same with activation angles, so their current and angles will follow each other. The procedure is the same to operate the other stimulation channels.

Now you should be able to operate the system in a training session. Congrats, you’ve made it! In the next step, we’ll show you how to quit. Well, not that we want you to be a quitter but an ending is always necessary for a new beginning, right?

## Step 3: End It

Follow these steps to turn off the system and finish the training.

1. Press the red X in the upper left corner to close the interface.
2. In terminal 1 press `Ctrl+C` to finish.
3. Turn off the PC, IMU and the stimulator.
4. Disconnect, gather and pack the equipment.

That’s it, you’re done! See how you just had to connect some stuff and press some buttons? If you liked it and want to keep learning, there’s a lot more in this manual for you. So, come with us and let’s explore!

To be continued...