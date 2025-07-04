### Linux
* **How do I install the `.deb` package?**

    On most systems it is as easy as double-clicking the file. The package manager will take care of the rest. :)

    Alternatively, the package can be installed using the terminal:
    1. Navigate to the location of the `.deb` file (e.g. `cd ~/Downloads`)
    2. Install the package: `sudo dpkg -i pat_x.y.z_linux_arch.deb` (replace _x.y.z_ and _arch_)

* **My distro does not support `.deb` files. What do I do?**

    In the `.tar.gz`-files for _other distributions_ you will find a self-contained binary that must be installed into your PATH.

    Copy the binary `pat_x.y.z_linux_arch/pat` to `/usr/local/bin/` (or `/usr/bin/` if it does not exist).

### Apple MacOS

* Can I install Pat using Homebrew?

  Yes, through our [third-party repository](https://github.com/la5nta/homebrew-pat) (tap):

  ```
  brew install la5nta/tap/pat
  ```

  To manage Pat as a launchd service, run `brew services start pat`. This will run `pat http` in the background on login.

* **I cannot run pat. MacOS tells me that the software comes from an unidentified developer. What should I do?**

  Apple has a solution, please read this: https://support.apple.com/en-gb/guide/mac-help/mh40616/mac

  See [#188](https://github.com/la5nta/pat/issues/188#issuecomment-592998253) for more details.

* **I've installed the .pkg, but I can't find Pat in Launchpad?**

    Pat does not have a native macOS GUI, you can interact with it through the terminal. Fire up the terminal and type `pat help`.

    Most macOS users will probably prefer [Pat's web GUI](/la5nta/pat/wiki/The-web-GUI).

### Microsoft Windows
* **The zip file I downloaded only contains `pat.exe`, what does it do?**

    This is to be expected. The Windows releases of Pat are in their early stages. For now, you'll have to use the [Windows Command Prompt](http://windows.microsoft.com/en-us/windows-vista/open-a-command-prompt-window) to start Pat.

    Most Windows users will probably prefer [Pat's web GUI](/la5nta/pat/wiki/The-web-GUI).

### Raspberry Pi
* **How do I install Pat on Raspbian or Ubuntu?**

    Follow the instructions on installing `.deb` packages, see [Linux](#Linux).

    *Psst: Download the armhf package.*

    Also, check out this [video series](https://www.youtube.com/playlist?list=PL1QTYT4Qo9cY98NFmxrTvtGyWI9pgxtFq) on how to get started with Pat on the Raspberry Pi.

* **My Raspberry Pi distro does not support `.deb` packages. What do I do now?**

    Sorry, you'll have to [build from source](/la5nta/pat/wiki/Building-from-source).

### Android
* **Can I run Pat on my Android device?**

  Yes, but we don't provide pre-built binaries for Android yet. This is mainly due to the limited availability of transports (modems) on the platform.

* **... Ok, how do I install it then?**

  The easiest method is to [build from source](/la5nta/pat/wiki/Building-from-source) in a [termux](https://termux.com/) session. The Go toolchain and other build deps can be installed via apt.

* **Which transports (modes) are supported?**

  Short answer: You're probably limited to Telnet (TCP/IP) only.

  The Android kernel does not provide AX.25 support. ARDOP does not run on Android, and neither does VARA. Serial modems (e.g. PACTOR) are not supported because Android does not provide regular serial support.

  You can, however, use ARDOP/VARA TNCs running on remote systems (via TCP/IP), but you are probably better off running Pat on the same remote system and accessing its web gui over the network.
