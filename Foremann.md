Foreman install


    foreman-installer --reset-foreman-db --verbose \
    --enable-foreman-plugin-setup      --enable-foreman-plugin-discovery  \
    --enable-foreman-plugin-templates  --enable-foreman-plugin-memcache  \
    --enable-foreman-compute-ec2       --enable-foreman-compute-gce  \
    --enable-foreman-compute-libvirt   --enable-foreman-compute-openstack \
    --foreman-initial-admin-password password --foreman-initial-admin-username lincy \
    --foreman-proxy-plugin-discovery-install-images true \
    --foreman-proxy-dhcp             true  \
    --foreman-proxy-dhcp-interface   ens1 \
    --foreman-proxy-dhcp-pxeserver	 10.200.7.39     \
    --foreman-proxy-dhcp-gateway     10.200.7.39     \
    --foreman-proxy-dhcp-network     10.200.7.0      \
    --foreman-proxy-dhcp-netmask	 255.255.255.0   \
    --foreman-proxy-dhcp-range       "10.200.7.1 10.200.7.40" \
    --foreman-proxy-dhcp-nameservers "140.110.16.1,8.8.8.8" \
    --foreman-proxy-tftp             true \
    --foreman-proxy-tftp-root        /var/lib/tftpboot \
    --foreman-proxy-tftp-servername	 10.200.7.39      \
    --foreman-proxy-bmc                   true \
    --foreman-proxy-bmc-default-provider  ipmitool

Add existing node

    puppetserver ca list
    puppetserver ca sign