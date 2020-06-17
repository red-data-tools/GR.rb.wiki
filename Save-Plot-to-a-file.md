## Save Plot object to a image file

If you are using `GR::Plot`, call `savefig` method. 

```ruby
require 'gr/plot'

x = [1, 2, 3, 4, 5]
y = [1, 8, 27, 64, 125]

GR.plot(x, y)
```

You can specify the format by file name or extension.
`png` `ps` `gif` `bmp` `jpg` `tiff` `pdf` `svg`

```ruby
GR.savefig('image.png')
```

You can add keyword values.

```ruby
GR.savefig('image.png', title: 'PNG')
```

## Native GR

If you are working with low-level API, use `beginprint` and `endprint`.

```ruby
GR.beginprint("image.png")
# plot something nice...
GR.endprint
```

Note: Note: The format of images and videos that can be output by GR.rb depends on the library you build. 

## Save a video file

Use `beginprint` and `endprint`. 

```ruby
require 'gr/plot'

x = []; y = []; z = []

GR.beginprint("video.gif")
              
500.times do |i|
  z <<  i / 100.0
  x <<  i**2 * Math.sin(i * Math::PI / 10.0) / 100.0
  y <<  i**2 * Math.cos(i * Math::PI / 10.0) / 100.0

  GR.plot3(x, y, z, 'p', title: "i = #{i}")
  GR.updatews
  sleep 0.005
end

GR.endprint
```

![video](https://i.imgur.com/NXnh7BY.gif)

