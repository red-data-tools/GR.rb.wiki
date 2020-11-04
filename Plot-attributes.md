## GR::Plot - A simple, matlab-style API

* Currently the plot attributes are provided as a keyword argument.
* This page is besed on [GRUtils.jl](https://heliosdrm.github.io/GRUtils.jl).

## Getting ready
We will add keyword arguments to two simple graphs: one is a simple 2D line plot and the other is a 3D wireframe. Here, we use Rdatasets Gem to load the data.

* https://github.com/kojix2/rdatasets

### Simple 2D line plot
```ruby
require 'gr/plot'
require 'rdatasets'

passenger = RDatasets.load(:datasets, :AirPassengers)
time = passenger["time"]
value = passenger["value"]

GR.plot(time, value)
```

![plain](https://user-images.githubusercontent.com/5798442/85093930-79caef00-b228-11ea-8b27-6a7d1fb34d92.png)

### Simple 3D wireframe
```ruby
volcano = RDatasets.datasets.volcano.to_matrix.to_a.transpose
volcano = Numo::DFloat.cast(volcano)

GR.wireframe(volcano)
```

![volcano](https://user-images.githubusercontent.com/5798442/85188681-7fd1d600-b2e3-11ea-9438-90160f73f6f8.png)

# Axis guides

## title
Set the plot title as the string.

```ruby
GR.plot(time, value, title: 'Air Passenger numbers from 1949 to 1961')```
```
![title](https://user-images.githubusercontent.com/5798442/85094148-05448000-b229-11ea-9ed9-fc660d966db1.png)

## figsize

```ruby
GR.plot(time, value, figsize: [1, 1])
```
![figsize](https://user-images.githubusercontent.com/5798442/85188078-48612a80-b2df-11ea-9248-8e642a320cd3.png)

```ruby
GR.plot(time, value, figsize: [6, 2])
```
![figsize](https://user-images.githubusercontent.com/5798442/85188128-a988fe00-b2df-11ea-93d7-96710d7fe001.png)

## size

Set the approximate size of the window on the screen to be displayed in pixel size.
The default size is [600, 450].

```ruby
GR.plot(time, value, size: [480, 360])
```
![size](https://user-images.githubusercontent.com/5798442/85188549-7300b280-b2e2-11ea-9ae8-5e9b3ea71401.png)

## xlabel, ylabel, zlabel
Set the X, Y or Z axis labels as the string.

```ruby
GR.plot(time, value,
        title: 'Air Passenger numbers from 1949 to 1961',
        xlabel: 'Date',
        ylabel: "Passenger numbers (1000's)")
```
![xlabel and ylabel](https://user-images.githubusercontent.com/5798442/85094318-7e43d780-b229-11ea-9b70-a81b380fd0ff.png)

```ruby
GR.wireframe(volcano, title: "Maunga Whau (Mt Eden)",
                      xlabel: "X", ylabel: "Y", zlabel: "Z")
```
![xyzlabels](https://user-images.githubusercontent.com/5798442/85188917-2ff40e80-b2e5-11ea-83a7-894e2c875bbd.png)

## grid
Draw or disable the grid of the current plot axes.

```ruby
GR.plot(time, value, grid: false)
```
![grid](https://user-images.githubusercontent.com/5798442/85094408-b1866680-b229-11ea-91e8-ab65bcd883c5.png)

```ruby
GR.wireframe(volcano, grid: false)
```
![grid](https://user-images.githubusercontent.com/5798442/85188982-c1fc1700-b2e5-11ea-96ab-0c86be0a021c.png)

## xticks yticks zticks

Set the minor intervals of the ticks for the X, Y or Z axis, and (optionally) the number of minor ticks between major ticks.

```ruby
GR.plot(time, value, xticks:[0.5, 4], yticks: [50, 2])
```
![xtics 2D](https://user-images.githubusercontent.com/5798442/85195890-30a29a00-b311-11ea-8f84-7381729f1306.png)

```ruby
GR.wireframe(volcano, xlabel: "X", ylabel: "Y", zlabel: "Z",
                      xticks: 11,  yticks: 13,  zticks: 17)
```
![xtics 3D](https://user-images.githubusercontent.com/5798442/85196047-6dbb5c00-b312-11ea-8ff0-51e1f2111017.png)


## xticklabels yticklabels

* Under development

# Axis dimensions

## xlim ylim zlim
Set the limits for the plot axes.

```ruby
GR.plot(time, value, ylim: [0, 4000], xlim: [1920, 2020])
```
![lim](https://user-images.githubusercontent.com/5798442/85197611-28e8f280-b31d-11ea-897c-b7ae83f228f0.png)

```ruby
GR.wireframe(volcano, zlim: [80, 120])
```
![lim](https://user-images.githubusercontent.com/5798442/85197190-4e283180-b31a-11ea-9a2e-6e98bc03f788.png)

```ruby
GR.wireframe(volcano.clip(80,120), zlim: [80, 120])
```
![image](https://user-images.githubusercontent.com/5798442/85197339-57fe6480-b31b-11ea-92e7-4ba54ab098db.png)

## panzoom
Pan/zoom the axes of the current plot.

# 3-D views

## viewport
Set the viewpoint of three-dimensional plots.

## rotation
Rotate the viewpoint of the current plot by angle degrees around the vertical axis of the scene, with respect to its current position.

```ruby
30.times do |i|
  GR.wireframe(volcano, rotation: i * 3)
end
```
![rotation](https://user-images.githubusercontent.com/5798442/85204543-2489fd00-b350-11ea-815c-f3a584afb2bc.gif)

## tilt
Tilt (elevate) the viewpoint of the current plot by angle degrees over the horizontal plane, with respect to its current position.

```ruby
30.times { |i|  GR.wireframe(volcano, tilt: i * 3) }
30.times { |i|  GR.wireframe(volcano, tilt: 90 - i * 3) }
```
![tilt](https://user-images.githubusercontent.com/5798442/85204667-f527c000-b350-11ea-9188-0fbe07b12e50.gif)

Not implemented: `movefocus`, `turncamera`

# Axis scales

## xflip, yflip, zflip
Reverse the direction of the X-axis, Y-axis or Z-axis, or set them back to their normal direction.

```ruby
GR.plot time, value, GR.subplot(2,2,1, xflip: false, yflip: false, label: "default",    location: 2)
GR.plot time, value, GR.subplot(2,2,2, xflip: true,  yflip: false, label: "x flipped",  location: 1)
GR.plot time, value, GR.subplot(2,2,3, xflip: false, yflip: true , label: "y fipped",   location: 3)
GR.plot time, value, GR.subplot(2,2,4, xflip: true,  yflip: true , label: "x,y fipped", location: 4)
```
![flip 2D](https://user-images.githubusercontent.com/5798442/85204927-d4f90080-b352-11ea-9007-c8d48101af3b.png)

```ruby
GR.wireframe volcano, GR.subplot(2,2,1, xflip: false, yflip: false)
GR.wireframe volcano, GR.subplot(2,2,2, xflip: true,  yflip: false)
GR.wireframe volcano, GR.subplot(2,2,3, xflip: false, yflip: true )
GR.wireframe volcano, GR.subplot(2,2,4, xflip: true,  yflip: true )
```
![flip 3D](https://user-images.githubusercontent.com/5798442/85215857-32c03380-b3b9-11ea-83fe-d19d9a1d16cb.png)

## xlog, ylog, zlog
Set the X-axis, Y-axis or Z-axis to be drawn in logarithmic scale, or in linear scale.

```ruby
GR.plot time, value, GR.subplot(2,1,1, ylabel: "Y")
GR.plot time, value, GR.subplot(2,1,2, ylabel: "ylog", ylog: true)
```
![ylog](https://user-images.githubusercontent.com/5798442/85216787-eaf2d980-b3c3-11ea-930f-f5b49984bb96.png)

```ruby
GR.wireframe volcano xlog: true
```
![xlog](https://user-images.githubusercontent.com/5798442/85217473-8f791980-b3cc-11ea-94f6-752ce243637c.png)

```ruby
GR.wireframe volcano ylog: true
```
![ylog](https://user-images.githubusercontent.com/5798442/85217484-a586da00-b3cc-11ea-8d21-648ff58c9905.png)

```ruby
GR.wireframe volcano xlog: true, ylog: true
```
![xylog](https://user-images.githubusercontent.com/5798442/85217487-b0416f00-b3cc-11ea-81eb-30069dd9dcb3.png)

```ruby
GR.wireframe volcano -100, zlog: true
```
![zlog](https://user-images.githubusercontent.com/5798442/85217556-3bbb0000-b3cd-11ea-8e64-18ed3fc11f50.png)

complete nonsense. 

Not implemented: `radians`

# Geometry guides

## location
Set the legend of the plot, using a series of labels.

In GRUtils `legend`

![location](https://user-images.githubusercontent.com/5798442/85218096-d3bae880-b3d1-11ea-89bb-b2ac63c6fa68.png)
![location](https://user-images.githubusercontent.com/5798442/85218101-d9b0c980-b3d1-11ea-8e93-4472f1688660.png)
![location](https://user-images.githubusercontent.com/5798442/85218108-dddce700-b3d1-11ea-94ec-a22a993bf805.png)
![location](https://user-images.githubusercontent.com/5798442/85218110-e33a3180-b3d1-11ea-932a-da5122f9bff3.png)

Not implemented: `geometrykinds`, `colorbar`

# Colors

## backgroundcolor
Add a custom background color to the current figure.

```ruby
GR.plot(time, value, "wp", backgroundcolor: 1)
```
![image](https://user-images.githubusercontent.com/5798442/85218803-9efe5f80-b3d8-11ea-9034-d80eec261ded.png)

## colormap
Set or retrieve the values of the current colormap.
* https://gr-framework.org/colormaps.html

The following examples are useful for checking the colormap in your environment.
* https://github.com/red-data-tools/GR.rb/blob/master/examples/colormaps.rb

![colormap](https://user-images.githubusercontent.com/5798442/85218899-b9850880-b3d9-11ea-88c7-d223dc7bf6bc.png)

```ruby
GR.contourf(volcano, colormap: 40)
```
![colormap](https://user-images.githubusercontent.com/5798442/85219912-6feceb80-b3e2-11ea-967b-e86d63805305.png)

```ruby
GR.contourf(volcano, colormap: 1)
```
![colormap](https://user-images.githubusercontent.com/5798442/85219838-ea693b80-b3e1-11ea-8589-3f43c5f05766.png)

# Font

`GR::Plot::FONT`

|Name                           |     |
|-------------------------------|-----|
|Times_Roman                    | 101 |
|Times_Italic                   | 102 |
|Times_Bold                     | 103 |
|Times_BoldItalic               | 104 |
|Helvetica_Regular              | 105 |
|Helvetica_Oblique              | 106 |
|Helvetica_Bold                 | 107 |
|Helvetica_BoldOblique          | 108 |
|Courier_Regular                | 109 |
|Courier_Oblique                | 110 |
|Courier_Bold                   | 111 |
|Courier_BoldOblique            | 112 |
|Symbol                         | 113 |
|Bookman_Light                  | 114 |
|Bookman_LightItalic            | 115 |
|Bookman_Demi                   | 116 |
|Bookman_DemiItalic             | 117 |
|NewCenturySchlbk_Roman         | 118 |
|NewCenturySchlbk_Italic        | 119 |
|NewCenturySchlbk_Bold          | 120 |
|NewCenturySchlbk_BoldItalic    | 121 |
|AvantGarde_Book                | 122 |
|AvantGarde_BookOblique         | 123 |
|AvantGarde_Demi                | 124 |
|AvantGarde_DemiOblique         | 125 |
|Palatino_Roman                 | 126 |
|Palatino_Italic                | 127 |
|Palatino_Bold                  | 128 |
|Palatino_BoldItalic            | 129 |
|ZapfChancery_MediumItalic      | 130 |
|ZapfDingbats                   | 131 |
|CMUSerif-Math                  | 232 |
|DejaVuSans                     | 233 |
|PingFangSC                     | 234 |