# Virtualizing a Router with pfSense
## What is pfSense?
* Free, customizable solution that turns any computer into a router and firewall. Essentially a virtual router. 
* pfSense is super flexible and can be adapted to many applications from home routers to firewalls for large corporations.
* It's also easy to install and has a GUI.
* Many pfSense features are also only ever found on expensive commercial routers.

## What are some uses?
* LAN/WAN
* Wireless hotspots
* VPN router
* Firewall
* DHCP/DNS server + DNS Blacklist
* WAP
* Port Forwarding / NAT
* Transparent Squid Proxy Server
* Multi Wan Router of Load Balancer

## Why use pfSense vs. a physical router?
* pfSense is fast, stable, and free. Comparable features would be expensive with a physical router / firewall.
* If stuck with a Comcast router, for example, this could be a possible alternative.
* Embedded: we can install pfSense on several platforms too. This is a solid choice if we are wanting to create a small, quiet, low-powered appliance to run a network. Note: if going with embedded be sure to download the embedded version of pfSense, it has some tweaks that can extend the life of the storage media.

## Getting started
* Ingredients: computer with at least two network cards installed or an embedded device like the [Soekris Net5501](http://www.soekris.com/products/net5501-1.html)
* Note to self: this could be really cool for a home lab

## Additional Resources
* Book: [pfSense: The Definitive Guide by co-founder Chris Buechler](https://dl.acm.org/doi/book/10.5555/1822868)
* Support is available through forums, and IRC. Commercial support is available [here](https://portal.pfsense.org/index.php/support-subscription).


Source: https://turbofuture.com/computers/Introduction-to-pfSense-An-Open-Source-Firewall-and-Router-Platform