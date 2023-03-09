### Usage
In your module file:
```ini
[module/timebar]
type = custom/script
;exec = bash path/to/timebar/scripts/[ScriptName].sh [module size]
exec = bash ~/.config/polybar/timebar/Algorithmic.sh 135
interval = 80
format = <label>
label = %{T1}%output%
```
The script is called with the number of characters (135) used to display the module. The formula for the optimal interval is:
```math
\textit{optimal interval} = \frac{\textit{module time span in seconds}}{\textit{characters in module} \times \textit{number of block characters}}
```
A higher interval will skip over updates; a shorter interval will run too often, although some of these scripts are animated with 1 second intervals. So for 1 day (86400 seconds) and using 8 block characters, we get:
```math
80 = \frac{86400}{135 \times 8}
```
The following table lists lengths in characters that have integer interval times when using 1 day and 8 block characters:

|Characters|Interval|Characters|Interval|Characters|Interval|Characters|Interval|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|10|1080|40|270|108|100|300|36|
|12|900|45|240|120|90|360|30|
|15|720|48|225|135|80|400|27|
|16|675|50|216|144|75|432|25|
|18|600|54|200|150|72|450|24|
|20|540|60|180|180|60|540|20|
|24|450|72|150|200|54|600|18|
|25|432|75|144|216|50|675|16|
|27|400|80|135|225|48|720|15|
|30|360|90|120|240|45|900|12|
|36|300|100|108|270|40|1080|10|
<p>&nbsp;</p>

### Creating arrays of colors
There are a lot of color/gradient/CSS tools available but they don't generate lists of 100+ colors, so you would probably have to modify their code in order to use their color interpolation algorithms for this purpose. [This tool](https://medialab.github.io/iwanthue/) is the only one I have found that is ready to use. It generates long lists of hex colors and you can sort the colors by properties such as hue and chroma. Note that some settings combinations will throw a silent error, so check the console if you think it didn't work. Enabling 'hard' mode seems to help.

What I have done so far to generate gradient arrays is more manual but works very well:
1. Find or generate a gradient image online.
2. Download or screenshot it.
3. Cut, modify, and/or scale its dimensions to have a `width` in pixels equal to the number of characters you are using for this module.
4. Run the `getColors` program on the image to get the colors printed out in a ready-to-copy format. Run `getColors -h` for usage. The source code is in the [gradient folder](/gradient/).

And since I wrote `getColors`, I discovered that calling `identify` (part of the `imageMagick` suite) with the `-verbose` flag will output histogram data of the colors in the image. The colors can then be isolated by running the output through `awk`. The image can be subset with the `-crop` flag to analyze just a thin strip. So a command like this:

```bash
identify -crop 200x1+0+0 -verbose image.png | awk '/Histogram/{flag=1;next}/Rendering/{flag=0}flag {printf "\"%s\"\n", substr($3,1,7)}'
```

will print a list of quoted hex colors found in the first 200 pixels of the top row of the image. The colors have alpha values appended, so we `substr` those off. You can prepend them like polybar does by calling `substr` again and placing them first. Here also you could add a polybar formatting prefix/suffix like with `getColors`. Note that since this is a histogram, there may be fewer than 200 lines printed. To 'expand' the histogram data, run:

```bash
identify -crop 200x1+0+0 -verbose image.png | awk '/Histogram/{flag=1;next}/Rendering/{flag=0}flag {for (c=0;c<$1+0;c++){print "\""substr($3,1,7)"\""}}'
```
A major caveat with this method is that `identify` sorts the colors in the histogram, so they are not printed in the order encountered in the image. You may have to manually reorder them. 

Here are some other [ImageMagick](https://imagemagick.org/index.php) commands that may be helpful:
* `magick -size 135x1 -define gradient:angle=90 gradient:#f1bb12-#1234be image.png` will generate a two-color, 135x1 gradient image.

* `magick image.png -resize 135x output.png` will scale an image horizontally, preserving its aspect ratio, to be 135px wide.

* `mogrify -crop 200x20+300+748 ./image.jpg` will move right 300px, down 748px from the upper left corner of the image, then crop out a 200x20 strip and overwrite the original with it.

* `import -window root -crop 800x20+17+300 image.webp` will move right 17, down 300 from the upper left corner of your screen, then screenshot a 800x20 strip and save it as `image.webp`.
<p>&nbsp;</p>

### Periods other than a day
Changing the time period covered by the bar is simple:
* Change the [strftime](https://man7.org/linux/man-pages/man3/strftime.3.html) format
* The time fields are separated and split by colon (:), so add them if needed
* Recalculate the portion of the period that has passed (`f`) using the elements of the `a` array created by splitting the time format
* Update the interval in your module file, if needed

[[https://github.com/jamessouth/polybar-time-bar/blob/master/home.gif|alt=bash code]]

Some examples (intervals based on 135 module size and 8 partial blocks):
|Period|Format|Calculation|Interval|
|:-:|:-:|:-:|:-:|
|1 hour|%M:%S|$a[1]/60+a[2]/3600$|3.3|
|1 day (default)|%T|$a[1]/24+a[2]/1440+a[3]/86400$|80|
|1 month (Feb)|%e:%T|$(a[1]-1)/28+a[2]/672+a[3]/40320+a[4]/2419200$|2240|
|1 year (non-leap)|%j:%T|$(a[1]-1)/365+a[2]/8760+a[3]/525600+a[4]/31536000$|29200|
<p>&nbsp;</p>

### Note on drift/slippage
Like all polybar modules, this one updates on the interval you set, not at any particular time. This may be noticeable at midnight when the time resets but the bar doesn't. This can last up to the interval you set, so longer bars/shorter update intervals will have less 'drift'. This may also happen on animated scripts that update every second - they drift from the actual time and 'correct' periodically by skipping ahead a position. [This issue](https://github.com/polybar/polybar/issues/2064) has a short discussion. 