## I'm new to Ruby. How do I develop it?

![Ruby](https://www.ruby-lang.org/images/header-ruby-logo.png)

No problem. Now you are going to learn how to develop a ruby gem.

First, clone the GR.rb repository. 

```sh
git clone https://github.com/red-data-tools/GR.rb
cd GR.rb

git remote set-url origin https://github.com/kojix2/GR.rb # s/kojix2/your_name/
git remote set-url upstream https://github.com/red-data-tools/GR.rb
```

Then, install dependencies with [bundler](https://bundler.io). 

```sh
bundle install
```

Let's write some codes.

```sh
vi lib/gr/plot.rb
```

You can check your changes in REPL by calling irb/pry with bundler.
IRB is a ruby's standard REPL. pry is a more powerful one. 

```sh
bundle exec irb -r gr/plot
# or bundle exec pry -r gr/plot
```

All right?
Testing is easy. 

```sh
bundle exec rake test
```

Looks good?
Please send us your pull requests!

```sh
git checkout -b kojix2-patch # s/kojix2/your_name/
git add .
git commit -m "Improve hotdog plot"
git push origin kojix2-patch # s/kojix2/your_name/
```

You can install from the source code if you would like to.

```sh
bundle exec rake install
# rake install
```