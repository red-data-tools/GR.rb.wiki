## Save Plot to a image file

If you are using `GR::Plot`, call `savefig` method. 

```ruby
require 'gr/plot'

x = [1, 2, 3, 4, 5]
y = [1, 8, 27, 64, 125]

GR.plot(x, y)
```

```ruby
GR.savefig('image.pdf')
GR.savefig('image.ps')
GR.savefig('image.gif')
GR.savefig('image.bmp')
GR.savefig('image.jpg')
GR.savefig('image.png')
GR.savefig('image.tiff')
GR.savefig('image.svg')
```

You can add keyword values.

```ruby
GR.savefig('image.pdf', title: 'PDF')
GR.savefig('image.ps', title: 'PS')
GR.savefig('image.gif', title: 'GIF')
GR.savefig('image.bmp', title: 'BMP')
GR.savefig('image.jpg', title: 'JPG')
GR.savefig('image.png', title: 'PNG')
GR.savefig('image.tiff', title: 'TIFF')
GR.savefig('image.svg', title: 'SVG')
```

## Save Plot to a video file

`beginprint` `endprint`

```ruby

```