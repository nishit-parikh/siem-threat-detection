# Attack commands

All four were run inside an isolated VMware network, against machines built for this project.

| # | Technique | Run from | Command or action |
|---|---|---|---|
| 1 | T1110.001 Password Guessing | Linux | `hydra -l nishit -P hackme.txt ssh://192.168.83.211` |
| 2 | T1499.002 Service Exhaustion Flood | Linux | `ab -n 100 -c 50 http://192.168.83.211/` |
| 3 | T1110.001 Password Guessing | Remote Desktop client | Repeated wrong passwords for `Administrator` on 192.168.83.212 |
| 4 | T1136.001 Create Account: Local Account | PowerShell on the Windows server | Create `backdoor_admin`, then add it to the local Administrators group |

`hackme.txt` was a short list of common passwords: 26 tries, none valid.
