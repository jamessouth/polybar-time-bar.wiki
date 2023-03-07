```bash
#!/usr/bin/env bash

declare -a COLORS=(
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
  then WHOLE+=%{B${COLORS[($i/5)+1]}}
    else WHOLE+=%{F${COLORS[$i/5]}}█;
  fi
done
WHOLE+=%{F${COLORS[($W-1)/5]}}%{B-}
printf '%s%*s' "$WHOLE" $SPACES ''
```
[[https://github.com/jamessouth/polybar-time-bar/blob/master/powerline.gif|alt=powerline-style bar]]

This example creates a powerline-style bar. It uses full blocks and spaces only, no partial blocks. It is called with a module length of 120 ($5 \times 24 = 120$) to print 4 blocks and 1 powerline character in 1 color per hour. The array has 24 hex colors that will be polybar-formatted in the script. By not using partial blocks, this script updates much less frequently:
```math
\textit{optimal interval in seconds} = 720 = \frac{86400}{120 \times 1}
```
