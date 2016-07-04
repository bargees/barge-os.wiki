```bash
[bargee@barge ~]$ sudo su -l
[root@barge ~]# pkg install shadow
[root@barge ~]# echo "dockremap:100000:65536" > /etc/subuid
[root@barge ~]# echo "dockremap:100000:65536" > /etc/subgid
[root@barge ~]# echo 'DOCKER_EXTRA_ARGS="--userland-proxy=false --userns-remap=default"' >> /etc/default/docker
[root@barge ~]# /etc/init.d/docker restart v1.11.2
[root@barge ~]# docker info
Containers: 0
 Running: 0
 Paused: 0
 Stopped: 0
Images: 0
Server Version: 1.11.2
Storage Driver: overlay
 Backing Filesystem: extfs
Logging Driver: json-file
Cgroup Driver: cgroupfs
Plugins:
 Volume: local
 Network: bridge null host
Kernel Version: 4.4.14-barge
Operating System: Barge 2.1.5
OSType: linux
Architecture: x86_64
CPUs: 1
Total Memory: 999.2 MiB
Name: barge-test
ID: UUP2:TZTL:U4BG:HYGX:Q7ZG:X75E:3VQV:OLJK:L5SW:QRW7:PXVU:3IWH
Docker Root Dir: /mnt/data/var/lib/docker/100000.100000
Debug mode (client): false
Debug mode (server): true
 File Descriptors: 12
 Goroutines: 28
 System Time: 2016-07-02T01:27:16.14063864Z
 EventsListeners: 0
Registry: https://index.docker.io/v1/
```