LD_PRELOAD=/usr/lib/x86_64-linux-gnu/liblttng-ust-fork.so ./vstart.sh -n -k -l --short

        osd_tracing = true
        osd_objectstore_tracing = true
        rados_tracing = true
        rbd_tracing = true


LD_PRELOAD=/usr/lib/x86_64-linux-gnu/liblttng-ust-fork.so ./vstart.sh -n -k -l --short

## Build docker image
dmake -e GIT_URL="https://github.com/michaelsevilla/ceph.git" -e SHA1_OR_REF="remotes/origin/mds-reqlatency" -e CONFIGURE_FLAGS="--with-lttng --with-debug=no --with-radosgw=no --with-rbd=no" -e RECONFIGURE="true" -e BUILD_THREADS=24 cephbuilder/ceph:jewel build-make