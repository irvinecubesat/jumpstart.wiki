# Installing Ubuntu
You may install Ubuntu on a new/repurposed PC or running in a virtual guest in [VirtualBox](https://www.virtualbox.org/).  Follow the [instructions for installation](https://help.ubuntu.com/16.04/installation-guide/) The Ubuntu ISO image may be downloaded from the [Ubuntu desktop download location](https://www.ubuntu.com/download/desktop).

## 32-bit or 64-bit?
The development environment supports both 32-bit and 64-bit systems.  Which
to use is based on whether your CPU supports 64-bit and whether you're
installing in a Virtual Machine.  32-bit distributions are getting phased out,
so the best bet is to install a 64-bit system.

If you're replacing the OS on a computer, [determine whether or not your CPU
supports 64-bit](http://www.computerhope.com/issues/ch001121.htm).  Either way,
the 32-bit Ubuntu 14.04 installation should work if you are unsure.

For virtual machines, you can choose either 32-bit or 64-bit when setting up
your VM.  Make sure you download the corresponding iso image for installation.

You will want to [install the 32-bit compatibility libraries](https://blog.teststation.org/ubuntu/2016/05/12/installing-32-bit-software-on-ubuntu-16.04/) so you can run 
programs compiled for a 32-bit system.

## First things to do
1. Replace the slow window manager

# Launching the Terminal Window
The terminal window gives you access to the command line prompt,
represented by the `$` symbol in our examples. The command line is used to
run all the commands in this tutorial, for system commands, and for development.

To launch a Terminal, click on the top left icon
in the Ubuntu application dock and type "terminal" in the search field.
Click on the "Terminal" icon in the search results to launch a terminal.
Alternatively, you may drag the Terminal icon onto the dock for quick access.

# Learning The Linux Command Line

[The Linux Command Reference](https://files.fosswire.com/2007/08/fwunixref.pdf) is a good start to learning the Linux command line.  Take a look at [this site](https://www.nixtutor.com/linux/all-the-best-linux-cheat-sheets/) for links to more Linux quick references.


The `apropos` and `man` commands are useful for learning what commands you can
run and what those commands do.  

To find out about programs that have to do with music, use the `apropos`
command:

```
$ apropos music
rhythmbox (1)        - music player and library for tagged files using GStreamer
```
To find more information about `rhythmbox`, use `man`:

```
$ man rhythmbox
rhythmbox(1)                General Commands Manual               rhythmbox(1)

NAME
       rhythmbox - music player and library for tagged files using GStreamer

SYNOPSIS
       rhythmbox [option...]

DESCRIPTION
       rhythmbox  is  a  very easy to use music playing and management program
       which supports a wide range of audio formats (including mp3  and  ogg).
...
```
# Multiple Developers Sharing a Computer
If multiple developers are using a single computer, we recommend separate
individual accounts for users for security reasons and to avoid conflicts.
Sharing a user account is possible, but requires special care.

In the following examples, replace `<username>` with a unique user name for the developer.  The `sudo` command allows you to run a command as a privileged user.

## Creating a User Account
If you have sudo capability, creating an individual account is the recommended
approach.

To add a user:

```
$ sudo adduser <username>
```

Input the requested information when prompted.  The user should then be able to
log into the computer using `<username>`.

## Sharing a User Account
If you do not have sudo capability or if you do not want to manage multiple
user accounts, you can use a single account for multiple developers.  Each
developer must perform their development in their own directory.

For initial setup, create sub directories for each user (the `~` is a short cut for the home directory of the current user):  
```
$ mkdir ~/<username>
```

When logging in, each user should do their work in their own directory:

```
$ cd <username>
```
Be sure to follow the shared account instructions in the git version control section of the Jump Start project.


