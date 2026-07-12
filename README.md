# MacBook+Archlinux=<3

### Making a MacBook happy with Arch Linux

>Prerequisites:
MacBook Pro 13,2 2016, 4 thunderbolts, 3 ports  
2,9 GHz Dual-Core Intel Core i5 8GB  
installed Arch Linux (tested on 7.1.3-arch1-1 x86_64)

### WI-FI
- download a config for a Broadcom chip driver  
`curl -L -o /tmp/brcmfmac43602-pcie.txt \
https://gist.githubusercontent.com/MikeRatcliffe/9614c16a8ea09731a9d5e91685bd8c80/raw/brcmfmac43602-pcie.txt`  
`sudo cp /tmp/brcmfmac43602-pcie.txt "/usr/lib/firmware/brcm/brcmfmac43602-pcie.Apple Inc.-MacBookPro13,2.txt"`
- check the MAC address in `ip link`
- put the MAC address into the config instead of `xx:xx:xx:xx:xx:xx`
- apply params to the kernel  
`echo "options brcmfmac feature_disable=0x82000" | sudo tee /etc/modprobe.d/brcmfmac.conf`
- reload the driver and check it  
`sudo modprobe -r brcmfmac_wcc brcmfmac`  
`sudo modprobe brcmfmac`  
`lsmod | grep brcmfmac`
- restart the Network Manager  
`sudo systemctl restart NetworkManager`

### Coolers
- install packages  
`sudo pacman -S lm_sensors stress-ng`
- run sensors detection, answer YES everywhere  
`sudo sensors-detect`
- load module and check it  
`sudo modprobe applesmc`  
`lsmod | grep applesmc`
- do the stress test  
`watch -n 1 sensors`  
in another terminal  
`stress-ng --cpu 4 --timeout 2m --metrics-brief`  
max temperature was 80 degrees, fans didn't run higher than 4500 rpm  
usual temperature: 30-55 degrees

### Touchbar 
can be fixed on LTS, decided to bind `Caps Lock` to  `Esc` and `Fn + [NUMBER]` to `F[NUMBER]`  
- install keyd  
`sudo pacman -S keyd`
- enable it  
`sudo systemctl enable --now keyd`
- create a default config here  
`sudo nano /etc/keyd/default.conf`
- put there
```
[ids]
*

[main]
capslock = esc
fn = layer(functions)

[functions]
1 = f1
2 = f2
3 = f3
4 = f4
5 = f5
6 = f6
7 = f7
8 = f8
9 = f9
0 = f10
minus = f11
equal = f12
```
- reload keyd  
`sudo keyd reload`

### Sound + Mic
- install some packages (if not yet)  
`sudo pacman -S linux-headers dkms wget pipewire pipewire-pulse wireplumber pipewire-alsa alsa-utils alsa-firmware sof-firmware pavucontrol`
- patch the driver  
`git clone https://github.com/davidjo/snd_hda_macbookpro.git` - don't remove this directory otherwise dkms won't rebuild it  
`cd snd_hda_macbookpro`  
`sudo ./install.cirrus.driver.sh -i` - flag -i means the driver is registered with dkms and must be rebuilt on kernel update  
`dkms status` - check if registered with dkms
- reboot
- if airpods/other BT headphones connected, their mic isn't working, and it crashes the sound in calls.  
use headphones output + internal mic.  
- if smth becomes upset - restart pipewire  
`systemctl --user restart pipewire pipewire-pulse wireplumber`
