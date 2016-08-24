# Installation of comedi drivers to control DAC cards


## Make sure you are running the kernel on which you want to add the drivers
<code>
uname -a
</code>

If you want a different kernel, you have to reboot the computer and select the appropriate kernel with grub2.

## Download the source code and build the drivers
<code>

git clone git://comedi.org/git/comedi/comedi.git
cd comedi
./autogen.sh
./configure
make
su 
make install
depmod -a
exit
</code>
    
Restart your computer. If a supported card is installed in the computer, files like /dev/comedi0 should be created.

## Install comedilib

<code>
yum install comedilib-devel
</code>


##Set the permission on /dev/comedi0

You might want to have permission to write and read on the files /dev/comedi0 and /dev/comedi1. This will allow you to run kacq as a normal user.

<code>
su
touch /etc/rc.d/rc.local
chmod ugo+x /etc/rc.d/rc.local 
</code>

Use emacs to add #!/bin/sh at the top of /etc/rc.d/rc.local and hit enter. Save the file 
<code>
emacs /etc/rc.d/rc.local
</code>


Then, do the following and replace user_name and group_name by valid user name and group name.
<code>
echo "chown user_name /dev/comedi0; chgrp group_name /dev/comedi0" >> /etc/rc.d/rc.local
</code>

## Test that it works

Restart your computer and you should see the /dev/comedi0 file with the right permission.

<code>
ls -l /dev/comedi0
</code>
