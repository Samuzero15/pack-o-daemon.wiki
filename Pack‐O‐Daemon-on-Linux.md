On Linux, making an one file executeable with pyinstaller is quite heavy (100MBs), and maybe the instalation is a bit troublesome, so, you might need to read this before doing anything with it.

Since [release v1.6.3](https://github.com/Samuzero15/pack-o-daemon/releases/tag/v1.6.3), I have included the tars and wheels for Pack-O-Daemon, this is intended to be used with **Python 3.8.5 or above**, so, as long as you have it in your computer, the program should run just fine, and _**this method works with Windows and Linux altogether**_.

0. (Optional) Make a virtual enviroment (`python -m venv env`) if you need to keep your python instalation clean and separated from Pack-O-Daemon's requirements.
1. Download the wheel and tars on the [release page](https://github.com/Samuzero15/pack-o-daemon/releases).
2. Now, with the terminal, `cd /path/to/where/your/tar_and_wheels_are`
3. `pip install pack-o-daemon` or `pip install --update .` if you want to update the Pack-o-Daemon.
4. To run Pack-O-Daemon use the command: `pack_o_daemon`, with underscores. Also, be mindful on where you're executing this command, because on the current directory where you execute it, will make a new `project.json` file or use the existing one.

If the run or the instalation fails because there is no `wx` package found for your Linux OS. [Try installing the wxPython respective wheel for your current system, and for the GTK you're using](https://extras.wxpython.org/wxPython4/extras/linux/), and after that, repeat step 3.


