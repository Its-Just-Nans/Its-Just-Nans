---
title: Linux utils
sidebar_name: utils linux
description: Linux utils
keywords: linux, utils, commands
---

<!-- multiples commands per paragraph -->

## Links

- Cron helper <https://crontab.guru/>
- <https://www.commandlinefu.com>

## Learn multiplications

```sh
for i in {5..7}; do  for e in {5..7}; do echo "$i*$e=$(bc<<<$i*$e)" | spd-say -e ;sleep 2; done; done
```

## `tar` and `untar`

```sh
# create
# -c create -v verbose -z gzip -f archivename
tar -cvzf archive.tar.gz directory
# -c create -v verbose -j bzip2 -f archivename
tar -cvjf archive.tar.bz directory

# extract
# -x extract -v verbose -f archivename -C directory
tar -xvf archive.tar.gz -C extracted
```

## `zip` and `unzip`

```sh
# create
zip -r archivename.zip directory

# extract
unzip archivename.zip -d extracted
```

## Get sound update

```sh
watch -n 10 'mycommand && spd-say done || echo "no"'
```

## Change partition

```sh
# list partitions
fdisk -l

fdisk /dev/sdx

# touch d for delete partition

# touch n for new partition
```

## Format partition

```sh
mkfs.vfat /dev/sdx1
mkfs.ext4 /dev/sdx1
mkfs.ntfs /dev/sdx1
```

## Use dd to copy an ISO

```sh
dd if=file.iso of=/dev/sdx bs=1M status=progress
```

> - `if`: input file
> - `of`: output file here `/dev/sdx`
> - `bs`: block size

## Copy file to clipboard

```sh
xclip -sel c < input_file
```

> Reference: [https://stackoverflow.com/a/62168635](https://stackoverflow.com/a/62168635)

## Show listening ports

```sh
ss -ptulwn | grep LISTEN
```

## Change the pager

Change the pager of `man` :

```sh
export PAGER=less
```

## Download urls

```sh
cat a | while read f; do curl -L -b 'cookie=value' -O -J "${f}"; done
```

## iftop

```sh
# display bandwidth usage on an interface by host
# as root
iftop -s wlp0
# change to your interface
```

## slock

```sh
# lock your screen
slock
```

## aspell

```sh
aspell -l en -c file.txt
```

## Using `su` on Linux (Debian)

The `su` command allows you to switch users for the duration of a session (after entering the password, if there is one). To use it, type:

```sh
su USERNAME
```

You can also use it to become root simply by typing:

```sh
su
```

To become a superuser on Linux, you can use the su command. However, sometimes this is not enough, and you still won't have the proper permissions. This is normal — you haven't loaded the superuser's environment variables.

To fix this, simply run:

```sh
su -l
# or
su -
```

> <https://manpages.debian.org/stretch/login/su.1.fr.html>

## Sudo usage

Add a user to sudoers

```sh
# as root
adduser USERNAME sudo
# then reload session
```

Launch the last command with sudo

```sh
sudo !!
```

## Swap

```sh
# should be root
# Turn swap off
swapoff -a

# Create an empty swapfile 10GB
dd if=/dev/zero of=/swapfile bs=1G count=10

chmod 0600 /swapfile
mkswap /swapfile  # Set up a Linux swap area
swapon /swapfile  # Turn the swap on
```

> <https://askubuntu.com/a/1177939>

## Oneliner favicon.ico generator

```sh
TO_ICONIFY=IMAGE.png
for i in 48 96 144 192; do convert -background none $TO_ICONIFY -resize ${i}x${i} favicon-${i}x${i}.png; done; convert -background none favicon-* favicon.ico
```

> `-background none` is used to keep the transparency with `png`

## txt to pdf

```sh
apt install paps

paps file.txt | ps2pdf - file.pdf
```

## exiftool rename

```sh
exiftool -d '%Y-%m-%d_%H-%M%-S%%-c.%%e' '-filename<CreateDate' .
```

> Reference <https://blog.wxm.be/2024/07/26/exiftool-rename-from-date.html>

## exiftool change GPS

```sh
exiftool -GPSLatitude=48.85 -GPSLatitudeRef=N -GPSLongitude=2.35 -GPSLongitudeRef=E image.jpg
```

## exiftool check

```sh
# for all supported format
exiftool -r .

# for jpg
exiftool -r -ext jpg .
```

## Convert jpg to png with background

```sh
convert image.png -background white -flatten -alpha off image.jpg
```

> Reference <https://stackoverflow.com/a/5280262>

## Fast ram folder

```sh
mkdir -p /mnt/ram
mount -t tmpfs tmpfs /mnt/ram -o size=4096M # create a (fast) in-ram folder of 4GB
```

## Reset root password

```sh
# reboot and press `e` on grub
# add `init=/bin/bash` at the end of the line starting with `linux`
# press `F10` to boot
mount -no remount,rw /
passwd
# enter new password
```

## Share files

- <https://www.commandlinefu.com/commands/view/9589/create-a-file-server-listening-in-port-7000>

```sh
# Create a file server, listening in port 7000
while true; do nc -l 7000 | tar -xvf -; done


# Then, at client side (router)

# Send file myfile to server
tar c myfile | nc localhost 7000

# Send directory mydir to server
tar c mydir | nc localhost 7000
```

## Check links in file

```sh
grep -oP '(http|https)://[^<"]+' rss.xml | uniq | xargs -n1 lychee -vv
# or without -n1
```

> <https://github.com/lycheeverse/lychee/>

## Run command on file system change

```sh
apt install inotify-tools
# here we do 'ls .' every change
while true; do inotifywait -r -e MODIFY . && ls .; done
```

## Fonts

```sh
# list fonts
fc-list

# reload font cache
fc-cache -f -v
```

## Change GRUB settings

```sh
# update grub config - needs root
vi /etc/default/grub

# in the file - for example add a background image
# note that the image format is important
GRUB_BACKGROUND=/etc/default/back.png

# update grub - needs root
update-grub
```

## Enroll MOK (Machine Owner Key) to fix bad shim signature

```sh
# error: bad shim signature
# error: you need to load the kernel first
# press any key to continue ...

# this could means that you have a secure boot enabled
# and you cannot boot the (example) /dev/sdaX partition
# as root
apt install mokutil pesign
mount /dev/sdaX /mnt
mokutil --import-hash $(pesign -P -h -i /mnt/boot/vmlinuz_NAME | awk '{ print $1 }')
# enter a password
reboot
# you will be prompted to enroll the key with the same password
```

> <https://unix.stackexchange.com/a/785233>

## Check kernel logs

```sh
tail -F /var/log/kern.log

# with systemd
journalctl -b0 > journal.txt
journalctl -b-1 > prevjournal.txt
```

## Keyboard setup

```sh
#list layout
localectl list-x11-keymap-layouts

# list variant of layout fr
localectl list-x11-keymap-variants fr

# set variant
setxkbmap -layout fr -variant nodeadkeys

# to make it permanent
# edit /etc/default/keyboard
```

## Upgrade BIOS

```sh
# list the devices
fwupdmgr get-devices
# refresh the metadata
fwupdmgr refresh
# check if we can do upgrade
fwupdmgr get-updates
# do the upgrade
fwupdmgr update
```

## Memory profiler

```sh
heaptrack
valgrind
```

## Time

```sh
tzselect # gives you the correct name to use
ln -sfv /usr/share/zoneinfo/<xxx> /etc/localtime
```

## List block devices and mountpoints

```sh
lsblk -sf -o MOUNTPOINTS,FSTYPE,NAME
```

## Image compression

```sh
mozjpeg -quality 90 -outfile output.jpg input.jpg # https://github.com/mozilla/mozjpeg
# also https://github.com/google/guetzli but very slow
```

## Linux waiting for suspend/resume device

```sh
# most likely the swap partition changed but not the initramfs
# as root
blkid | grep swap
vi /etc/initramfs-tools/conf.d/resume
update-initramfs -u -k all
```

## Double screen with X11

```sh
# see the two screen e.g HDMI-1 and eDP-1
xrandr --query
# enable HDMI-1
xrandr --output HDMI-1 --auto
# setup the HDMI at right of main screen
xrandr --output HDMI-1 --auto --right-of eDP-1
```

## Pipewire

```sh
wpctl status
wpctl set-default <ID>
```

## Grep everything

```sh
grep -rni "pandoc" *
grep -rni "pandoc" ./**/Makefile # in specific file
```
>
> `-r`: recursive
> `-n`: line number
> `-i`: ignore  case

Or use ripgrep <https://github.com/BurntSushi/ripgrep>

```sh
rg -uu "pandoc"
```

## systemctl and journalctl

```sh
SERVICE=service_name.service
systemctl start $SERVICE
journalctl -u $SERVICE -f
```

## Get disk space with `df`

```sh
df -h

# also know type of partition
df -Th
```

> - `-T`: `--print-type`
> - `-h`: `--human-readable`

## Get size of files with `du` or `dust`

```sh
cargo install du-dust

dust
# or
du -d 1 -h | sort -h
```

## timeout

```sh
timeout 3 COMMAND
# in a script
timeout  --foreground 3 COMMAND
```
>
> check also `--preserve-status` arg

## screen command

```sh
# start new "infinite" shell - read the manual for more info
# CTRL + A then "D" to leave
screen

# list screens shell
screen -ls

# resume screen shell
screen -r <screen_id>
```

Alternatives:

- [https://www.byobu.org/](https://www.byobu.org/)
- [https://github.com/tmux/tmux](https://github.com/tmux/tmux)

## Search path of a command

```sh
which <command>
whereis <command>
type <command>
command -v <command>
```

## Show pipe bandwidth and progress

```sh
# pv - pipe viewer
yes | pv | grep no
```

## shellcheck

```sh
shellcheck myscript.sh
shellcheck **/*.sh
```

## strace

```sh
strace -p PID_TO_CHECK -s 1024
```

## Remove last byte

```sh
truncate -s -1 filename
```

## Show a file tree

```sh
tree --gitignore # don't show hidden
eza -a --git-ignore --tree
```

## Locales

```sh
apt install console-data
```

## pcap files

```sh
# keep only 70 000 first packet of recording
editcap -r input.pcapng output_first70000.pcapng 0-69999
```

## colord

```sh
colormgr get-devices
```

## cryptsetup

```sh
# be root
df -h

apt install cryptsetup

# create a LUKS encrypted volume
cryptsetup -v --type luks2 --label $luks_label luksFormat $disk_path

# open the encrypted volume
cryptsetup luksOpen $disk_path $cryptsetup_name
ls -la /dev/mapper/$cryptsetup_name
cryptsetup -v status $cryptsetup_name

# create a filesystem
dd if=/dev/zero of=/dev/mapper/$cryptsetup_name bs=1M status=progress
mkfs.ext4 -L $ext4_label /dev/mapper/$cryptsetup_name

# test mounting
mount /dev/mapper/$cryptsetup_name $mount_point

# unmount and close
umount $mount_point
cryptsetup luksClose $cryptsetup_name
```
