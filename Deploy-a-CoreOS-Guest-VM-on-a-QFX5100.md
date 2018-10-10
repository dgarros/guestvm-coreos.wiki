## Prerequisite / comments

Make sure interface em0 is available
the Guest Vm need it's own management interface and can't use em1 interface because it's the fiber interface (might work with a real SFP though but not with SFP-T)

## Procedure
### Transfer it on to the box
`scp coreos-production-qemu.raw.img.gz root@<device address>:/var/tmp`

## Install it
`request system software add virtual-machine-package /var/tmp/coreos-production-qemu-raw.img.gz`

check with
`show version`

### Configure it
`set services app-engine compute-cluster default-cluster compute-node default-node hypervisor`    
`set services app-engine virtual-machines instance default-cluster management-interface em0`    
`set services app-engine virtual-machines instance default-cluster package coreos-production-qemu-raw-ve`    
`set services app-engine virtual-machines instance default-cluster local-management family inet address 192.168.1.101`  
`set services app-engine virtual-machines instance default-cluster compute-cluster default-cluster compute-node default-node`  

### Verify

**From Host**  
` request app-engine host-shell`   
 `ssh core@192.168.1.101`  

**From Junos**  
`ssh routing-instance __juniper_private4__ core@192.168.1.101`    

### Configure external IP address if needed

`cd /etc/systemd/network`  
`sudo vi external-static.network`  
File content  
> [Match]  
> Name=ens3  
>   
> [Network]  
> Address=<ip>/24  
> Gateway=<gw ip>  
> DNS=<DNS IP>  

### Start a container 
`docker run learn/tutorial echo "hello world"`  

> Unable to find image 'learn/tutorial' locally  
> Pulling repository learn/tutorial  
> 8dbd9e392a96: Download complete  
> hello world  
