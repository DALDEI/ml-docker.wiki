Networking
==========

Basics
------

Docker startup
--------------

### Configure Docker Daemon

Reference the full docs.

https://docs.docker.com/engine/admin/systemd/

#### RedHat 7 -

##### docker.conf

Locate your docker.conf file Run systemctl to get the current location of
docker.conf Note: earlier versions of docker and docker-engine, and
docker-machine placed the config file in /etc/ so you might have both. Use the
one systemctl shows as the active configuation.

Note that the "Drop-In" will not exist on a clean install, only after
configuring docker.

BEFORE

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
[root@z600 system]# systemctl status docker
 docker.service - Docker Application Container Engine
   Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; vendor preset: disabled)
   Active: active (running) since Sun 2017-01-15 11:01:39 EST; 5 days ago
     Docs: https://docs.docker.com
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

AFTER

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
[root@z600 system]# systemctl status docker
 docker.service - Docker Application Container Engine
   Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; vendor preset: disabled)
  Drop-In: /etc/systemd/system/docker.service.d
           └─docker.conf
   Active: active (running) since Sun 2017-01-15 11:01:39 EST; 5 days ago
     Docs: https://docs.docker.com
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

There is an existing file you should not edit In this case its :
/usr/lib/systemd/system/docker.service

Instead use the 'drop in' feature of systemctl and add a new file to the dropin
directory Consult systemctl to find what the directory is

may be : /lib/systemd/system/docker.service.d
/usr/lib/systemd/system/docker.service.d /etc/systemd/system/docker.service.d

You can call it anything, I suggest 'docker.conf'

Edit docker.conf, in this case its
/etc/systemd/system/docker.service.d/docker.conf

The following is an example Make sure you have "ExecStart=" as the first so that
it will overwrite the default.

Note: ExecStart is line wrapped for readability, it should be all on one line.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
ExecStart=
ExecStart=/usr/bin/dockerd 
   -H tcp://0.0.0.0:2376 -H unix:///var/run/docker.sock 
  --storage-driver overlay2 
  --tlsverify --tlscacert /etc/docker/ca.pem 
  --tlscert /etc/docker/server.pem --tlskey /etc/docker/server-key.pem 
  --label provider=generic 
  --bip=10.250.0.1/16  


#
MountFlags=slave
LimitNOFILE=1048576
LimitNPROC=1048576
LimitCORE=infinity
Environment=
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

### Explanation of flags

\-H tcp://0.0.0.0:2376 -H unix:///var/run/docker.sock

This enables the Docker REST API over tcp as well as local socket.

-   port 2376 is the default for SSLS/TLS

-   port 2375 is the default for non-TLS

Exposing the REST API over TCP is critical for programs that use the docker API
instead of calling 'docker' as a subprocess

#### \--bip

the --bip flag changes the default docker subnet range used for the the default
bridge network. By luck, docker defautls to the same IP range as used in many
VPNs, so its useful to explicitly set the subnet. The following uses a subnet
that Cisco VPN does not use. You should pick a 'Non Routable' IP range, you will
need one more for your own networks.

https://en.wikipedia.org/wiki/Private\_network

\--bip=10.250.0.1/16

#### \--storage-driver overlay2

This is an advanced option, see
https://docs.docker.com/engine/userguide/storagedriver/selectadriver/ for
details. You can omit this and use the default storage engine for now, (")

Note: the default storage driver for Linux is "Device Mapper". The default
settings have very poor performance and is highly recommePnded to use a
different driver or to configure Device Mapper to use a dedicated partition.

The 2 options I recommend are \* overlay2 -- requires Linux kernal 4.0+ \*
devicemapper properly configured

The devicemapper configuration process is failry involved but worth the effort
if dont want to or cant use the overlay2 driver.

### Directions on using devicemapper

https://docs.docker.com/engine/userguide/storagedriver/device-mapper-driver/

An example using devicemapper properly configured:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/usr/bin/dockerd -H tcp://0.0.0.0:2376 -H unix:///var/run/docker.sock 
--storage-driver=devicemapper --storage-opt=dm.thinpooldev=/dev/mapper/docker-thinpool 
--storage-opt=dm.use_deferred_removal=true 
--storage-opt=dm.use_deferred_deletion=true 
--tlsverify --tlscacert /etc/docker/ca.pem --tlscert /etc/docker/server.pem 
--tlskey /etc/docker/server-key.pem --label provider=generic --bip=10.250.0.1/16
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

### Directions for overlay2

https://docs.docker.com/engine/userguide/storagedriver/overlayfs-driver/

Hints: This process will appear to lose your containers and images, but they are
perfectly safe. Docker uses different directories per storage driver
/var/lib/docker/

If you are running devicemapper you will have

/var/lib/docker/devicemapper

This directory will not be touched by changing storage drivers. To get back you
simply need to revert the --storeage-driver flag change. The references have
directions on how to copy your containers and images if you need to. Its easier
and much faster if you can rebuild new containers and pull new images, but you
can copy all of your current containers and images.

### Check your current device driver

test for overlay driver installed

`lsmod | grep overlay`

If this does not return "overlay" then you need to configure the kernal to load
the overlay driver on boot.

https://docs.docker.com/engine/userguide/storagedriver/overlayfs-driver/

https://adminswerk.de/overlayfs-docker-storage-driver-centos-7/

For a 1 thime test

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
modprobe overlay
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To have it loaded on boot

echo "overlay" \> /etc/modules-load.d/overlay.conf

When complete, reboot and test using `docker info`

It should read something like this:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Last login: Thu Jan 19 14:05:59 2017 from rancher
$ docker info
Containers: 5
 Running: 0
 Paused: 0
 Stopped: 5
Images: 140
Server Version: 1.12.6
Storage Driver: overlay2
 Backing Filesystem: xfs
Logging Driver: json-file
Cgroup Driver: cgroupf
....
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The "Storage Driver" value should be 'overlay2'

##### Setting up TLS

If you want to configure TLSuse the following guides ... or skip ...

http://tech.paulcz.net/2016/01/secure-docker-with-tls/

##### environment variables

Minimum should set DOCKER\_HOST to the URL to your docker engine, even if its
local. Use the port configured in docker.conf \* port 2376 is the default for
SSLS/TLS \* port 2375 is the default for non-TLS

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
DOCKER_HOST=tcp://localhost:2376


# If using TLS set the following 
DOCKER_TLS_VERIFY=1
DOCKER_CERT_PATH=/home/dlee/.docker/machine/machines/default

# if not usign TLS =
DOCKER_TLS_VERIFY=0
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Verify your configuration by restarting docker and running a symple command

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
systemctl daemon-reload
systemctl stop docker
ps -eaf | grep docker  ## Make sure its not still running
systemctl start docker
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Note: 'systemctl restart docker' doesnt alway work.

If there are no errors, then test by using 'docker info' first, then 'docker ps
-a'. There will be no images or containers listed. Try a simple test run like

\$ docker run -it hello-world Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world 78445dd45222: Pull complete Digest:
sha256:c5515758d4c5e1e838e9cd307f6c6a0d620b5e07e6f927b07d05f6d12a1ac8d7 Status:
Downloaded newer image for hello-world:latest

Hello from Docker! This message shows that your installation appears to be
working correctly.

The end
