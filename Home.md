Welcome to the Space Balloon Wiki!

All technological details will be documented here. If anything is missing,
please do not hesitate to contact the authors [@Nikogenia](https://github.com/Nikogenia)
and [@Valis World](https://github.com/valis-world). Thanks!

A scientific paper is still in production will be published in the near future.

NOTE: THIS WIKI IS STILL IN PRODUCTION!

# Overview



## Technological architecture
![technological architecture](https://github.com/BOGYLI/SpaceBalloon/blob/main/resources/diagrams/architecture-technological.png "technological architecture")

There are two areas: the raspberry pi in the balloon and the ground setup. These are connected in a slow but reliable and an experimental high bandwidth way. Read more about the APRS and WiFi Bridge communication and a detailed technological explanation on the following pages:

- [Communication](https://github.com/BOGYLI/SpaceBalloon/wiki/Communication)
- [Balloon](https://github.com/BOGYLI/SpaceBalloon/wiki/Balloon)
- [Ground](https://github.com/BOGYLI/SpaceBalloon/wiki/Ground)

## Cloud architecture
![cloud architecture](https://github.com/BOGYLI/SpaceBalloon/blob/main/resources/diagrams/architecture-cloud.png "cloud architecture")

There are two dedicated cloud servers running in the Hetzner Cloud. The first one is a docker host without a desktop environment and and the second one contains a desktop OS, that is ready to be used with remote access.
