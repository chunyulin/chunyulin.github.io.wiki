See [[https://www.scaleway.com/en/docs/install-kvm-hypervisor-on-baremetal/]]  for detail.

Check env:

    grep -E '(vmx|svm)' /proc/cpuinfo

Install libvirt

    yum install libvirt virt-install  ##virt-viewer
    systemctl start libvirtd
    virsh list --all
    osinfo-query os

Create a VM

    # http://ftp.twaren.net/Linux/CentOS/7.7.1908/isos/x86_64/CentOS-7-x86_64-NetInstall-1908.iso
    virt-install --name=vm001 --vcpus=1 --memory=1024 --cdrom=./CentOS-7-x86_64-NetInstall-1908.iso --disk size=5 --os-variant=centos7.0

Edit a VM

    virsh edit vm001
    virsh autostart [--disable] vm001
    virt-clone --original=vm001 --name=vm001c --file=/var/lib/libvirt/images/vm001.qcow2