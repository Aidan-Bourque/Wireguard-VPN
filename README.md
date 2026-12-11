# WireGuard VPN 

## Deploy

```
mkdir keys
sudo containerlab deploy -t lab.clab.yml
```

## Tests

#### Test 1: Multi-Peer Hub Handshake Verification (hq-gw)

```
docker exec -it clab-wg-hub-spoke-hq-gw wg show
```

 - Expected Output: Displays interface: wg0 on listening port: 51820 with two separate peer: blocks—one for 198.51.100.2:51820 (allowed ips: 172.31.0.2/32, 10.20.0.0/24) and one for 203.0.113.2:51820 (allowed ips: 172.31.0.3/32, 10.30.0.0/24)—both reporting a latest handshake timestamp and non-zero received transfer bytes.

#### Test 2: Spoke-to-Hub Application Access (host-east to hq-server)

```
docker exec -it clab-wg-hub-spoke-host-east curl -i -s http://10.10.0.100:8080/status.json
```

 - Expected Output: HTTP/1.0 200 OK response containing {"hub":"hq-server","vpn":"operational"}.

 #### Test 3: Hub-and-Spoke Inter-Branch Routing (host-east to host-west)

 ```
 docker exec -it clab-wg-hub-spoke-host-east ping -c 4 10.30.0.10
 ```

  - Expected Output: 4 packets transmitted, 4 packets received, 0% packet loss

#### Test 4: Tunnel Overlay Hop Verification (traceroute Across VPN)

```
docker exec -it clab-wg-hub-spoke-host-west traceroute -n -w 1 10.10.0.100
```

 - Expected Output: Shows 3 hops: 10.30.0.1 (branch-west), 172.31.0.1 (hq-gw tunnel interface), and 10.10.0.100 (hq-server), with zero public ISP IP addresses visible.

 #### Test 5: Cryptokey Routing Isolation (AllowedIPs Spoof Drop Test)

 ```
 docker exec -it clab-wg-hub-spoke-host-west sh -c "ip addr add 10.99.0.10/24 dev eth1 && ping -c 2 -W 1 -I 10.99.0.10 10.10.0.100"
 ```

  - Expected Output: 2 packets transmitted, 0 packets received, 100% packet loss

## Cleanup

```
sudo clab destroy -t lab.clab.yml
```