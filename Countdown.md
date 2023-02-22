```bash
#!/usr/bin/env bash

declare -a RAINB=(
"%{F#ff0000}"
"%{F#ff0200}"
...132 omitted...
"%{F#f800ff}"
)

FUT=$(date -d "$2" +%s)
REF=$(($FUT - $(printf '%(%s)T')))

while true; do
  CUR=$(($FUT - $(printf '%(%s)T')))
  if [[ $CUR -gt 0 ]]; then
    IFS=\. read -a flds <<< $(awk 'BEGIN{f=(1-'$CUR'/'$REF')*'$1';printf "%.6f", f}')

    W=${flds[0]}
    P=${flds[1]}

    EIGHTH=$((10#$P*8/1000000))
    SPACES=$(($1-$W-1))
    (($EIGHTH)) && printf -v PORTION '\\U258%X' $((16 - $EIGHTH)) || PORTION=" "
    for ((i=0; i<$W; i++)); do WHOLE+=${RAINB[$i]}█; done
    WHOLE+=${RAINB[$W]}
    printf '%s%b%*s\n' "$WHOLE" "$PORTION" $SPACES ''
    WHOLE=""
  else
    if [[ $(($CUR % 2)) -eq 0 ]]; then
      REV=%{R}
    else
      REV=""
    fi
    LEN=${#3}
    SPACES=$((($1-$LEN)/2))
    printf '%s%*s%s%*s\n' "$REV" $SPACES '' "$3" $SPACES ''
  fi
  sleep 1 &# ⬅ interval set here
  wait
done
```
[[https://github.com/jamessouth/polybar-time-bar/blob/master/countdown.webp|alt=progressing bar then flashing message]]

This example shows another way to both calculate progress and execute the script. It is called with more arguments and `tail = true` in the module file:
```ini
[module/timebar]
type = custom/script
tail = true
exec = bash ~/.config/polybar/timebar.sh 30 "2023-02-22 01:20:00" "time to go!"
format = <label>
label = %{T1}%output%
```
The script is called with 30 for the module size, a date/time to count down to (other formats can be used, see `man date`), and a message to display when the time is reached. It gets the period in seconds (`REF`), then it counts down to zero (`CUR`) and displays how close the time is to reaching `REF`. When the time is up, the message appears and the bar flashes as the background/foreground colors alternate. With `tail = true`, no interval is used in the module file. It is instead set with the `sleep` command in the `while` loop. 
