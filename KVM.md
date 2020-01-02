See [[https://www.scaleway.com/en/docs/install-kvm-hypervisor-on-baremetal/]]  for detail.

Check env:

    grep -E '(vmx|svm)' /proc/cpuinfo

Install libvirt

    yum install libvirt virt-install  ##virt-viewer
    systemctl start libvirtd
    virsh list --all
    osinfo-query os

Create a VM

    mkdir -p /data/kvm
    virt-install --name=vm001 --vcpus=1 --memory=1024 --location 'http://ftp.twaren.net/Linux/CentOS/7/os/x86_64/' --disk path=/data/kvm/vm001.img,size=5 --os-variant=centos7.0 --network bridge=virbr0 --graphics none --console pty,target_type=serial --extra-args 'console=ttyS0,115200n8 serial'
    virsh shutdown vm001
    guestmount -d vm001 -i /mnt
    ln -s /mnt/lib/systemd/system/getty@.service /mnt/etc/systemd/system/getty.target.wants/getty@ttyS0.service
    umount /mnt
    virsh start vm001 --console

Edit a VM

    virsh edit vm001
    virsh autostart [--disable] vm001
    virt-clone --original=vm001 --name=vm001c --file=/var/lib/libvirt/images/vm001.qcow2