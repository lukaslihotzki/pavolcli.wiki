Assuming sway with [popen patch](https://github.com/lukaslihotzki/sway/tree/popen), this [pahkd](https://github.com/lukaslihotzki/pahkd)-like config can be used:

```
popen volume ~/pavolcli/pavolcli
bindsym XF86AudioMute pwrite volume !
bindsym XF86AudioLowerVolume pwrite volume [
bindsym XF86AudioRaiseVolume pwrite volume ]
bindsym Shift+XF86AudioLowerVolume pwrite volume <
bindsym Shift+XF86AudioRaiseVolume pwrite volume >
```