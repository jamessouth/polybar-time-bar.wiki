```bash
#!/usr/bin/env bash

declare -a RAINB=(
"%{F#ff0000}"
"%{F#ff0200}"
...132 omitted...
"%{F#f800ff}"
)

IFS=\. read -a flds <<< $(awk 'BEGIN{split(strftime("%T"),a,":");f=(a[1]/24+a[2]/1440+a[3]/86400)*'$1';printf "%.6f", f}')

W=${flds[0]}
P=${flds[1]}

EIGHTH=$((10#$P*8/1000000))
SPACES=$(($1-$W-1))
(($EIGHTH)) && printf -v PORTION '\\U258%X' $((16 - $EIGHTH)) || PORTION=" "
for ((i=0; i<$W; i++)); do WHOLE+=${RAINB[$i]}█; done
WHOLE+=${RAINB[$W]}
printf '%s%b%*s' "$WHOLE" "$PORTION" $SPACES ''
```
[[https://github.com/jamessouth/polybar-time-bar/blob/master/rnbw.webp|alt=rainbow gradient]]

This example loops through an array of colors pre-formatted as polybar [format tags](https://github.com/polybar/polybar/wiki/Formatting#format-tags). The length of the array is equal to the number of characters used to display the bar. No color is applied to the spaces, therefore your polybar's background color will appear. Later in this wiki I will provide some methods for producing long lists of colors.
