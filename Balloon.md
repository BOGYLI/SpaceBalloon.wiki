![technological architecture balloon](https://github.com/BOGYLI/SpaceBalloon/blob/main/resources/diagrams/tech-arch/balloon/tech-arch-balloon.png "technological architecture balloon")

TODO

# Webcam Logic
l: off \
v0: off \
v1: off \
v2: off \

if offline (Ping an 192.168.25.2 / 10s - Fail nach 3x): \
   l: off \
   v0: cycle [2, 3] \
   v1: cycle [0, 1, 4] \
   v2: off \
   

if pop (50HPa or 25000m filter invalid data): \
   v0: cycle [0, 1, 2, 3] \
   v1: 4 \
   v2: off \

command recv -> online