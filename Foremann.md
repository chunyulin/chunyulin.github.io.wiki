* Install script


    foreman-installer --reset-foreman-db --verbose \
    --enable-foreman-plugin-setup      --enable-foreman-plugin-discovery  \
    --enable-foreman-plugin-templates  --enable-foreman-plugin-memcache  \
    --enable-foreman-compute-ec2       --enable-foreman-compute-gce  \
    --enable-foreman-compute-libvirt   --enable-foreman-compute-openstack \
    --foreman-initial-admin-password password --foreman-initial-admin-username lincy \
    --foreman-proxy-plugin-discovery-install-images true

sdfdsf