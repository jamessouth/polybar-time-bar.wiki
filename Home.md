#### Usage

In your module file:
```ini
[module/timebar]
type = custom/script

exec = bash ~/.config/polybar/timebar.sh 135

interval = 80
format = <label>
format-foreground = ${colors.blue}
label = %{T1}%output%
```