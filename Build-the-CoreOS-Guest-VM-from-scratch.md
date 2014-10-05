## Prerequisite / comments

To execute this procedure a linux system with a recent kernel is needed,  
this has been successfully executed on Ubuntu 14.04 but not on Centos 6.5  
Qemu tools and BTFRS modules are needed  

Below steps apply for Ubuntu  

## Summary

The image provided by CoreOS is in a format (qcow2) not supported by QFX for now  
1 - We need to convert the image from qcow2 > raw to make it bootable  
Because Core OS usually takes it's configuration using cloud-config, by default there is no password configured on the box and so it's impossible to access it if you don't provide a cloud-config file  
2 - We need to edit the base image to setup a password and / or SSH key  
Also because Junos VMM expect the internal interface to be pingable, it's better to configure the internal interface with an IP address  
3 - We need to edit the base image to setup an IP address for the internal interface  
4 - Compress the image  

** 
## Procedure
### Install QEMU, btrfs and various tools

`sudo apt-get install qemu-system-x86 qemu-utils`  
`sudo apt-get install btrfs-tools`  
`sudo apt-get install qemu-utils qemu-common qemu-system-x86`  
`sudo apt-get install kpartx`  

Download the qemu image from coreos website and uncompress it  
`wget http://stable.release.core-os.net/amd64-usr/current/coreos_production_qemu_image.img.bz2 -O - | bzcat > coreos-production-qemu-image.img`  
[QEMU on CoreOS site](https://coreos.com/docs/running-coreos/platforms/qemu/)

### Convert Image to Raw format
Image is in qcow2 format, need to be converted to raw  
`qemu-img convert coreos-production-qemu-image.img coreos-production-qemu-image.raw.img`  

Mount the image to modify some files  
`Sudo mkdir /mnt/image`  
`sudo losetup /dev/loop0 <image-name>.img`  
`sudo kpartx -a /dev/loop0`  
`sudo mount /dev/mapper/loop0p9 /mnt/image`  
(partition 9 is the one we are looking for)
[More info on how to mount QCOW2 and RAW image](http://alexeytorkhov.blogspot.com/2009/09/mounting-raw-and-qcow2-vm-disk-images.html)  

### Setup the password for Core User
By default CoreOs doesn't have a password defined for the main user "core"
We need to generated one and place in into the right file

Generate a password (in this case Jun1per is the password)  
`python -c 'import crypt; print crypt.crypt("Jun1per", "$6$fwUsd23fQ$")'`  
Result:   `$6$fwUsd23fQ$.L/Vr6q873vvuPqkEH.uwbvhUT3gTaBuS8AcBN3HuSrmg6kTHNyu0HcIOIdNTT7veK4bIRrLKWiOapklmk7Vb/`  

Edit /etc/shadow and add the crypted password generated just after the username  
`sudo vi /etc/shadow`  

Before : `core:*:15887:0:::::`  
After  : `core:$fwUs[..]7Vb/:15887:0:::::`  

### Setup Network interfaces

Core OS is using systemd to control Network Interfaces  
https://coreos.com/blog/intro-to-systemd-networkd/
The Guest VM will have 2 links, 
 * 1 internal that can communicate only with the internal Host (IP must be within 192.168.1.100-200 range)
 * 1 external that is associated with one physical management port

**Internal interface**  
We’ll name the internal interface based on the mac address   
An interface intern0 should be listed under ifconfig  

`cd /mnt/image/etc/systemd/network`  
`sudo vi 10-internal.link`  
[Content of the file](https://github.com/dgarros/guestvm-coreos/blob/master/etc/systemd/network/10-internal.link)  

Configure the IP for this interface  
`cd /mnt/image/etc/systemd/network`  
`sudo vi 11-internal.network`  
[Content of the file](https://github.com/dgarros/guestvm-coreos/blob/master/etc/systemd/network/11-internal.network)  

**External Interface**  
`cd /mnt/image/etc/systemd/network`  
`Sudo vi external.network`  
[Content of the file](https://github.com/dgarros/guestvm-coreos/blob/master/etc/systemd/network/external.network) 

### Compress the image with gzip to make it compatible with QFX  
`gzip -c coreos-production-qemu-image.raw.img > coreos-production-qemu-image.raw.img.gz`
