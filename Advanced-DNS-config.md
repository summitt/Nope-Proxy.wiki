If you want to have the NoPE DNS server resolve real hostnames from a different DNS server than the system DNS then you must add the following command options when you start burp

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