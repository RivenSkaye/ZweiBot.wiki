# Selfhosting Zwei #

Selfhosting a bot is nothing more or less than running your own version of it,
where you get access to all the owner-only commands as well as gaining control
over the functions the bot offers and who's allowed to use it.  
It's recommended to run the bot on a dedicated system or on a VPS for optimal
performance of the bot. Running it on a PC that's being used for other things
at the same time might interfere with the response time and general usability.

## Dependencies ##
In order to self-host Zwei there are a few dependencies that need to be met.
These dependencies are/will be at least:  
- Python version 3.5.3 or higher (for discord.py);
- [`discord.py`](https://github.com/Rapptz/discord.py) and all of its dependencies
	- Please note that when using music or voice modules,
	[`discord.py[voice]`](https://github.com/Rapptz/discord.py) is required instead;
	- As well as [ffmpeg](https://ffmpeg.org/) for the music components.
- [sqlite3](https://sqlite.org/index.html) for databases (optional);
- [`asqlite`](https://github.com/Rapptz/asqlite) for the Database code (optional);
- [`apscheduler`](https://apscheduler.readthedocs.io/en/stable/index.html) for
remind and repeat functionality;

In order to host the bot yourself, make sure to have all dependencies on your PATH
or in the root directory of the bot so it can find it properly. You might want to
set the path to certain files in variables instead; look at the dependency's guides
in order to solve this properly.  
**Note**: For Windows, most dependencies will be downloaded when you install it and
added as a DLL or similar. For UNIX-like and MacOS systems, solving the dependencies
may require more effort. Good luck!

Once all of the dependencies have been met, the bot can be started by simply running
the main file. The exact filename is to be determined, but it'll probably be `main.py`.  
**It's recommended to do this from a command line** in order to get any error output, as
Zwei was written with the intention of not exiting or breaking when an exception is
raised, but rather try and continue the components that still work. In the event of a
breaking problem, this will most probably halt and exit during startup.
If you wish to capture output to a file, run `python main.py 2>&1 >> output.log`.

## Disclaimer ##
_The development team is not responsible for any problems, damages or expenses
that may occur when selfhosting, as the release versions of the bot are stable
and working on the developers' systems._