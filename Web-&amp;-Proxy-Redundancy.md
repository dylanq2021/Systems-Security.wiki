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

[Panopto Video](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=96c15b3b-1b5f-4dbf-b42a-ac3c0176fc76)