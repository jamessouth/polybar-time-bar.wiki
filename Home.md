### Usage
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
```math
\textit{optimal interval} = \frac{\textit{module time span in seconds}}{\textit{characters in module} \times \textit{number of block characters}}
```
A higher interval will skip over updates; a shorter interval will run too often, although some of these scripts do this for color effects. So for 1 day (86400 seconds) and using 8 block characters, we get:
```math
80 = \frac{86400}{135 \times 8}
```
The following table lists lengths in characters that have integer interval times when using 1 day and 8 block characters. Past 100, just flip the numbers around; e.g., a length of 150 would update every 72 seconds.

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
<p>&nbsp;</p>

### Creating arrays of colors
There are a lot of color/gradient/CSS tools available but they don't generate lists of 100+ colors, so you would probably have to modify their code in order to use their color interpolation algorithms for this purpose. [This tool](https://medialab.github.io/iwanthue/) is the only one I have found that is ready to use. It generates long lists of hex colors and you can sort the colors by properties such as hue and chroma. I have gone up to 300 colors with 'hard' mode. Note that some settings will throw a silent error, so check the console if you think it didn't work.

What I have done so far to generate gradient arrays is more manual but works very well:
1. Find or generate a gradient image online.
2. Download or screenshot it.
3. Cut, modify, and/or scale its dimensions to have a `width` equal to the number of characters you are using for this module.
4. Run the `getColors` program on the image to get the colors printed out in a ready-to-copy format. Run `getColors -h` for usage. The source code is in the [gradient folder](/gradient/).

And since I wrote `getColors`, I discovered that calling `identify` (part of the `imageMagick` suite) with the `-verbose` flag will output a histogram of the colors in the image. The colors can then be isolated by running the output through `awk`. The image can be subset with the `-crop` flag to analyze just a thin strip. So a command like this:

`identify -crop 200x1+0+0 -verbose image.png | awk '/Histogram/{flag=1;next}/Rendering/{flag=0}flag {printf "\"%s\"\n", substr($3,1,7)}'`

will print a list of quoted hex colors found in the first 200 pixels of the top row of the image. Note that since this is a histogram, there may be fewer than 200 lines printed. To 'expand' the histogram data to match the output of `getColors`, run:

`identify -crop 200x1+0+0 -verbose image.png | awk '/Histogram/{flag=1;next}/Rendering/{flag=0}flag {for (c=0;c<$1+0;c++){print "\""substr($3,1,7)"\""}}'`

Here are some other [ImageMagick](https://imagemagick.org/index.php) commands that may be helpful:
* `magick -size 135x1 -define gradient:angle=90 gradient:#f1bb12-#1234be image.png` will generate a two-color, 135x1 gradient image.

* `magick image.png -resize 135x output.png` will scale an image horizontally, preserving its aspect ratio, to be 135px wide.

* `mogrify -crop 200x20+300+748 ./image.jpg` will move right 300px, down 748px from the upper left corner, then crop out a 200x20 strip and overwrite the original with it.

* `import -window root -crop 800x20+17+300 image.webp` will move right 17, down 300 from the upper left corner, then screenshot a 800x20 strip and save it as `image.webp`.

### Note on drift/slippage
Like all polybar modules, this one updates on the interval you set, not at any particular time. This may be noticeable at midnight when the time resets but the bar doesn't. This can last up to the length of the interval you set, so longer bars/shorter update intervals will have less 'drift'. [Here](https://github.com/polybar/polybar/issues/2064)