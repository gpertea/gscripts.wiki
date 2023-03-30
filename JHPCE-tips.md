## Running Shiny apps on JHPCE
This little tutorial shows how to run a shiny app server on a JHPCE node in a terminal (no X11 required) and use your local browser to access that shiny app locally through a ssh tunnel. Besides a web browser, a requirement for the local computer (your laptop or desktop PC) is to have a terminal with a working ssh client or any another ssh client software that is able to start a ssh tunnel (on Windows one can use `putty` for that but there are many other ways to get a ssh client or tunnel working on Windows).

The JHPCE environment assumed here is one with a `conda_R` module loaded and the `shiny` package installed (I noticed that `conda_R/4.0.x` already has the `shiny` package installed in its system library).
After getting a **qrsh** session, run the shiny app with the option `host="0.0.0.0"`. Optionally, a different port can be selected with the `port=` option.

For example, if `qrsh` assigned node `compute-086`, take note of this compute node name for later, and start a shiny app like this (I'm using the `runExample()` function here which takes the same parameters as `runApp()`):
```R
 > library('shiny')
 > runExample("03_reactivity", host="0.0.0.0")

Listening on http://0.0.0.0:5792
```
Take note of the port number shown in the `Listening on http://0.0.0.0:....` message (5792 in this example).

If you started your ssh and qrsh session with X11 display forwarding (unlikely), a remote browser window may popup - just close that, it is not pleasant to work on a remote browser through X11 forwarding (too laggy). If X11 display forwarding is not active an error message like this may appear:
```
Failed to open connection to "session" message bus: Unable to autolaunch a dbus-daemon without a $DISPLAY for X11
Running without a11y support!
Error: no DISPLAY environment variable specified
```
This message can be safely ignored -- the shiny app is still running actually, and we'll tunnel it through ssh to your local browser instead, which obviously is much more responsive than a remote browser. 

In order to accomplish that, in a _local_ terminal (on your laptop or desktop PC) start a ssh tunnel through the transfer node with the following ssh command (replace `computer-086` with the compute node name you got for your `qrsh` session where you started the shiny app, and replace 5792 with the port shown in the `Listening on http://0.0.0.0:....` message; also obviously replace _user_ with your JHPCE login name):
```
 ssh -N -L 5792:compute-086.cm.cluster:5792 user@jhpce-transfer01.jhsph.edu
```
If the tunnel started successfully then on your computer point your web browser to the address: http://localhost:5792/
(again, replace 5792 in this example with whatever port was shown in the `Listening on http://0.0.0.0:....` message when the shiny app was started)

