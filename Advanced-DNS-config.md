##Spoofing DNS on the same computer as the client

If you want to have the NoPE DNS server resolve real hostnames from a different DNS server than the preconfigure DNS server inside NoPE (i.e. google's DNS at 8.8.8.8), Then you need to add or modify one of NoPE's properties files. 

***Note this change only has an affect when "Use the Above 'DNS Response IP' ..." is unchecked.***

1. Navigate to the following Path (windows or *NIX). ```~/.NoPEProxy/```
1. Edit the dns.properties file.
1. Add or Modify the variable **extDNS** to your specific DNS server. 

```
#Thu Aug 11 12:12:52 CDT 2016
autoStart=false
interface=0
dnsport=53
extDNS=208.67.222.222
```

