# Getting started: installation

## Introduction

Installing the pygamelib is extremely simple... provided that you are not afraid of typing some simple commands in the terminal.

This document will guide you through the different steps. For all operating systems you need the following components:

 * The Python interpreter.
 * pip (the Python package installer).

The actual steps are different based on your operating system.

There are already a lot of tutorial on the internet and you should feel free to follow them. However, the rest of the documentation assume that you are using the default Python interpreter from https://www.python.org not Jupyter, Jython or other Python implementations.

As a matter of fact it's highly unlikely that the pygamelib works well with Jupyter.

## Installing Python

The pygamelib is only compatible with Python 3 version 3.6+ (the '+' sign means '3.6 or higher').

### Linux

On Linux the easiest way is to use your distribution's package manager to install Python. It is usually a package named `python3` or just `python`.

In a terminal, type:

**Fedora:**
```bash
sudo dnf install python3
```

**OpenSUSE:**
```bash
sudo zypper install python3
```

**Debian/Ubuntu/Pop_OS/Other Ubuntu-based variants:**
```bash
sudo apt-get install python3
```

**Arch:**
```bash
sudo pacman -S python
```

### MacOS

Go to [python.org](https://www.python.org/downloads/mac-osx/) and download the latest available version of Python 3 (3.9.1 at the time of writing this article) and run the installer.

Once the installation is finished start a terminal and type `python --version` or `python3 --version` and check that it returns like that:
```bash
~ python --version
Python 3.9.1

```

### Windows

Go to [python.org](https://www.python.org/downloads/windows/), download the latest available version of Python 3 (3.9.1 at the time of writing this article) and run the installer.

The installation process is less straightforward on Windows so you should refer to the [official installation guide](https://docs.python.org/3.9/using/windows.html#the-full-installer) if you have any issue.

Do not forget to tick the box that says "*Add Python 3.X to PATH*".

Check the installed version by opening a command prompt and type:
```bash
python.exe -V
Python 3.9.1

```

## Installing pip

With recent version of Python on all operating systems, pip should already be installed. To check if it is, type the following command in your terminal/console/command prompt:

**Linux/MacOS:**
```bash
~ python -m pip --version
pip 20.2.2 from /usr/lib/python3.9/site-packages/pip (python 3.9)
```

The actual path to `python` will probably not be the same.

**Windows:**
```bash
~ python.exe -m pip --version
pip 20.2.2 from c:\python3.9\site-packages\pip (python 3.9)
```

If pip is not installed, the easiest way is to download [get-pip-py](https://bootstrap.pypa.io/get-pip.py) and run:

```bash
~ python get-pip.py
```

This needs to be executed in the directory where you downloaded the `get-pip.py` script. On Linux with GNOME or KDE/Plasma file manager you just need to right click in the folder and select "Open a terminal here".  
If your Linux distribution distributes pip and the setuptools (python3-setuptools) in different packages you should install said packages.

The MacOS `finder` should work the same way.

On Windows, I am not aware of such a feature so you will need to start a command prompt and go to your Download directory.

In the terminal (on all operating systems), changing directory is done by typing `cd <destination>`. cd stands for "**c**hange **d**irectory". So if your download directory is located in C:\Downloads you need to type:
```bash
cd C:\Downloads
```

Python and pip should now be correctly installed!

## Installing the pygamelib

You are almost there, installing the pygamelib is just one more command to type:

```bash
pip install --user pygamelib
```

The `--user` options tells pip to install the pygamelib for your user only. If you want to install it system wide, just type:

```bash
pip install pygamelib
```

You will probably need the system administrator permissions to do so.

Pip will install the pygamelib and all its dependencies.

Later, to update the pygamelib, just re-run `pip` with the `-U` flag:

```bash
pip install -U --user pygamelib
```

You are now all set! Let's get started with the [Board object](Getting-started-Board.md).