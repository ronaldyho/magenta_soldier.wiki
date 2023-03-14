


**Msg**   
FILTER: `tls`


**VoIP**    
FILTER: `dtls`
- Decode as "rtp"

**Fine-toothed Comb**     
https://wiki.wireshark.org/DisplayFilters
```py
# Show only traffic in the LAN (192.168.x.x), between workstations and servers – no Internet:
ip.src==192.168.0.0/16 and ip.dst==192.168.0.0/16
```