# Operating
## Welcome
Following these instructions you'll be able:
* Get flumotion streaming collector running
* Get flumotion streaming encoder running
* Register the encoder with the website
* Start the watchdog on the encoder

## Get the collector running
Assumption this collector has worked before.

All of this is on the encoder.

1. Modify file /usr/share/etc/flumotion/managers/default/planet.xml
Look for &lt;flow name="default">
Under here update &lt;property name="uri">dvswitch://DVSWITCHHOST:2000&lt;/property>
replacing DVSWITCHHOST with your dvswitch's host name.
Next look for &lt;component name="fgdp-audio-video" (really we're going to the end of the file
Under here update &lt;property name="host">ENCODERHOST&lt;/property> replacing ENCODERHOST with the host name or IP address of your encoder.
2. Restart flumotion
`sudo service flumotion restart`

## Get the encoder running
Assumptions
* The encoder has worked before
* The room (or organization / event) has already been setup on the website
* The website has already been setup
* The is SSH access to the encoder

1. Start tmux, we don't want the stream going down because your local network hiccuped
`tmux` (`tmux attach` will get you back into an existing session)
2. Start flumotion
`sudo service flumotion start`
3. cd into the register directory and run the register in a while loop
`cd timvideos-streaming/tools/register`
`while true; do python register_wrapper.py -g ROOMNAME -m USER:PASSWORD@localhost:7531 -s "SECRET" ; sleep 3 ; done`
Where ROOMNAME is the room name or event name, USER:PASSWORD is the same as it is in the flumotion config file on the encoder, SECRET is the secret on the website.
4. Next we make a new  window in tmux and run the watchdog
Ctrl-B, c for a new window in tmux
`sudo -s`
5. cd to the watchdog directory
`cd timvideos-streaming/tools/watchdog`
6. run the watchdog in a while loop
`while true; do python watchdog_wrapper.py -m USER:PASSWORD@localhost; sleep 1; done`
Where USER:PASSWORD is the same as in the config file
This script restarts the flumotion service if any of subparts of flumotion go hungry for 30 seconds.

These instructions assume:
A collector has already been setup and has worked before
An encoder has already been setup and has worked before
The website portion has already been setup