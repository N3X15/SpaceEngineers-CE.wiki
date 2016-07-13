This page tells you how to prepare a development environment using Chocolatey NuGet, a Windows package manager.

**Note:** Requires administrative privileges.

## Installing Chocolatey

1. Start cmd.exe with administrative privileges. (Search for cmd in Start, right-click > Run as Administrator)
2. Paste in the following and hit enter:
```batch
@powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin
```
3. Close the command console window.

## Installing pre-requisites
4. Start cmd.exe with administrative privileges. 
  * Do **NOT** use the same window you installed chocolatey with, it will not work.  You MUST close and re-open it, or the PATH will not update.
5. Run the following to install Git for Windows, TortoiseGit, Python 2.7, and VS2013 CE. 
```batch
choco install -y git visualstudiocommunity2013 tortoisegit python2
```
6.  You'll also need to install lxml for python from [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/#lxml). 
  * Get the one labelled lxml-*X.X.X*-cp**27**-*whatever*-win_amd64.whl, where X.X.X is the highest.  Ignore whatever is in *whatever* for now.  Once downloaded, simply run `pip install path/to/lxml*.whl`
  * If you have Visual Studio for Python installed, or an otherwise working Python build environment, use `pip install lxml` instead.

## Cloning SECE
Assuming you wish to clone to SpaceEngineers-CE:
```batch
git clone https://github.com/N3X15/SpaceEngineers-CE.git SpaceEngineers-CE
```

You should now have a bunch of code in a directory. Now you need to [configure](Configure-Build-Environment) it.