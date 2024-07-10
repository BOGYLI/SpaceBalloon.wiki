## APRS




## WiFi Bridge
We are using MikroTik LDF 2 devices creating a point to point WiFi connection

### Networks

#### bridge
static IPs

MikroTik ground: 10.25.0.1/24 \
MikroTik balloon: 10.25.0.2/24

#### ground
DHCP on MikroTik

MikroTik ground: 10.25.1.1/24 \
Connected PC: 10.25.1.2/24

#### balloon
DHCP on MikroTik

MikroTik balloon: 10.25.2.1/24 \
Raspberry Pi: 10.25.2.2/24