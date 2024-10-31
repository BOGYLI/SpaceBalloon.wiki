Welcome to the Space Balloon Wiki!

All technological details will be documented here. If anything is missing,
please do not hesitate to contact the authors [@Nikogenia](https://github.com/Nikogenia)
and [@Valis World](https://github.com/valis-world). Thanks!

A scientific paper is still work in progress and will be published in the near future.

_NOTE: THIS WIKI IS STILL IN PRODUCTION!_

# Overview

General information about the different technological areas can be found on the following pages:
- [[Balloon]] explains everything that rises to the sky
- [[Ground]] takes a view on our mission control
- [[Cloud]] gives a taste of the server architecture
- [[Communication]] connects all of our systems

If you are looking for specific usage guides, you are welcome to visit them:
- [[Hardware Guide]]
- [[Software Guide]]

## Technological architecture
![technological architecture balloon](https://github.com/BOGYLI/SpaceBalloon/blob/main/resources/diagrams/tech-arch-balloon.png "technological architecture balloon")

There are two areas: the raspberry pi in the balloon and the ground setup. These are connected in a slow but reliable and an experimental high bandwidth way. Read more about the APRS and WiFi Bridge communication and a detailed technological explanation on the following pages:



## Cloud architecture
![cloud architecture](https://github.com/BOGYLI/SpaceBalloon/blob/main/resources/diagrams/architecture-cloud.png "cloud architecture")

There are two dedicated cloud servers running in the Hetzner Cloud. The first one is a docker host without a desktop environment and and the second one contains a desktop OS, that is ready to be used with remote access.
