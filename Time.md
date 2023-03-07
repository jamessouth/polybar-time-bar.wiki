You can combine a time display with this module:
* Use the multiple-state functionality [shown here](https://github.com/polybar/polybar/wiki/Module:-script#examples) to send a signal to the script and change the display with a mouse click

* Create a separate, transparent-background polybar and superimpose it on the bar displaying this module &#8594; [[https://github.com/jamessouth/polybar-time-bar/blob/master/time1.gif|alt=date and time with gradient background]]

* Integrate the time into the output &#8628;
```bash
#!/usr/bin/env bash

declare -a COLORS=(
"#268bd2"
"#278ad2"
...132 omitted...
"#d33682"
)

IFS=\. read -a flds <<< $(awk 'BEGIN{split(strftime("%T"),a,":");f=(a[1]/24+a[2]/1440+a[3]/86400)*'$1';printf "%.6f", f}')

W=${flds[0]}

printf -v DT '%(%F)T %(%T)T'
LEN=${#DT}
FIRSTSPACE=$(($1-($1-$W)))
BEG=$((($1/2) - ($LEN/2)))
DARK=#002b36
LIGHT=#fdf6e3

for ((i=0; i<$1; i++)); do
  if [[ $i -ge $FIRSTSPACE && $i -ge $BEG && $i -lt $(($BEG + $LEN)) ]];
    then WHOLE+=%{B-}%{F$LIGHT}${DT:$(($i-$BEG)):1}
  elif [[ $i -ge $FIRSTSPACE ]];
    then WHOLE+=%{B-} ;# ⬅ insert no-break space (U+00A0) at end
  elif [[ $i -lt $FIRSTSPACE && $i -ge $BEG && $i -lt $(($BEG + $LEN)) ]];
    then WHOLE+=%{B${COLORS[$i]}}%{F$DARK}${DT:$(($i-$BEG)):1}
  else WHOLE+=%{B${COLORS[$i]}} ;# ⬅ insert no-break space (U+00A0) at end
  fi
done
WHOLE+=%{B-}
printf '%s' "$WHOLE"
```
[[https://github.com/jamessouth/polybar-time-bar/blob/master/time2.gif|alt=the time]] *Bar deliberately shortened to show characters in space area*

This example also omits partial block characters and sets background and foreground colors, so the array has unformatted hex colors. Use an interval appropriate for your time format. Note that if you copy and paste this code, the no-break spaces may not appear properly and you will need to enter them.

How it works:
* gets the time in a [strftime](https://man7.org/linux/man-pages/man3/strftime.3.html) format
* takes the length of said format
* determines the first index of the bar that will be a space
* gets the index where the centered time display will begin
* loops through the display length and for each index determines:
  * if it is bar or space
  * if it should display part of the time or not
* clears the background color and prints the result
