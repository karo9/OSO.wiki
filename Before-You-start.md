# Useful links:

#### About "USB" and "USB over IP":
* https://www.usenix.org/legacy/events/usenix05/tech/freenix/hirofuchi/hirofuchi.pdf
* http://lwn.net/Articles/449509/
* http://usbip.sourceforge.net/#documentation
* http://www.beyondlogic.org/usbnutshell/usb1.shtml
* http://events.linuxfoundation.org/sites/events/files/slides/USB%20Gadget%20Configfs%20API_0.pdf

#### Some useful presentations:
http://students.mimuw.edu.pl/~kk334669/oso/training.pdf

# Development config:
What distro/kernel we will use, kernel config etc. :

* Recommended distro: Arch / Gentoo
* Kernel 3.19 with USB/IP
* Qemu 2.2
* usbip

# How to start:
What steps are required to run our code:

##### Download image
http://students.mimuw.edu.pl/~kk334669/oso/ArchLinux_2014-64bit.qcow2.tar.xz

User: root

Password: root

Then create a copy, first will be server, second will be client.

##### Before starting qemu
###### Create bridge
 We use brctl, more info: https://wiki.archlinux.org/index.php/Network_bridge

I assume that network interface is called eth0, check this using ifconfig or ip link show

`brctl addbr br0`

`brctl addif br0 eth0` 

`ifconfig eth0 0.0.0.0`

`ifconfig br0 up`

`dhcpcd br0`

Also edit file /etc/qemu/bridge.conf and add there

`allow br0`

##### Starting qemu
`sudo qemu-system-x86_64 -m 1024 -net nic -net bridge,br=br0 -enable-kvm ArchLinux_2014-64bit.qcow2`
##### Trying usbip
Prepare some usb device, for example pendrive.

Connect device to computer, then get vendor and product ID using `lsusb`, in my case it's: 

`Bus 001 Device 007: ID abcd:1234 Unknown `

Change qemu parameters for server ONLY, replace abcd:1234 with Your vendor and product ID:

`qemu-system-x86_64 -m 1024 -net nic,macaddr=52:54:12:34:56:01 -net bridge,br=br0 -usb -usbdevice host:abcd:1234 -enable-kvm ArchLinux_2014-64bit.qcow2`

Start client with normal parameters

###### On server:

`usbipd -D`

`usbip list -l`

In my case I've got:

`- busid 1-1 (abcd:1234)`

`Unknown : unknown product (abcd:1234)`

Busid 1-1 is important, replace it below with Your value:

`usbip bind --busid=1-1`

Check server ip using ifconfig or ip link show

###### On client:
`usbip list --remote='server ip'`

`usbip attach --remote='server ip' --busid=1-1`

That's all! You've just connected usb device from remote server, check this using dmesg

In my case I've also had to manually load vhci driver

`modprobe vhci_hcd`

Similar tutorial:
https://www.howtoforge.com/how-to-set-up-a-usb-over-ip-server-and-client-with-ubuntu-10.04