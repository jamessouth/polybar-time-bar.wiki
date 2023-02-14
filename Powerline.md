```bash
#!/usr/bin/env bash

declare -a PWR=(
"#ff0e00"
"#ff2e00"
...21 omitted...
"#ff7100"
)

IFS=\. read -a flds <<< $(awk 'BEGIN{split(strftime("%T"),a,":");f=(a[1]/24+a[2]/1440+a[3]/86400)*'$1';printf "%.6f", f}')

W=${flds[0]}

SPACES=$(($1-$W))
for ((i=0; i<$W-1; i++)); do
  if [[ $((($i+1) % 5)) -eq 0 ]];
  then WHOLE+=%{B${PWR[($i/5)+1]}}
    else WHOLE+=%{F${PWR[$i/5]}}█;
  fi
done
WHOLE+=%{F${PWR[($W-1)/5]}}%{B-}
printf '%s%*s' "$WHOLE" $SPACES ''
```
[[https://github.com/jamessouth/polybar-time-bar/blob/master/pwrln.jpg|alt=powerline-style bar]]

This example creates a powerline-style bar with some changes from the preceding scripts:
* uses whole blocks and spaces only, no partial block
* groups blocks with 5 blocks/1 color per hour, so it only has 24 colors and the module size is a multiple of 24 (120 = 5 x 24)
* color array is hex colors that will be polybar-formatted in the script

Without partial blocks, this script can update much less frequently:
$$\textit{optimal interval in seconds} = 720 = \frac{86400}{120 \times 1}$$



