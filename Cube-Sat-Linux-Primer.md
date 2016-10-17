# Installing Ubuntu
You may install Ubuntu on a new/repurposed PC or running in a virtual guest in [VirtualBox](https://www.virtualbox.org/).  Follow the [instructions for installation](https://help.ubuntu.com/14.04/installation-guide/) The Ubuntu 14.04 ISO image may be downloaded from the [Ubuntu website](http://www.ubuntu.com/download/alternative-downloads).

# Learning The Linux Command Line

[The Linux Command Reference](https://files.fosswire.com/2007/08/fwunixref.pdf) is a good start to learning the Linux command line.  Take a look at [this site](https://www.nixtutor.com/linux/all-the-best-linux-cheat-sheets/) for links to more Linux quick references.

# Individual vs Shared Accounts
We recommend separate individual accounts for users for security reasons and to avoid conflicts.  However, in certain restrictive (secure???) settings, it is possible to share a single account for multiple developers.  In the case of multiple users using a single account, create sub directories for each user.  In the following examples, replace `<username>` with a unique user name for the developer:

```
mkdir ~/<username>
```

Each user must work under their own directory tree when logging into the shared account:

```
cd <username>
```
Be sure to follow the shared account instructions in the git version control section of the Jump Start project.


