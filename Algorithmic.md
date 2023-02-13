## Algorithmic

```bash
#!/usr/bin/env bash

IFS=\. read -a flds <<< $(awk 'BEGIN{split(strftime("%T"),a,":");f=(a[1]/24+a[2]/1440+a[3]/86400)*'$1';printf "%.6f", f}')

W=${flds[0]}
P=${flds[1]}

EIGHTH=$((10#$P*8/1000000))
SPACES=$(($1-$W-1))
(($EIGHTH)) && printf -v PORTION '\\U258%X' $((16 - $EIGHTH)) || PORTION=" "
for ((i=0; i<$W; i++)); do printf -v C '%%{F#a4%04x}' $(($i*49));WHOLE+=${C}█; done
printf '%s%b%*s' "$WHOLE" "$PORTION" $SPACES ''
```
[[https://github.com/jamessouth/polybar-time-bar/blob/master/algo.jpg|alt=series of short similar gradients]]

The rest of these scripts use polybar [format tags](https://github.com/polybar/polybar/wiki/Formatting#format-tags) to set background and foreground colors before each character. In the loop, the `printf` command takes the loop variable (`$i`) multiplied by an arbitrary value (`49`) and injects it as a hex value to create a color in the format tag, stored in the variable `C`. `C` is then concatenated to `WHOLE` before the block character, setting its color. The format tag `%%{F#a4%04x}` works like this:
| | |
|:-|:-|
|%%|a literal %|
|{F#|open brace, F for foreground, # for hex color|
|a4|arbitrary red value|
|%04x|printf formatting for 0-padded hex value, width 4|
|}|close brace|

The width of the zero-padded hex value must be enough to accomodate whatever number you want to put there to create a color algorithmically. If it overflows it will error. In this example the partial block will have the same color as the preceding full block.
