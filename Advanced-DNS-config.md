##Spoofing DNS on the same computer as the client

If you want to have the NoPE DNS server resolve real hostnames from a different DNS server than the system DNS then you must add the below command options when you start burp. 

This is useful if you need to set the System DNS to point to the NoPE proxy and have the NoPE proxy resolve real IP addresses. This allows you to test the client on the same machine that's running the NoPE proxy. 

```
-Dsun.net.spi.nameservice.nameservers=208.67.222.222 
-Dsun.net.spi.nameservice.provider.1=dns,sun
```

You can run burp like this:

```
$ java -jar -Dsun.net.spi.nameservice.nameservers=208.67.222.222 \
-Dsun.net.spi.nameservice.provider.1=dns,sun \
suite.jar
```