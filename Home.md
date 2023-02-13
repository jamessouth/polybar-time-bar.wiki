## Usage

In your module file:
```ini
[module/timebar]
type = custom/script
exec = bash ~/.config/polybar/timebar.sh 135
interval = 80
format = <label>
label = %{T1}%output%
```
The script is called with the number of characters (135) used to display the module. The formula for the optimal interval is:
$$\textit{optimal interval} = \frac{\textit{module time span in seconds}}{\textit{characters in module} \times \textit{number of partial characters}}$$
A higher interval will skip over updates; a shorter interval will run too often, although some of these scripts do this for color effects. So for a day (86400 seconds) and using 8 partial block characters, we get:
$$80 = \frac{86400}{135 \times 8}$$
The following table lists lengths in characters that have integer interval times when using a day and 8 partial characters. Past 100, just flip the numbers around; e.g., a length of 150 would update every 72 seconds.

|Characters|Interval|Characters|Interval|
|:-:|:-:|:-:|:-:|
|10|1080|40|270|
|12|900|45|240|
|15|720|48|225|
|16|675|50|216|
|18|600|54|200|
|20|540|60|180|
|24|450|72|150|
|25|432|75|144|
|27|400|80|135|
|30|360|90|120|
|36|300|100|108|