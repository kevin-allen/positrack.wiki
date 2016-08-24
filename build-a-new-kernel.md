===== Build a vanilla kernel =====

It is sometime usefull to build a kernel that better suit your needs. This could be use to have a low latency computer to control instrumentation or to get a plain kernel against which to compile new drivers (e.g., comedi drivers).


==== Get the code for the kernel====

Go to https://www.kernel.org/ and find out what is the latest stable kernel. Download it.
<code>
cd
wget https://www.kernel.org/pub/linux/kernel/v3.x/linux-3.16.1.tar.xz
tar -Jxvf linux-3.16.1.tar.xz
cd linux-3.16.1/
</code>

====Create a new configuration file from the old one from Fedora kernel====
The configuration file should be in the /boot/ direcectory. The name will vary according to the current kernel installed on the computer.
<code>
cp /boot/config-3.15.10-201.fc20.x86_64 .config
make oldconfig
</code>

Press Y or enter when asked what to do.


==== Set up options in the kernel ====

If you want to add pre-emptive option in the kernel to get lower latency, navigate in the menu of menuconfig, go in processor type and features, Preemption Model, set it to Preemptible Kernel (Low-Latency Desktop). You might have to install ncurses-devel to run make menuconfig. 
<code>
su 
yum install ncurses-devel
exit
make menuconfig
</code>

====Compile the kernel====
This will take about 15 minutes.
<code>
make -j 8
</code>


====Install the new kernel.====
<code>
su
make modules_install
make install
</code>

====Set the new kernel as the default kernel in grub2====

Update the list of kernels available
<code>
grub2-mkconfig -o /boot/grub2/grub.cfg
</code>

List the different choice
<code>
grep ^menuentry /boot/grub2/grub.cfg | cut -d "'" -f2
</code>

Set the desired default
<code>
grub2-set-default "menuentry title"
</code>

Apply the change
<code>
grub2-mkconfig -o /boot/grub2/grub.cfg
</code>

//In case that doesn't work ...//

**Not recommended method **

emacs /etc/default/grub and set: 

GRUB_DEFAULT="<menuentry title>"

Apply the change
<code>
grub2-mkconfig -o /boot/grub2/grub.cfg
</code>


==== Reboot the computer and try to boot using the new kernel ====
<code>
shutdown -r now
</code>


Run <code>uname -a </code> to know which kernel is presently running. If it is your new kernel, it means that you have sucessfully installed the new kernel8-)

==== Make symbolic link to the source directory ====

<code>
su
ln -s ~/linux-3.16.1 /usr/src/linux 
</code>