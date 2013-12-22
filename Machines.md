The system uses two boxes per stream, plus the web server to index all the streams.

 * The first box I call the "collector". This system runs flumotion, It is the system running inside the venue which does a very light encode of the video/audio into a 1 or 2mbit FLV stream. This stream is sent up to the other box that I call the "encoder". This is normally one of Carl's machines that is not doing video mixing (Normally the one connected to the TwinPac).
 * The second box I call the "encoder". This is a system that runs in the cloud (get some AWS credits from Amazon!). It's a very beefy machine (normally an large or x-large) machine. This takes the FLV stream and encodes it into the different formats that are needed by the clients (such as WebM, H264, etc). A script on the server runs which tells the website that this machine exists (register.py).

There are a bunch of things to make this set up.

 * Set up scripts - this is a bunch of shell scripts which sets up an encoder or collector machine. It basically just gets all the required dependencies and then installs flumotion.
 * Configuration pusher (flumotion-config directory) - When you have multiple rooms it sucks when you have to make a change on each on individually. This config pusher takes a template and populates it with values and then scp's it to the machines. Makes making a change on every machine quicker. You don't need this if you are only streaming 1 room (as it's easier to SSH into it).
 * Watchdog - This runs on each of the machines and restarts any of the flumotion components which die. Run it on both the collector and encoder.
 * Register - This basically tells the website that the encoder is up and running and how many clients are connected.