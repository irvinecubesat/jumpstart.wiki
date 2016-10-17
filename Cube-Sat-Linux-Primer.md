# Installing Ubuntu
You may install Ubuntu on a new/repurposed PC or running in a virtual guest in [VirtualBox](https://www.virtualbox.org/).  Follow the [instructions for installation](https://help.ubuntu.com/14.04/installation-guide/) The Ubuntu 14.04 ISO image may be downloaded from the [Ubuntu website](http://www.ubuntu.com/download/alternative-downloads).

# Learning The Linux Command Line

[The Linux Command Reference](https://files.fosswire.com/2007/08/fwunixref.pdf) is a good start to learning the Linux command line.  Take a look at [this site](https://www.nixtutor.com/linux/all-the-best-linux-cheat-sheets/) for links to more Linux quick references.


The `apropos` and `man` commands are useful for learning what commands you can
run and what those commands do.  The `$` symbol in our examples indicates the command line prompt.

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
# Individual vs Shared Accounts
We recommend separate individual accounts for users for security reasons and to avoid conflicts.

In the following examples, replace `<username>` with a unique user name for the developer.  The `sudo` command allows you to run a command as a privileged user.

To add a user:

```
$ sudo adduser <username>
```

However, in certain restrictive (secure???) settings, it is possible to share a single account for multiple developers.  In the case of multiple users using a single account, create sub directories for each user:  
```
$ mkdir ~/<username>
```

Each user must work under their own directory tree when logging into the shared account:

```
$ cd <username>
```
Be sure to follow the shared account instructions in the git version control section of the Jump Start project.


