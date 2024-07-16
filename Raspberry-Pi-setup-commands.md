### wifi

- Wifi network connection:
`sudo nmtui`

- Activate a connection,
option: select wifi network and input password

### get code and dependencies

- install basic packages: `sudo apt install git neovim python3-dev`

- update packages: `sudo apt update` and `sudo apt upgrade`

- clone repo with
`git clone https://github.com/BOGYLI/SpaceBalloon.git`

### configure interfaces

- append the following lines to `/boot/firmware/config.txt` to activate software I2C
`dtoverlay=i2c-gpio,bus=7,i2c_gpio_sda=8,i2c_gpio_scl=7`
`dtoverlay=i2c-gpio,bus=6,i2c_gpio_sda=12,i2c_gpio_scl=13`
`dtoverlay=i2c-gpio,bus=5,i2c_gpio_sda=22,i2c_gpio_scl=23`
`dtoverlay=i2c-gpio,bus=4,i2c_gpio_sda=5,i2c_gpio_scl=6`

`dtparam=uart0=on`

### setup

- go to the code directory: `cd SpaceBalloon`

- setup environment: `sudo ./setup.sh`

- create data directories: `sudo ./reset.sh`