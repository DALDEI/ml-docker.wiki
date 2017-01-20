# Networking

## Basics

## Docker startup 

### Configure Docker Daemon  
https://docs.docker.com/engine/admin/systemd/

#### RedHat 7 - 

##### docker.conf
Locate your docker.conf file


```
[root@z600 system]# systemctl status docker
 docker.service - Docker Application Container Engine`
   `Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; vendor preset: disabled)`
  `Drop-In: /etc/systemd/system/docker.service.d`
           `└─docker.conf`
   `Active: active (running) since Sun 2017-01-15 11:01:39 EST; 5 days ago`
     `Docs: https://docs.docker.com`

/lib/systemd/system/docker.service.d

Add a file any name (local.conf) to 

/etc/systemd/system/docker.service.d/  or

/usr/lib/systemd/system/docker.service.d/



ExecStart=/usr/bin/dockerd -H tcp://0.0.0.0:2376 -H unix:///var/run/docker.sock --storage-driver overlay2 --tlsverify --tlscacert /etc/docker/ca.pem --tlscert /etc/docker/server.pem --tlskey /etc/docker/server-key.pem --label provider=generic --insecure-registry nas:5000  --bip=10.250.0.1/16  --live-restore --iptables=false
#
MountFlags=slave
LimitNOFILE=1048576
LimitNPROC=1048576
LimitCORE=infinity
Environment=

SETUP SSL
http://tech.paulcz.net/2016/01/secure-docker-with-tls/


