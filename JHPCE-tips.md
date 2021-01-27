### Running Shiny Apps on JHPCE
After getting a **qrsh** session, run the shiny app with the option `host="0.0.0.0"`. Optionally, a different port can be selected with the `port=` option, if the default port is taken already (e.g. by another user running a shiny app on the same compute node.)

For example, if `qrsh` assign node `compute-086`, make note of the compute node name and start a shiny app like this (I'm using the runExample() here which take the same parameters as runApp()):
```
 > library('shiny')
 > runExample("03_reactivity", host="0.0.0.0")
```
Then in another _local_ terminal (on your laptop or desktop PC), start a ssh tunnel through the transfer node (replace 7564 with the port you set if you changed the default port):
```
 ssh -N -L 7564:compute-086.cm.cluster:7564 user@jhpce-transfer01.jhsph.edu
```
If the tunnel started successfully, then on your local computer start a browser session and point your browser to http://localhost:7564/
