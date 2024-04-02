ARDOP comes in many flavors and versions, but the main stable implementations are:
* [ARDOPc v1](http://www.cantab.net/users/john.wiseman/Documents/ARDOPC.html) by John Wiseman, for Linux
  - Consider Peter LaRue's fork [ardopcf](https://github.com/pflarue/ardop) instead. It includes many [improvements and bug fixes](https://github.com/pflarue/ardop/blob/master/changelog.md).
* [WIN_ARDOP v1](https://ardop.groups.io/g/users/files) by Rick Muething, for Windows

These are the versions currently supported by Pat. ARDOP v2 appears to be [abandoned](https://github.com/la5nta/pat/issues/148#issuecomment-483914337).

Jason / KM4ACK has made a great [video tutorial](https://youtu.be/sC79JU-HB_s) showing the basic setup on a Raspberry Pi.

## Configuration

To install and configure ARDOP, follow the instructions from the authors (links are at the top of this page).

Here is a short summary for the Raspberry Pi:
```bash
# Download and install ardopc (URL is for the Raspberry Pi version)
$ wget 'http://www.cantab.net/users/john.wiseman/Downloads/Beta/piardopc' -O /tmp/ardopc
$ sudo install /tmp/ardopc /usr/local/bin/

# Find the correct sound card identifier (See video tutorial and John Wiseman's comments)
$ aplay -l
...

# Configure sound devices (You may need to change "plughw:1,0" depending on above aplay output)
$ echo 'pcm.ARDOP {type rate slave {pcm "plughw:1,0" rate 48000}}' > ~/.asoundrc
```

The default [Pat config](/la5nta/pat/wiki/The-command-line-interface#configure) should be sufficient for standard deployments. Detailed information on each field is described [here](https://godoc.org/github.com/la5nta/pat/cfg#ArdopConfig).

On Linux, it is recommended to install the ARDOPc binary to `/usr/local/bin/ardopc`.

## Usage

First you'll need to find the node you want to connect with. Several options are available, but here is one:
```bash
# List all ARDOP stations with the LA prefix (nodes in Norway), sorted by distance
$ pat rmslist -s -m ardop LA
callsign  [gridsq] dist    Az mode(s)              dial freq    center freq url
LA1J      [JO28UP] 172    174 ARDOP 2000        3.601.50 MHz   3.603.00 MHz ardop:///LA1J?freq=3601.5
...
```

After starting the ARDOP application, you should be able to connect to a remote station by using the URL listed in the example above:
```bash
# Connect to a remote station (omit ?freq=... if you don't have/want rig control)
$ pat connect ardop:///LA1J?freq=3601.5
```

To allow inbound P2P connections, add the command line argument `--listen` while running ardop in the interactive mode:
```bash
$ pat --listen="ardop" interactive
2019/09/22 17:41:29 ARDOP TNC (ARDOP TNC_1.0.4.1i-BPQ) initialized
2016/09/22 17:41:29 Listening for incoming traffic (ardop)...
> _
```

...or using the web GUI:
```bash
$ pat --listen="ardop,winmor,ax25,telnet" http
2019/09/22 17:44:04 ARDOP TNC (ARDOP TNC_1.0.4.1i-BPQ) initialized
2019/09/22 17:44:04 WINMOR TNC v1.5.7.0 initialized
2019/09/22 17:44:04 Listening for incoming traffic (ardop,winmor,ax25,telnet)...
2019/09/22 17:44:04 Starting HTTP service (localhost:8080)...
```

## Configuring ARDOPc to start on boot

The Pat .deb packages include a systemd unit file to manage ARDOPc as a background service.

This is recommended only for users with a functioning setup, as it makes debugging harder.

This will allow you to configure systemd to automatically start ARDOPc ([and optionally Pat](/la5nta/pat/wiki/The-web-GUI#running-pat-as-a-background-service)).

```bash
# Install the systemd unit file
# (the file assumes ardopc is installed at /usr/local/bin/ardopc)
sudo /usr/share/pat/ardopc/install-systemd-ardop-unit.bash

# Enable at boot time
sudo systemctl enable ardop@YOUR-LINUX-USERNAME
```

This method requires you to set up `~/.asoundrc` with the correct audio device as `pcm.ARDOP` like this:
```
pcm.ARDOP {
	type rate
	slave {
		pcm "hw:0,0" // Change this to the correct value. E.g. "plughw:0,1".
		rate 48000
	}
}
```