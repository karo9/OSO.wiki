## USB/IP with dummy_hcd

### Server

#### Load modules:

`modprobe dummy_hcd`

This creates virtual udc and hcd, type "lsusb -t" to check

`modprobe libcomposite`

This creates gadget subsystem

#### Create driver:
We will create usb network interface (instrucion taken from http://students.mimuw.edu.pl/~kk334669/oso/training.pdf):

`cd /sys/kernel/config/usb_gadget`

`mkdir g1`

`cd g1`

`echo "0x1d6b" > idVendor`

`echo "0x0104" > idProduct`

`mkdir strings/0x409`

`echo "My serial" > strings/0x409/serialnumber`

`echo "My Vendor" > strings/0x409/manufacturer`

`echo "My Product" > strings/0x409/product`

`mkdir functions/rndis.usb0`

`mkdir configs/c.1`

`mkdir configs/c.1/strings/0x409`

`echo "Config 1" > configs/c.1/strings/0x409/configuration`

`ln -s functions/rndis.usb0 configs/c.1/`

#### Connect device
`echo "dummy_udc.0" > UDC`

Now You can check that we have created 2 network interfaces - using ifconfig - usb0 and usb1. One is created for the device, second for the host. 

#### USB/IP magic

`usbipd -D`

`usbip list -l`

Remember to change busid below:

`usbip bind --busid=2-1`

### Client

#### Load modules:

`modprobe vhci_hcd`

#### USB/IP magic

`usbip list --remote="server ip"`

`usbip attach --remote="serwer ip" --busid=2-1`

Now You should see new interface on client machine, usb0. Congratulations!


PS. Sometimes kernel crash may occur, just try again.
