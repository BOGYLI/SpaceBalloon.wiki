## Launch

- change your working directory to the console \
  `cd console`

- install requests package \
  `pip install requests`

- startup main script \
  `python main.py`

- enter the password

### Custom Mode

- use the command line flag `-c` or `--custom`

- follow the login options

## Commands

| Command                                    | Description                                             |
|--------------------------------------------|---------------------------------------------------------|
| `h`                                        | Show help                                               |
| `q`                                        | Quit                                                    |
| `l[x]`                                     | Livestream camera `x`                                   |
| `l`                                        | Stop camera livestream                                  |
| `v[xyz]`                                   | Save video file for camera `x, y, z`                    |
| `v`                                        | Stop saving video file                                  |
| `pb`                                       | Go back a phase                                         |
| `pn`                                       | Go to next phase                                        |
| `s`                                        | Toggle sensor data display                              |
| `sc aprs`                                  | Change connection source to APRS                        |
| `sc wifi`                                  | Change connection source to WiFi                        |
| `sh gps`                                   | Change height source to GPS altitude                    |
| `sh climate`                               | Change height source to climate pressure                |
| `ts`                                       | Select title and subtitle popup from configuration list |
| `tc [title];[subtitle]`                    | Set title and subtitle popup to custom text             |
| `th`                                       | Hide title and subtitle popup                           |
| `r reboot system`                          | Reboot full Raspberry Pi system                         |
| `r restart [service]`                      | Restart a systemd service                               |
| `r start [service]`                        | Start a systemd service                                 |
| `r stop [service]`                         | Stop a systemd service                                  |
| `c[seconds]`                               | Set countdown to `seconds`                              |
| `c [month];[day];[hour];[minute];[second]` | Set countdown to date and time                          |
| `cs[seconds]`                              | Set stream countdown to `seconds`                       |
| `cs [month];[day];[hour];[minute];[second]`| Set stream countdown to date and time                   |
