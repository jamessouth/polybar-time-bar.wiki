```bash
#!/usr/bin/env bash

declare -a RAIN2=(
"%{F#00fff9}"
"%{F#00fff0}"
...132 omitted...
"%{F#00faff}"
)

IFS=\. read -a flds <<< $(awk 'BEGIN{split(strftime("%T"),a,":");s='$1';t=strftime("%s");f=(a[1]/24+a[2]/1440+a[3]/86400)*s;printf "%.6f.%d", f, t%s}')

W=${flds[0]}
P=${flds[1]}
I=${flds[2]}

EIGHTH=$((10#$P*8/1000000))
SPACES=$(($1-$W-1))
(($EIGHTH)) && printf -v PORTION '\\U258%X' $((16 - $EIGHTH)) || PORTION=" "
for ((i=0; i<$W; i++)); do WHOLE+=${RAIN2[($i+$I) % $1]}█; done
WHOLE+=${RAIN2[($W+$I) % $1]}
printf '%s%b%*s' "$WHOLE" "$PORTION" $SPACES ''
```
[[https://github.com/jamessouth/polybar-time-bar/blob/master/loop.webp|alt=moving colors]]

This example animates the bar with just a few tweaks to the Custom script above:
* To loop seamlessly, the colors in the array are taken from a continuous gradient, rather than one moving from one color to another
* In the `awk` command, we get the time in an additional format (%s)
* We modulo that by the module size/length of the colors array (135)
* We use that value (I) to augment the loop variable in indexing the array, modulo by the module size to loop around and prevent index out-of-range
* After the loop, we do the same one more time for the partial block character and print the result
* This advances the color index of a given block every second, thereby rotating the colors through the bar
