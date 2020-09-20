## Hosts
| Host        | Interface           | IP  |
| ------------- |:-------------:| -----:|
| xubuntu-wan      | eth0 | 10.0.17.35 |
| vyos1      | eth1      |   10.0.17.15 |
| vyos2 | eth0      |   10.0.5.2 
|        |  eth1   |    10.0.17.55 |
| vyos vrrp |  eth0  |  10.0.17.75  |
|           |  eth1  |  10.0.5.1  |
|           |  eth2  |  10.0.6.1  |
| web01 |  eth 1   |   10.0.5.100 |
| xubuntu-lan | eth1  |  10.0.5.6  |
| ha vrrp   | eth2  |  10.0.6.10  |
| ha1-dylan   | eth2  |  10.0.6.11  |
| ha2-dylan   | eth2  |  10.0.6.12  |


## Configurations
### VYOS
* New port forward to HTTP at 10.0.6.10 (HA virtual IP)
* Added DNS listen-address for 10.0.6.2 and 10.0.6.3
* DNS forwarding
### Web02
* IP 10.0.5.101
* Gateway: 10.0.5.1, DNS 10.0.5.1, 10.0.5.2, 10.0.5.3
### HA1 & HA2
* HA1 IP: 10.0.6.11, HA2 IP: 10.0.6.12
* Gateway 10.0.6.1, DNS 10.0.6.1, .2 and .3
* VRRP address: 10.0.6.10
* Added "net.ipv4.ip_nonlocal_bind=1" to /etc/sysctl.conf

***
[Project 2 Reflections](https://github.com/dylanq2021/Systems-Security/wiki/Project-2-Reflections)
***

[Panopto Video](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=96c15b3b-1b5f-4dbf-b42a-ac3c0176fc76)