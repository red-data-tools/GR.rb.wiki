## Mutiple line plots

```ruby
x = Numo::DFloat.linspace(0, 10, 1001)
y1 = Numo::NMath.sin(x)
y2 = Numo::NMath.cos(x)
GR.plot([x, y1], [x, y2])
```
![](https://user-images.githubusercontent.com/5798442/84569622-11f94c00-adc3-11ea-9e9e-d1b34fe67d15.png)

```ruby
x = Numo::DFloat.linspace(0, 10, 101)
y1 = Numo::NMath.sin(x)
y2 = Numo::NMath.cos(x)
GR.plot([x, y1, spec: 'o'], [x, y2, spec: 'g+'])
```

![](https://user-images.githubusercontent.com/5798442/84569825-3ace1100-adc4-11ea-92f5-c432af1acb5c.png)

```ruby
GR.plot(
  [x, y1, 'go'], [x, y2, 'r*'],
  title:    "Multiple plot example",
  xlabel:   "x",
  ylabel:   "y",
  ylim:     [-1.2, 1.2],
  labels:   ["sin(x)", "cos(x)"],
  location: 11,
  figsize:  [8,4]
)
```
![](https://user-images.githubusercontent.com/5798442/84570158-8c779b00-adc6-11ea-9a86-71af7f25dc23.png)

### known issue
https://github.com/red-data-tools/GR.rb/issues/27