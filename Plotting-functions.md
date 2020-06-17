## Getting ready

you'll need the `ruby-gr`, `numo-narray` gems.

```ruby
require 'gr/plot'
require 'numo/narray'
```



# Line Plots

## plot

Draw one or more line plots.

```ruby
x = Numo::DFloat.linspace(0, 10, 1001)
y = Numo::NMath.sin(x)

GR.plot(x, y)
```

[`plot`](wiki/Plotting-functions#plot)
[`step`](wiki/Plotting-functions#step)
[`plot3`](wiki/Plotting-functions#plot3)
[`polar`](wiki/Plotting-functions#polar)
[`scatter`](wiki/Plotting-functions#scatter)
[`scatter3`](wiki/Plotting-functions#scatter3)
[`stem`](wiki/Plotting-functions#stem)
[`barplot`](wiki/Plotting-functions#barplot)
[`histogram`](wiki/Plotting-functions#histogram)
[`polarhistogram`](wiki/Plotting-functions#polarhistogram)
[`hexbin`](wiki/Plotting-functions#hexbin)
[`contour`](wiki/Plotting-functions#contour)
[`contourf`](wiki/Plotting-functions#contourf)
[`tricont`](wiki/Plotting-functions#tricont)
[`surface`](wiki/Plotting-functions#surface)
[`trisurf`](wiki/Plotting-functions#trisurf)
[`wireframe`](wiki/Plotting-functions#wireframe)
[`volume`](wiki/Plotting-functions#volume)
[`heatmap`](wiki/Plotting-functions#heatmap)
[`polarheatmap`](wiki/Plotting-functions#polarheatmap)
[`shade`](wiki/Plotting-functions#shade)
[`imshow`](wiki/Plotting-functions#imshow)
[`isosurface`](wiki/Plotting-functions#isosurface)

![plot](https://user-images.githubusercontent.com/5798442/80851620-c1d48900-8c5d-11ea-8c78-376bb3b2d644.png)

## step

Draw one or more staircase or step plots.

* where: mid pre post

```ruby
x = Numo::DFloat.linspace(0, 10, 51)
y = Numo::NMath.sin(x)

GR.step(x, y)
```

![step](https://user-images.githubusercontent.com/5798442/80851791-c188bd80-8c5e-11ea-865f-527db1846a61.png)

## plot3

Draw one or more three-dimensional line plots.

```ruby
x = Numo::DFloat.linspace(0, 30, 1000)
y = Numo::NMath.cos(x) * x
z = Numo::NMath.sin(x) * x

GR.plot3(x, y, z)
```

![plot3](https://user-images.githubusercontent.com/5798442/80851853-188e9280-8c5f-11ea-9416-44a558706607.png)

## polar

Draw one or more polar plots.

```ruby
angles = Numo::DFloat.linspace(0, 2 * Math::PI, 40)
radii = Numo::DFloat.linspace(0, 20, 40)

GR.polar(angles, radii)
```

![polar](https://user-images.githubusercontent.com/5798442/80851874-47a50400-8c5f-11ea-89ff-1186d5942801.png)

# Scatter Plots

## scatter

Draw a scatter plot.

```ruby
x = Numo::DFloat.linspace(0, 1, 51)
y = x - x**2
s = x * 200

GR.scatter(x, y, s)
```

![scatter](https://user-images.githubusercontent.com/5798442/80852173-73c18480-8c61-11ea-9625-cdaf4c07a659.png)

```ruby
x = Numo::DFloat.linspace(0, 1, 51)
y = x - x**2
s = Numo::DFloat.linspace(50, 300, x.size)
c = Numo::DFloat.linspace(0, 255, x.size)

GR.scatter(x, y, s, c)
```

![scatter](https://user-images.githubusercontent.com/5798442/80852185-850a9100-8c61-11ea-8e41-3a49cae38b9d.png)

## scatter3

Draw a three-dimensional scatter plot.

```ruby
x = 2 * Numo::DFloat.new(100).rand - 1
y = 2 * Numo::DFloat.new(100).rand - 1
z = 2 * Numo::DFloat.new(100).rand - 1
c = 999 * Numo::DFloat.new(100).rand + 1

GR.scatter3(x, y, z, c)
```

![scatter3](https://user-images.githubusercontent.com/5798442/80852233-e3d00a80-8c61-11ea-805a-2b1356425dba.png)

# Stem Plots

## stem

Draw a stem plot.

```ruby
x = Numo::DFloat.linspace(-2, 2, 40)
y = x ** 3 + x ** 2 + x + 6

GR.stem(x, y)
```

![stem](https://user-images.githubusercontent.com/5798442/80852331-b0da4680-8c62-11ea-99ee-e393acf86028.png)

# Bar Plots

## barplot

Draw a bar plot.

* horizontal: true false

```ruby
continents = ["Africa", "America", "Asia", "Europe", "Oceania"]
population_2010 = [1044, 944, 4170, 735, 36]

GR.barplot(continents, population_2010)
```

![barplot](https://user-images.githubusercontent.com/5798442/80907904-b49ac580-8d55-11ea-87f4-59dc14196c26.png)

# Histograms

## histogram

Draw a histogram of data.

* nbins: Integer

```ruby
x = Numo::DFloat.new(10_000).rand_norm

GR.histogram(x)
```

![histogram](https://user-images.githubusercontent.com/5798442/80852386-1f1f0900-8c63-11ea-91e6-a01d9c2530cb.png)

## polarhistogram

## hexbin

Draw a hexagon binning plot.

* nbins: Integer

```ruby
x = Numo::DFloat.new(10_000).rand_norm
y = Numo::DFloat.new(10_000).rand_norm

GR.hexbin(x, y)
```

![hexbin](https://user-images.githubusercontent.com/5798442/80852515-2a266900-8c64-11ea-8eec-84fa20379174.png)

# Contour Plots

## contour

Draw a contour plot.

* levels: Integer

```ruby
x = 8 * Numo::DFloat.new(60).rand - 4
y = 8 * Numo::DFloat.new(60).rand - 4
z = Numo::NMath.sin(x) + Numo::NMath.cos(y)

GR.contour(x, y, z)
```

![contour](https://user-images.githubusercontent.com/5798442/80852802-635fd880-8c66-11ea-90e8-bd8f6489d3ca.png)

```ruby
_x = Numo::DFloat.linspace(-2, 2, 40)
_y = Numo::DFloat.linspace(0, Math::PI, 20)
x = (_x.expand_dims(0) * Numo::DFloat.ones(_y.size, 1)).flatten
y = (_y.expand_dims(1) * Numo::DFloat.ones(1, _x.size)).flatten
z = (Numo::NMath.sin(x) + Numo::NMath.cos(y)).flatten

GR.contour(x, y, z)
```

![contour](https://user-images.githubusercontent.com/5798442/80852673-50003d80-8c65-11ea-95bf-ddd3d363692a.png)

## contourf

Draw a filled contour plot.

* levels: Integer

```ruby
x = 8 * Numo::DFloat.new(100).rand - 4
y = 8 * Numo::DFloat.new(100).rand - 4
z = Numo::NMath.sin(x) + Numo::NMath.cos(y)

GR.contourf(x, y, z)
```

![contourf](https://user-images.githubusercontent.com/5798442/80852853-eb45e280-8c66-11ea-857b-4abfd5675374.png)

## tricont

Draw a triangular contour plot.

```ruby
x = 8 * Numo::DFloat.new(300).rand - 4
y = 8 * Numo::DFloat.new(300).rand - 4
z = Numo::NMath.sin(x) + Numo::NMath.cos(y)

GR.tricont(x, y, z)
```

![tricont](https://user-images.githubusercontent.com/5798442/80852926-96569c00-8c67-11ea-889d-852b585ceafc.png)

# Surface Plots

## surface

Draw a three-dimensional surface plot.

* accelerate true false

```ruby
x = 8 * Numo::DFloat.new(100).rand - 4
y = 8 * Numo::DFloat.new(100).rand - 4
z = Numo::NMath.sin(x) + Numo::NMath.cos(y)

GR.surface(x, y, z)
```

![surface](https://user-images.githubusercontent.com/5798442/80854132-9dce7300-8c70-11ea-9ae6-3d4a7a0d2f88.png)

## trisurf

Draw a triangular surface plot.

```ruby
x = 8 * Numo::DFloat.new(100).rand - 4
y = 8 * Numo::DFloat.new(100).rand - 4
z = Numo::NMath.sin(x) + Numo::NMath.cos(y)

GR.trisurf(x, y, z)
```

![trisurf](https://user-images.githubusercontent.com/5798442/80854210-264d1380-8c71-11ea-9d9e-7e8182f06c1b.png)

## wireframe

Draw a three-dimensional wireframe plot.

```ruby
x = 8 * Numo::DFloat.new(1000).rand - 4
y = 8 * Numo::DFloat.new(1000).rand - 4
z = Numo::NMath.sin(x) + Numo::NMath.cos(y)

GR.wireframe(x, y, z)
```

![wireframe](https://user-images.githubusercontent.com/5798442/80854250-75934400-8c71-11ea-9278-352c74d97b82.png)

# Volume Rendering

## volume

Draw a the three-dimensional array v, using volume rendering.

* algorithm: 0 1 2

```ruby
z = Numo::DFloat.new(50, 50, 50).rand_norm

GR.volume(z)
```

![volume](https://user-images.githubusercontent.com/5798442/80854306-ffdba800-8c71-11ea-984e-192533d0a2ea.png)

# Heatmaps

## heatmap

Draw a heatmap.

```ruby
x = Numo::DFloat.linspace(-2, 2, 40)
y = Numo::DFloat.linspace(0, Math::PI, 20)
z = Numo::NMath.sin(x).expand_dims(0).transpose + Numo::NMath.cos(y)

GR.heatmap(z)
```

![heatmap](https://user-images.githubusercontent.com/5798442/80854477-a5434b80-8c73-11ea-8a77-8f6f23085781.png)

## polarheatmap

Draw a polar heatmap.

```ruby
angle = Numo::DFloat.linspace(0, 2*Math::PI, 40)
radius = Numo::DFloat.linspace(0, 10, 20)
z = Numo::NMath.sin(angle.expand_dims(0).transpose) * Numo::NMath.cos(radius)

GR.polarheatmap(z)
```

![polarheatmap](https://user-images.githubusercontent.com/5798442/84844773-16a15700-b086-11ea-96bb-662b3e4c451b.png)

## shade

Draw a point- or line-based heatmap.

* xform 0 1 2 3 4 5

```ruby
n = 1_000_000
x = Numo::DFloat.new(n).rand_norm
y = Numo::DFloat.new(n).rand_norm

GR.shade(x, y)
```

![shade](https://user-images.githubusercontent.com/5798442/80854645-c48ea880-8c74-11ea-8364-7351e11b60c7.png)

# Images

## imshow

Draw an image.

```ruby
x = Numo::DFloat.linspace(-1, 1, 20)
y = Numo::DFloat.linspace(0, Math::PI, 30)
z = Numo::NMath.sin(x).expand_dims(0).transpose + Numo::NMath.cos(y)

GR.imshow(z)
```

![imshow](https://user-images.githubusercontent.com/5798442/80857969-2bba5600-8c91-11ea-850c-e682ebf1f843.png)

# Isosurfaces

## isosurface

Draw an isosurface.

```ruby
s = Numo::DFloat.linspace(-0.6, 0.6, 50)
v = 1 - ((s**2 +  (s**2).expand_dims(0).transpose).expand_dims(2) + s.reshape(1, 1, true)**2)**0.5

GR.isosurface(v)
```

![isosurface](https://user-images.githubusercontent.com/5798442/80867161-94bfbf00-8ccd-11ea-9405-9293634ae030.png)