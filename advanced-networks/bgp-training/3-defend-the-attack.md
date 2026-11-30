Not accepting ranges any subnet in `130.130.130.0/24` from R3. 
On R4
```
enable
configure terminal

ip prefix-list FILTER-R3 seq 5 deny 130.130.130.0/24 le 32
ip prefix-list FILTER-R3 seq 10 permit 0.0.0.0/0 le 32

router bgp 400
neighbor 10.0.0.9 prefix-list FILTER-R3 in

end

clear ip bgp 10.0.0.9 soft in
```


to check
```
show ip bgp
show ip route
```

no longer route to 130.130.130.0/25 exits!
