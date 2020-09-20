See Official GR reference...

* https://gr-framework.org/

### Basics

* `GR.setviewport(xmin, xmax, ymin, ymax)`
  - xmin (Numeric) — The left horizontal coordinate of the viewport.
  - xmax (Numeric) — The right horizontal coordinate of the viewport (0 <= `xmin` < `xmax` <= 1).
  - ymin (Numeric) — The bottom vertical coordinate of the viewport.
  - ymax (Numeric) — The top vertical coordinate of the viewport (0 <= `ymin` < `ymax` <= 1).


* `GR.setwindow(xmin, xmax, ymin, ymax)`
  
  - xmin (Numeric) — The left horizontal coordinate of the window (`xmin` < `xmax`).
  - xmax (Numeric) — The right horizontal coordinate of the window.
  - ymin (Numeric) — The bottom vertical coordinate of the window (`ymin` < `ymax`).
  - ymax (Numeric) — The top vertical coordinate of the window.


* `GR.axes` or `GR.axes2d`
  - x_tick (Numeric) — The interval between minor tick marks on the X axis.
  - y_tick (Numeric) — The interval between minor tick marks on the Y axis.
  - x_org (Numeric) — The world coordinates of the origin (point of intersection) of the X axis.
  - y_org (Numeric) — The world coordinates of the origin (point of intersection) of the Y axis.
  - major_x (Integer) — Unitless integer values specifying the number of minor tick intervals between major tick marks. Values of 0 or 1 imply no minor ticks. Negative values specify no labels will be drawn for the associated axis.
  - major_y (Integer) — Unitless integer values specifying the number of minor tick intervals between major tick marks. Values of 0 or 1 imply no minor ticks. Negative values specify no labels will be drawn for the associated axis.
  - tick_size (Numeric) — The length of minor tick marks specified in a normalized device coordinate unit. Major tick marks are twice as long as minor tick marks. A negative value reverses the tick marks on the axes from inward facing to outward facing (or vice versa).

* `GR.updatews`
* `GR.clearws`

* `GR.text`

### workstation

  * [Workstation Types](https://gr-framework.org/workstations.html)

| Plugin      | GKS_WSTYPE       | File Type |
|-------------|------------------|-----------|
| built-in    | pdf / 102        | PDF       |
| built-in    | ps / 62          | PS        |
| built-in    | eps / 62         | EPS       |
| videoplugin | gif / 130        | GIF       |
| videoplugin | mov / 120        | MOV       |
| videoplugin | mp4 / 160        | MP4       |
| videoplugin | webm / 161       | WEBM      |
| videoplugin | ogg / 162        | OGG       |
| gsplugin    | bmp / 320        | BMP       |
| cairoplugin | bmp / 145        | BMP       |
| gsplugin    | jpg / jpeg / 321 | JPEG      |
| cairoplugin | jpg / jpeg / 144 | JPEG      |
| gsplugin    | png / 322        | PNG       |
| cairoplugin | png / 140        | PNG       |
| gsplugin    | tif / tiff / 323 | TIFF      |
| cairoplugin | tif / tiff / 146 | TIFF      |
| figplugin   | fig / 370        | FIG       |
| svgplugin   | svg / 382        | SVG       |
| wmfplugin   | wmf / 390        | WMF       |
| htmplugin   | html / 430       | HTML      |
| pgfplugin   | pgf / 314        | PGF       |

### Line Types

* [Line Types](https://gr-framework.org/linetypes.html)

| Index  | Marker Type               | Image                                                                  |
|--------|---------------------------|------------------------------------------------------------------------|
| 1      | LINETYPE_SOLID            |![solid](https://gr-framework.org/_images/solid.png)                    |
| 2      | LINETYPE_DASHED           |![dashed](https://gr-framework.org/_images/dashed.png)                  |
| 3      | LINETYPE_DOTTED           |![dotted](https://gr-framework.org/_images/dotted.png)                  |
| 4      | LINETYPE_DASHED_DOTTED    |![dashed_dotted](https://gr-framework.org/_images/dashed_dotted.png)    |
| -1     | LINETYPE_DASH_2_DOT       |![dash_2_dot](https://gr-framework.org/_images/dash_2_dot.png)          |
| -2     | LINETYPE_DASH_3_DOT       |![dash_3_dot](https://gr-framework.org/_images/dash_3_dot.png)          |
| -3     | LINETYPE_LONG_DASH        |![long_dash](https://gr-framework.org/_images/long_dash.png)            |
| -4     | LINETYPE_LONG_SHORT_DASH  |![long_short_dash](https://gr-framework.org/_images/long_short_dash.png)|
| -5     | LINETYPE_SPACED_DASH      |![spaced_dash](https://gr-framework.org/_images/spaced_dash.png)        |
| -6     | LINETYPE_SPACED_DOT       |![spaced_dot](https://gr-framework.org/_images/spaced_dot.png)          |
| -7     | LINETYPE_DOUBLE_DOT       |![double_dot](https://gr-framework.org/_images/double_dot.png)          |
| -8     | LINETYPE_TRIPLE_DOT       |![triple_dot](https://gr-framework.org/_images/triple_dot.png)          |

### Marker Types

* [Marker Types](https://gr-framework.org/markertypes.html)

| Index  | Marker Type                 | Image                                                        | Description                           |
|--------|-----------------------------|--------------------------------------------------------------|---------------------------------------|
| 1      | MARKERTYPE_DOT              | ![img](https://gr-framework.org/_images/dot.png)             | Smallest displayable dot              |
| 2      | MARKERTYPE_PLUS             | ![img](https://gr-framework.org/_images/plus.png)            | Plus sign                             |
| 3      | MARKERTYPE_ASTERISK         | ![img](https://gr-framework.org/_images/asterisk.png)        | Asterisk                              |
| 4      | MARKERTYPE_CIRCLE           | ![img](https://gr-framework.org/_images/circle.png)          | Hollow circle                         |
| 5      | MARKERTYPE_DIAGONAL_CROSS   | ![img](https://gr-framework.org/_images/diagonal_cross.png)  | Diagonal cross                        |
| -1     | MARKERTYPE_SOLID_CIRCLE     | ![img](https://gr-framework.org/_images/solid_circle.png)    | Filled circle                         |
| -2     | MARKERTYPE_TRIANGLE_UP      | ![img](https://gr-framework.org/_images/triangle_up.png)     | Hollow triangle pointing upward       |
| -3     | MARKERTYPE_SOLID_TRI_UP     | ![img](https://gr-framework.org/_images/solid_tri_up.png)    | Filled triangle pointing upward       |
| -4     | MARKERTYPE_TRIANGLE_DOWN    | ![img](https://gr-framework.org/_images/triangle_down.png)   | Hollow triangle pointing downward     |
| -5     | MARKERTYPE_SOLID_TRI_DOWN   | ![img](https://gr-framework.org/_images/solid_tri_down.png)  | Filled triangle pointing downward     |
| -6     | MARKERTYPE_SQUARE           | ![img](https://gr-framework.org/_images/square.png)          | Hollow square                         |
| -7     | MARKERTYPE_SOLID_SQUARE     | ![img](https://gr-framework.org/_images/solid_square.png)    | Filled square                         |
| -8     | MARKERTYPE_BOWTIE           | ![img](https://gr-framework.org/_images/bowtie.png)          | Hollow bowtie                         |
| -9     | MARKERTYPE_SOLID_BOWTIE     | ![img](https://gr-framework.org/_images/solid_bowtie.png)    | Filled bowtie                         |
| -10    | MARKERTYPE_HOURGLASS        | ![img](https://gr-framework.org/_images/hourglass.png)       | Hollow hourglass                      |
| -11    | MARKERTYPE_SOLID_HGLASS     | ![img](https://gr-framework.org/_images/solid_hglass.png)    | Filled hourglass                      |
| -12    | MARKERTYPE_DIAMOND          | ![img](https://gr-framework.org/_images/diamond.png)         | Hollow diamond                        |
| -13    | MARKERTYPE_SOLID_DIAMOND    | ![img](https://gr-framework.org/_images/solid_diamond.png)   | Filled Diamond                        |
| -14    | MARKERTYPE_STAR             | ![img](https://gr-framework.org/_images/star.png)            | Hollow star                           |
| -15    | MARKERTYPE_SOLID_STAR       | ![img](https://gr-framework.org/_images/solid_star.png)      | Filled Star                           |
| -16    | MARKERTYPE_TRI_UP_DOWN      | ![img](https://gr-framework.org/_images/tri_up_down.png)     | Hollow triangles pointing up and down |
| -17    | MARKERTYPE_SOLID_TRI_RIGHT  | ![img](https://gr-framework.org/_images/solid_tri_right.png) | Filled triangle point right           |
| -18    | MARKERTYPE_SOLID_TRI_LEFT   | ![img](https://gr-framework.org/_images/solid_tri_left.png)  | Filled triangle pointing left         |
| -19    | MARKERTYPE_HOLLOW_PLUS      | ![img](https://gr-framework.org/_images/hollow_plus.png)     | Hollow plus sign                      |
| -20    | MARKERTYPE_SOLID_PLUS       | ![img](https://gr-framework.org/_images/solid_plus.png)      | Solid plus sign                       |
| -21    | MARKERTYPE_PENTAGON         | ![img](https://gr-framework.org/_images/pentagon.png)        | Pentagon                              |
| -22    | MARKERTYPE_HEXAGON          | ![img](https://gr-framework.org/_images/hexagon.png)         | Hexagon                               |
| -23    | MARKERTYPE_HEPTAGON         | ![img](https://gr-framework.org/_images/heptagon.png)        | Heptagon                              |
| -24    | MARKERTYPE_OCTAGON          | ![img](https://gr-framework.org/_images/octagon.png)         | Octagon                               |
| -25    | MARKERTYPE_STAR_4           | ![img](https://gr-framework.org/_images/star_4.png)          | 4-pointed star                        |
| -26    | MARKERTYPE_STAR_5           | ![img](https://gr-framework.org/_images/star_5.png)          | 5-pointed star (Pentagram)            |
| -27    | MARKERTYPE_STAR_6           | ![img](https://gr-framework.org/_images/star_6.png)          | 6-pointed star (Hexagram)             |
| -28    | MARKERTYPE_STAR_7           | ![img](https://gr-framework.org/_images/star_7.png)          | 7-pointed star (Heptagram)            |
| -29    | MARKERTYPE_STAR_8           | ![img](https://gr-framework.org/_images/star_8.png)          | 8-pointed star (Octagram)             |
| -30    | MARKERTYPE_VLINE            | ![img](https://gr-framework.org/_images/vline.png)           | Vertical line                         |
| -31    | MARKERTYPE_HLINE            | ![img](https://gr-framework.org/_images/hline.png)           | Horizontal line                       |
| -32    | MARKERTYPE_OMARK            | ![img](https://gr-framework.org/_images/omark.png)           | O-mark                                |

### Fonts

* [Fonts](https://gr-framework.org/fonts.html)

| Index  | Name                                |                                                                             |
|--------|-------------------------------------|-----------------------------------------------------------------------------|
| 101    | Times Roman                         | ![img](https://gr-framework.org/_images/TimesRoman.png)                     |
| 102    | Times Italic                        | ![img](https://gr-framework.org/_images/TimesItalic.png)                    |
| 103    | Times Bold                          | ![img](https://gr-framework.org/_images/TimesBold.png)                      |
| 104    | Times Bold Italic                   | ![img](https://gr-framework.org/_images/TimesBoldItalic.png)                |
| 105    | Helvetica                           | ![img](https://gr-framework.org/_images/Helvetica.png)                      |
| 106    | Helvetica Oblique                   | ![img](https://gr-framework.org/_images/HelveticaOblique.png)               |
| 107    | Helvetica Bold                      | ![img](https://gr-framework.org/_images/HelveticaBold.png)                  |
| 108    | Helvetica Bold Oblique              | ![img](https://gr-framework.org/_images/HelveticaBoldOblique.png)           |
| 109    | Courier                             | ![img](https://gr-framework.org/_images/Courier.png)                        |
| 110    | Courier Oblique                     | ![img](https://gr-framework.org/_images/CourierOblique.png)                 |
| 111    | Courier Bold                        | ![img](https://gr-framework.org/_images/CourierBold.png)                    |
| 112    | Courier Bold Oblique                | ![img](https://gr-framework.org/_images/CourierBoldOblique.png)             |
| 113    | Symbol                              | ![img](https://gr-framework.org/_images/Symbol.png)                         |
| 114    | Bookman Light                       | ![img](https://gr-framework.org/_images/BookmanLight.png)                   |
| 115    | Bookman Light Italic                | ![img](https://gr-framework.org/_images/BookmanLightItalic.png)             |
| 116    | Bookman Demi                        | ![img](https://gr-framework.org/_images/BookmanDemi.png)                    |
| 117    | Bookman Demi Italic                 | ![img](https://gr-framework.org/_images/BookmanDemiItalic.png)              |
| 118    | New Century Schoolbook Roman        | ![img](https://gr-framework.org/_images/NewCenturySchoolbookRoman.png)      |
| 119    | New Century Schoolbook Italic       | ![img](https://gr-framework.org/_images/NewCenturySchoolbookItalic.png)     |
| 120    | New Century Schoolbook Bold         | ![img](https://gr-framework.org/_images/NewCenturySchoolbookBold.png)       |
| 121    | New Century Schoolbook Bold Italic  | ![img](https://gr-framework.org/_images/NewCenturySchoolbookBoldItalic.png) |
| 122    | Avantgarde Book                     | ![img](https://gr-framework.org/_images/AvantgardeBook.png)                 |
| 123    | Avantgarde Book Oblique             | ![img](https://gr-framework.org/_images/AvantgardeBookOblique.png)          |
| 124    | Avantgarde Demi                     | ![img](https://gr-framework.org/_images/AvantgardeDemi.png)                 |
| 125    | Avantgarde Demi Oblique             | ![img](https://gr-framework.org/_images/AvantgardeDemiOblique.png)          |
| 126    | Palatino Roman                      | ![img](https://gr-framework.org/_images/PalatinoRoman.png)                  |
| 127    | Palatino Italic                     | ![img](https://gr-framework.org/_images/PalatinoItalic.png)                 |
| 128    | Palatino Bold                       | ![img](https://gr-framework.org/_images/PalatinoBold.png)                   |
| 129    | Palatino Bold Italic                | ![img](https://gr-framework.org/_images/PalatinoBoldItalic.png)             |
| 130    | Zapf Chancery Medium Italic         | ![img](https://gr-framework.org/_images/ZapfChanceryMediumItalic.png)       |
| 131    | Zapf Dingbats                       | ![img](https://gr-framework.org/_images/ZapfDingbats.png)                   |
| 232    | Computer Modern                     | ![img](https://gr-framework.org/_images/ComputerModern.png)                 |
| 233    | DejaVu Sans                         | ![img](https://gr-framework.org/_images/DejaVuSans.png)                     |

* [Environment Variables](https://gr-framework.org/environment_variables.html)