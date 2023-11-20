# Win

````
C: ipconfig
Ethernet adapter vEthernet (WSL):

   Connection-specific DNS Suffix  . :
   Link-local IPv6 Address . . . . . : fe80::c3f:a502:abb0:594b%48
   IPv4 Address. . . . . . . . . . . : 172.31.0.1
   Subnet Mask . . . . . . . . . . . : 255.255.240.0
   Default Gateway . . . . . . . . . :
````

# WSL2

````
$ ifconfig
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.31.8.31  netmask 255.255.240.0  broadcast 172.31.15.255
        inet6 fe80::215:5dff:fe4e:6bf1  prefixlen 64  scopeid 0x20<link>
        ether 00:15:5d:4e:6b:f1  txqueuelen 1000  (Ethernet)

````


