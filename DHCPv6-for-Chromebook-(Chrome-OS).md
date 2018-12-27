This is a guide on how to make your Chrome OS use DHCPv6.

Yes, developer mode required.

# Installing dhcp6c

Easy way: Download binary from [Releases](https://github.com/Mygod/wide-dhcpv6/releases) and extract them to `/bin` (or probably `/sbin`, I haven't tried). Get the one depending on your CPU architecture AND Chrome OS version (you might be using 32-bit on aarch64).

Hard way: Clone this repo and run: (or change to `armv8`, or make your own script based on [these scripts](https://github.com/jam7/chrome-cross))
```bash
docker run -it --rm -v `pwd`:/work jam7/cross-armv7:v1.8 /bin/bash /work/work-armv7.sh
```

Either way, don't forget to `chmod a+x`.

# Obtaining IPv6 address

Create a `dhcp6c.conf` file, e.g. at `~`. Assuming your network interface is `mlan0`, put these:

```
interface mlan0 {
    send ia-na 0;
    request domain-name-servers;
    request domain-name;
};
id-assoc na 0 { };
```

Go to your shell and run:

```bash
sudo ip6tables -A INPUT -m state --state NEW -m udp -p udp --dport 546 -d fe80::/64 -j ACCEPT
sudo dhcp6c -c ~/dhcp6c.conf -Df mlan0
```

# FAQ

No, you can't use it for Android subsystem since not even native IPv6 (SLAAC) is supported.
