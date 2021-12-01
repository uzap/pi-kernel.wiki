# Zap Kernel Wiki

This wiki contains useful information regarding the ZapPi Linux kernel.

***

**Contents:**
1. **[Features](https://github.com/uzap/pi-kernel/wiki#features)**
2. **[Install](https://github.com/uzap/pi-kernel/wiki#install)**
3. **[Download](https://github.com/uzap/pi-kernel/wiki#download)**

***


## Features
* Linux 5.10.y 32-bit kernel (64-bit support will be added with kernel v5.15.y)
* Based on Raspberry Pi [release tags](https://github.com/raspberrypi/linux/tags) for stability
* [300Hz](https://lwn.net/Articles/208411/) timer frequency for ARMv7+
* [Link Time Optimization](https://llvm.org/docs/LinkTimeOptimization.html)
* Compiled using [Clang "Nightlies"](https://apt.llvm.org/)
* Compiler optimizations (-O3, -mtune to cpu, -ffp-model=fast)
* Disabled debugging options to help performance
* [Multigenerational LRU](https://lwn.net/Articles/856931/) (Disabled/Untested on ARMv6)
* Rockchip Linux boot time optimizations
* [BBRv2 TCP congestion control](https://github.com/google/bbr)
* Mainline scheduler backports
* Rockchip Linux scheduler performance patch
* Scheduler task-based CPUFreq boosting (no-op on ARMv6)
* Misc enhancements from Android, Tizen, Linux
* Tons of inspiration (+patches) from [Zen Kernel](https://github.com/zen-kernel/zen-kernel)
* [Full list of changes compared to upstream RPi](https://gist.github.com/notcarbide/46046c88ea676e1630a8bed4f42719e6)

## Install
Zap Kernel is intended to be a "drag-and-drop" replacement for Raspberry Pi OS.

**Backup your kernel:**

* RPi0/1:
```
sudo cp /boot/kernel.img /boot/kernel-bck.img
```
* RPi2/3 (+ Zero 2 W):
```
sudo cp /boot/kernel7.img /boot/kernel7-bck.img
```
* RPi4:
```
sudo cp /boot/kernel7l.img /boot/kernel7l-bck.img
```

**Unzip the package** into a directory:
```
unzip zappi*-kernel-202X-XX-XX.zip -d out
```

**Run the install script** within the extracted directory:
```
cd out
./install.sh
```

The **backup kernel** can be booted by adding, for example, the following to /boot/config.txt:
```
kernel=kernel7l-bck.img
```
Use whichever `*-bck.img` name referenced above.

## Download
Currently builds are served through Jenkins. (Sorted by level of support.)

RPi4:
* [Latest build](https://jenkins.zap.ooo/job/pi4-kernel/lastSuccessfulBuild/artifact/out/)
* [Last 50 builds](https://jenkins.zap.ooo/job/pi4-kernel/)

RPi2/3(+ Zero 2 W):
* [Latest build](https://jenkins.zap.ooo/job/pi2_3-kernel/lastSuccessfulBuild/artifact/out/)
* [Last 50 builds](https://jenkins.zap.ooo/job/pi2_3-kernel/)

RPi0/1:
* [Latest build](https://jenkins.zap.ooo/job/pi-kernel/lastSuccessfulBuild/artifact/out/)
* [Last 50 builds](https://jenkins.zap.ooo/job/pi-kernel/)