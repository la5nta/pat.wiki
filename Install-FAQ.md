### Linux
* **How do I install the .deb package?**

    On most systems it's as easy as double-clicking the file. The package manager will take care of the rest :)

    Alternatively, the package can be installed using the terminal:
    1. Navigate to the folder where the .deb is located (e.g. `cd ~/Downloads`)
    2. `sudo dpkg -i pat_x.y.z_linux_arch.deb` (replace _x.y.z_ and _arch_)

* **My distro does not support deb-files. Now what?**

    The .tar.gz-files for "other distributions" contains a self-contained binary that must be installed into your PATH.

    Copy the binary `pat_x.y.z_linux_arch/pat` to `/usr/local/bin/` (or `/usr/bin/` if it does not exist).

### Microsoft Windows
* **The downloaded zip contained only pat.exe, what do it do?**

    This is expected. The Windows releases of Pat is in it's early stages. For now, you'll have to use the [Windows Command Prompt](http://windows.microsoft.com/en-us/windows-vista/open-a-command-prompt-window) to start Pat.

    Most Windows users will probably prefer [Pat's web GUI](/la5nta/pat/wiki/The-web-GUI).

### Apple macOS
* **I've installed the .pkg, but I can't find Pat in Launchpad?**

    Pat does not have a native macOS GUI, you interact with it through Terminal. Fire up Terminal and type `pat help`.

    Most macOS users will probably prefer [Pat's web GUI](/la5nta/pat/wiki/The-web-GUI).

### Raspberry Pi
* **How do I install Pat on Raspbian/ubuntu?**

    Follow the instructions on installing deb-packages, see [Linux](#Linux).

    Also, check out this [video series](https://www.youtube.com/playlist?list=PL1QTYT4Qo9cY98NFmxrTvtGyWI9pgxtFq) on how to get started with Pat on the Raspberry Pi.

    *Psst: Download the armhf package.*

* **My Raspberry Pi distro does not support deb packages. Now what?**

    Sorry, you'll have to [build from source](/la5nta/pat/wiki/Building-from-source).
