```bash
#!/usr/bin/env bash

declare -a COLORS=(
"%{F#ad1db2}"
...array of colors...
"%{F#a018bc}"
)

FUT=$(date -d "$2" +%s)
REF=$(($FUT - $(printf '%(%s)T')))
FLASHCOUNT=0

while true; do
  CUR=$(($FUT - $(printf '%(%s)T')))
  if [[ $CUR -gt 0 ]]; then
    IFS=\. read -a flds <<< $(awk 'BEGIN{f=(1-'$CUR'/'$REF')*'$1';printf "%.6f", f}')

    W=${flds[0]}
    P=${flds[1]}

    EIGHTH=$((10#$P*8/1000000))
    SPACES=$(($1-$W-1))
    (($EIGHTH)) && printf -v PORTION '\\U258%X' $((16 - $EIGHTH)) || PORTION=" "
    for ((i=0; i<$W; i++)); do WHOLE+=${COLORS[$i]}█; done
    WHOLE+=${COLORS[$W]}
    printf '%s%b%*s\n' "$WHOLE" "$PORTION" $SPACES ''
    WHOLE=""
  else
    if [[ $FLASHCOUNT -lt $4 ]]; then
      if [[ $(($CUR % 2)) -eq 0 ]]; then
        REV=%{R}
      else
        REV=""
      fi
      LEN=${#3}
      SPACES=$((($1-$LEN)/2))
      printf '%s%*s%s%*s\n' "$REV" $SPACES '' "$3" $SPACES ''
    else
      echo
    fi
    ((FLASHCOUNT++))
  fi
  sleep 1 &# ⬅ interval set here
  wait
done
```
[[https://github.com/jamessouth/polybar-time-bar/blob/master/countdown.gif|alt=progressing bar then flashing message]]

In the module file:
```ini
[module/timebar]
type = custom/script
tail = true
exec = bash ~/.config/polybar/timebar.sh 30 "2023-02-28 02:33:20" "time to go!" 20
format = <label>
label = %{T1}%output%
```
This example is called with:
* 30 for the module size
* a future date/time (other formats can be used, see `man date`)
* a message to display when the time is reached
* the number of times to flash the message (20)

This script determines the countdown period in seconds (`REF`) and displays the progress as it moves toward zero (`CUR`). When the time is up, the message appears and the background/foreground colors alternate. When the number of message flashes is reached, the display goes blank. The function is still running, but it will not update the module any more and nothing more will be logged. If you use a separate polybar, it can be killed by getting the `pid` from `top` or a similar utility, then running `kill -s KILL pid`. With `tail = true`, no interval is used in the module file. It is instead set with the `sleep` command in the `while` loop. 
