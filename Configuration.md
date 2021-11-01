# Zap Kernel Configuration
Some features of the Zap Kernel can be enabled by modifying configurations within the operating system.

## BBRv2

BBRv2 is the next version of the [BBR TCP congestion control](https://fasterdata.es.net/host-tuning/linux/recent-tcp-enhancements/bbr-tcp/). 
* [More Info](https://datatracker.ietf.org/meeting/104/materials/slides-104-iccrg-an-update-on-bbr-00) (.pdf)

Enable:
```
sudo modprobe tcp_bbr2
sudo sh -c "echo 'tcp_bbr2' >> /etc/modules"
sudo sh -c "echo 'net.core.default_qdisc=fq' >> /etc/sysctl.conf"
sudo sh -c "echo 'net.ipv4.tcp_congestion_control=bbr2' >> /etc/sysctl.conf"
sudo sysctl -p
```