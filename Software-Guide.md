[Raspberry Pi Software Setup](#raspberry-pi-software-setup)

# Raspberry Pi Software Setup

## WiFi

- WiFi network connection \
  `sudo nmtui`

- activate a connection, option: select wifi network and input password

## Code and Dependencies

- add package repositories \
  `curl -s https://packagecloud.io/install/repositories/ookla/speedtest-cli/script.deb.sh | sudo bash`

- install basic packages \
  `sudo apt install git neovim python3-dev tcpdump wireguard ffmpeg ntp rclone speedtest sysbench stress`

- update packages \
  `sudo apt update && sudo apt upgrade`

- clone repository with \
  `git clone https://github.com/BOGYLI/SpaceBalloon.git`

- add the following bash alias configuration to the end of `/etc/bash.bashrc`
```
splog() {
    sudo journalctl -o cat -e -u balloon-$1.service
}

splogf() {
    sudo journalctl -o cat -f -u balloon-$1.service
}

spt() {
    cd /home/maker/SpaceBalloon
    sudo tools/$1.sh
}

alias sp='cd /home/maker/SpaceBalloon'
```

- reload aliases with \
  `source /etc/bash.bashrc`

- setup rclone and configure a remote called `hetzner` for the storage box \
  `sudo rclone config`

## Configure Interfaces

- append `panic=10 usbcore.autosuspend=-1` to `/boot/firmware/cmdline.txt` to activate kernel crash recovery

- make sure I2C is enabled by uncommenting `dtparam=i2c_arm=on`

- append the following lines to `/boot/firmware/config.txt` to activate software I2C
```
dtoverlay=i2c-gpio,bus=7,i2c_gpio_sda=8,i2c_gpio_scl=7
dtoverlay=i2c-gpio,bus=6,i2c_gpio_sda=12,i2c_gpio_scl=13
dtoverlay=i2c-gpio,bus=5,i2c_gpio_sda=22,i2c_gpio_scl=23
dtoverlay=i2c-gpio,bus=4,i2c_gpio_sda=5,i2c_gpio_scl=6

dtparam=uart0=on

usb_max_current_enable=1
```

- edit the bootloader with `sudo rpi-eeprom-config --edit` by adding the line `PSU_MAX_CURRENT=5000`

- write the following VPN configuration to `/etc/wireguard/wg0.conf` (replace the keys accordingly)
```
[Interface]
PrivateKey = #
Address = 10.25.1.2/24

[Peer]
PublicKey = #
AllowedIPs = 10.25.1.0/24,10.25.0.0/24
Endpoint = server.balloon.nikogenia.de:51820
PersistentKeepalive = 25
```

- enable the wireguard service with the following systemctl commands
```
sudo systemctl enable wg-quick@wg0.service
sudo systemctl daemon-reload
sudo systemctl start wg-quick@wg0
sudo systemctl status wg-quick@wg0
```

- restart the system
  `sudo reboot`

## Space Balloon Software

- go to the code directory \
  `cd SpaceBalloon`

- setup environment \
  `sudo ./setup.sh`

- configure `config.yml` with secrets

- create data directories \
  `sudo ./reset.sh`

- start all services \
  `sudo ./startall.sh`