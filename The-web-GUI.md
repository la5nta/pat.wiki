As promised, Pat comes with both a command-line interface and a **Web GUI**.

Before you start using the GUI you'll first have to [configure](/la5nta/pat/wiki/The-command-line-interface#configure) via the command-line.

## Starting the web server

Start Pat in **http** mode:
```bash
$ pat http
2016/03/15 01:34:40 Starting HTTP service (localhost:8080)...
```

Pat now acts as a HTTP server that you can connect to with your favorite browser. Try it out, [http://localhost:8080/](http://localhost:8080/).

Please note that it is not recommended to run both `interactive` and `http` modes at the same time. [Here be dragons](https://en.wikipedia.org/wiki/Here_be_dragons).

You can control the active listeners with the `--listen, -l` option:
```bash
$ pat --listen winmor,ardop,ax25,telnet http
2016/03/15 01:40:49 ft897 ready. Dial frequency is 5.347.00 MHz.
2016/03/15 01:40:50 WINMOR TNC v1.5.7.0 initialized
2016/03/15 01:40:50 ARDOP TNC (ARDOP TNC_0.4.3.8-BPQ) initialized
2016/03/15 01:40:50 Listening for incoming traffic (winmor,ardop,telnet,ax25)...
```

## Connecting to Pat from another device/computer

By default Pat only listens for connections from the local machine. This is due to security concerns.

Either set `"http_addr": ":8080"` in the config or start http with the `--addr, -a` argument (See `pat help http`). This will allow Pat to accept HTTP connections from other devices/computers on your network.

## Pat as a system service

The debian packages comes with a systemd unit file that enables users to run Pat's web GUI as a system service. This will require systemd.

Start Pat as a system service:
```
$ sudo systemctl start pat@YOUR-LINUX-USERNAME
```

Enable automatic startup on boot:
```
$ sudo systemctl enable pat@YOUR-LINUX-USERNAME
```

Automatic startup will require some special care though. If you have configured winmor/ardop as default listeners, they too must be started at boot (before Pat).
