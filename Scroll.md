```bash
#!/usr/bin/env bash

declare -a COLORS=(
"#268bd2"
"#278ad2"
...132 omitted...
"#d33682"
)

IFS=\. read -a flds <<< $(awk 'BEGIN{split(strftime("%T"),a,":");s='$1';t=strftime("%s");f=(a[1]/24+a[2]/1440+a[3]/86400)*s;printf "%.6f.%d", f, t%s}')

W=${flds[0]}
I=${flds[2]}

printf -v DT '%(%F)T %(%T)T'
LEN=${#DT}
FIRSTSPACE=$(($1-($1-$W)))
DARK=#002b36
LIGHT=#fdf6e3

for ((i=0; i<$1; i++)); do
  if [[ $i -ge $FIRSTSPACE && $i -ge $I && $i -lt $(($I + $LEN)) ]];
    then WHOLE+=%{B-}%{F$LIGHT}${DT:$(($i-$I)):1}
  elif [[ $i -ge $FIRSTSPACE ]];
    then WHOLE+=%{B-} ;# ⬅ insert no-break space (U+00A0) at end
  elif [[ $i -lt $FIRSTSPACE && $i -ge $I && $i -lt $(($I + $LEN)) ]];
    then WHOLE+=%{B${COLORS[$i]}}%{F$DARK}${DT:$(($i-$I)):1}
  else WHOLE+=%{B${COLORS[$i]}} ;# ⬅ insert no-break space (U+00A0) at end
  fi
done
WHOLE+=%{B-}
printf '%s' "$WHOLE"
```
[[https://github.com/jamessouth/polybar-time-bar/blob/master/scroll.gif|alt=the time scrolling left to right]]

This example combines elements of the Time and Rotate scripts to scroll a time format (or any message) across the module area. You may also need to enter the no-break spaces manually.
