## Interfaces

Win:
````
C:> ipconfig
...
Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . : xxx
   Link-local IPv6 Address . . . . . : xxx
   IPv4 Address. . . . . . . . . . . : 192.168.1.211
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.1.1
...
Ethernet adapter vEthernet (WSL):

   Connection-specific DNS Suffix  . :
   Link-local IPv6 Address . . . . . : fe80::c3f:a502:abb0:594b%48
   IPv4 Address. . . . . . . . . . . : 172.31.0.1
   Subnet Mask . . . . . . . . . . . : 255.255.240.0
   Default Gateway . . . . . . . . . :
````

Win has two interfaces; WiFi and WSL.

Linux:
````
$ ifconfig
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.31.8.31  netmask 255.255.240.0  broadcast 172.31.15.255
        inet6 fe80::215:5dff:fe4e:6bf1  prefixlen 64  scopeid 0x20<link>
        ether 00:15:5d:4e:6b:f1  txqueuelen 1000  (Ethernet)
````

WSL2 has one interface.

## TCP, win listener, linux initiator

Win:
````
C:> cd .../GitHub/mtools/Win64
C:> mdump -t 0.0.0.0 12000 172.31.0.1
Equiv cmd line: mdump -p0 -Q0 -r4194304 -t 0.0.0.0 12000 172.31.0.1
13:50:29.899000 172.31.8.31.58856 80 bytes:
65 63 68 6f 20 73 65 6e 64 65 72 20 65 71 75 69         echo sender equi
76 20 63 6d 64 3a 20 6d 73 65 6e 64 20 2d 62 31         v cmd: msend -b1
20 2d 6d 30 20 2d 6e 30 20 2d 70 31 30 30 30 20          -m0 -n0 -p1000
2d 73 30 20 2d 53 36 35 35 33 36 20 2d 74 20 31         -s0 -S65536 -t 1
37 32 2e 33 31 2e 30 2e 31 20 31 32 30 30 30 00         72.31.0.1 12000.

echo sender equiv cmd: msend -b1 -m0 -n0 -p1000 -s0 -S65536 -t 172.31.0.1 12000
13:50:30.892000 172.31.8.31.58856 9 bytes:
4d 65 73 73 61 67 65 20 30                              Message 0
13:50:31.893000 172.31.8.31.58856 9 bytes:
4d 65 73 73 61 67 65 20 31                              Message 1
13:50:32.893000 172.31.8.31.58856 9 bytes:
4d 65 73 73 61 67 65 20 32                              Message 2
EOF
````

Linux:
````
$ cd .../GitHub/mtools/Linux64
$ ./msend -t 172.31.0.1 12000
Equiv cmd line: msend -b1 -m0 -n0 -p1000 -s0 -S65536 -t 172.31.0.1 12000
Sending 9 bytes
Sending 9 bytes
Sending 9 bytes
^C
````
Killed with control-C.


