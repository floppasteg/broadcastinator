# Web interface

As of this writing the web interface is very simple.

On the bottom you see 5 buttons. All except one labeled "Emergency Stop" need to be held down for 2 seconds (with "Emergency Stop" requiring to be held for 5 seconds)

**Start**, normally, starts the livestream. If however the `start` property on the master configuration is set, the livestream will start with a screen specified in the assets configuration file. Once the time has passed, then will the channel actually start broadcasting. It does nothing if you press it while a program is already running.

**Override** opens up the rest of the control panel. This is here to prevent accidentally modifying the program while it is running. If this is pressed before the Start button to forcefully start a program ignoring any timers set in the configuration file

**Shutdown** has two buttons, one for a "soft" shutdown and one for a "hard" shutdown. "soft" means there will be a "goodbye" card shown, usually reserved when the last program ends. "hard" means the broadcast will suddenly stop with a black screen.


**Emergency Stop** essentially exits the entire program (the actual program not the livestream) from the web console. *Once this has triggered, reloading the web interface will result in a blank page.*