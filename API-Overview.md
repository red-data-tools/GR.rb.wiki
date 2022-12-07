There are two different approaches to plotting with GR.rb. One way is to call Matlab-like APIs. The other is to call GR/GR3 native functions. We are planning to prepare a more object-oriented interface based on GRUtils.jl in the future.

### GR::Plot - A simple, matlab-style API. 

```ruby
require 'gr/plot'
GR.plot(x, y)
```

List of available functions.

[`plot`](../Plotting-functions#plot)
[`step`](../wiki/Plotting-functions#step)
[`plot3`](../wiki/Plotting-functions#plot3)
[`polar`](../wiki/Plotting-functions#polar)
[`scatter`](../wiki/Plotting-functions#scatter)
[`scatter3`](../wiki/Plotting-functions#scatter3)
[`stem`](../wiki/Plotting-functions#stem)
[`barplot`](../wiki/Plotting-functions#barplot)
[`histogram`](../wiki/Plotting-functions#histogram)
[`polarhistogram`](../wiki/Plotting-functions#polarhistogram)
[`hexbin`](../wiki/Plotting-functions#hexbin)
[`contour`](../wiki/Plotting-functions#contour)
[`contourf`](../wiki/Plotting-functions#contourf)
[`tricont`](../wiki/Plotting-functions#tricont)
[`surface`](../wiki/Plotting-functions#surface)
[`trisurf`](../wiki/Plotting-functions#trisurf)
[`wireframe`](../wiki/Plotting-functions#wireframe)
[`volume`](../wiki/Plotting-functions#volume)
[`heatmap`](../wiki/Plotting-functions#heatmap)
[`polarheatmap`](../wiki/Plotting-functions#polarheatmap)
[`shade`](../wiki/Plotting-functions#shade)
[`imshow`](../wiki/Plotting-functions#imshow)
[`isosurface`](../wiki/Plotting-functions#isosurface)

Note: When you do `require 'gr/plot'`, Matlab-style methods are added to the GR module. And some native functions of GR modules will be overwritten by these methods. Keep in mind that these changes is not available in the yard document at the moment.

### GR - A module for calling native GR functions.

2-D Plots and common 3-D Plots.

```ruby
require 'gr'

# For example
GR.setviewport(0.1, 0.9, 0.1, 0.9)
GR.setwindow(0.0, 20.0, 0.0, 20.0)
```

Note: The GR module does not depend on numo-narray. So even if you cannot compile native extensions for some reason, you can still use GR module. In that case, edit the gemspec and remove the numo-narray from the dependency.

### GR3 - A module for calling native GR3 functions.

Complex 3D scenes.

```ruby
require 'gr3'

# For example
GR3.cameralookat(-3, 2, -2, 0, 0, 0, 0, 0, -1)
```

### GRM

under development.