Tips on setting up Ubuntu WSL on my new Winders work laptop.


## Basic Setup

Win (cmd tool):
````
wsl --install
(reboot)
wsl -u root -- passwd
````

WSL:
````
export EDITOR="vi"
sudo apt purge nano
https://github.com/fordsfords/fordsfords.github.io/wiki/WSL-setup
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install gcc
sudo apt-get install gdb
sudo apt-get install autotools-dev
sudo apt-get install autoconf
sudo apt-get install build-essential
sudo apt-get install apt-file
sudo apt-file update
sudo apt-file search cmake >x - ugh, didn't help!
sudo apt install cmake
sudo apt install autopoint
sudo apt install fswatch
sudo apt install net-tools
````

## fswatch

Used GitHub to fork/clone https://github.com/emcrisostomo/fswatch

````
./autogen.sh
````

Problems, problems. Then found out all I needed to do is "sudo apt install fswatch"

## Cron

Using a combination of https://blog.snowme34.com/post/schedule-tasks-using-crontab-on-windows-10-with-wsl/index.html and https://askubuntu.com/questions/1165969/ubuntu-18-04-on-wsl-cron-daemon-not-running-after-reboot

I couldn't get taskmanager to work.

In WSL:
````
$ ls -l /usr/local/bin/cronstart.sh
-rwxr-xr-x 1 root root 119 Jul 30 13:40 /usr/local/bin/cronstart.sh
$ cat /usr/local/bin/cronstart.sh
#!/bin/sh

echo "chronstart.sh: `date` cron start" >/tmp/chronstart.log

service cron start >>/tmp/chronstart.log 2>&1
$
$ cat /usr/local/bin/cronstart.sh
#!/bin/sh

echo "chronstart.sh: `date` cron start" >/tmp/chronstart.log

service cron start >>/tmp/chronstart.log 2>&1
$
````

Then, Windows "run" shell:startup
* New shortcut
* Target: C:\Windows\System32\wsl.exe sudo /usr/local/bin/cronstart.sh
* Properties:
* Under "general" name it "Start wsl cron"
* sudo visudo -f /etc/sudoers.d/cronstart
````
sford ALL=(ALL) NOPASSWD: /usr/local/bin/cronstart.sh
````
## Periodic Maintenance

````
sudo apt-get update
sudo apt-get upgrade
````

If get "The following packages have been kept back:...", see https://askubuntu.com/questions/1278688/the-following-packages-have-been-kept-back-safe-to-force-install/1398989#1398989
````
sudo apt-get --with-new-pkgs upgrade
````
