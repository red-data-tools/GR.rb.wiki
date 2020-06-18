## Installing a released gem

[Install GR](#gr-installation) first.

Set environment variable GRDIR, if you have not already done.

```sh
export GRDIR="/your/path/to/gr"
```

Add this line to your application's Gemfile:

```sh
gem 'ruby-gr'
```

Or install to your local computer.

```sh
gem install ruby-gr
```

GR3 and GR::Plot require [numo-narray](https://github.com/ruby-numo/numo-narray).


```sh
gem install numo-narray
```

## Installing form source

```
git clone https://github.com/red-data-tools/GR.rb
cd GR.rb
rake build
rake install
```

## GR Installation

### Installing an official release (recommended)

Download the [latest release](https://github.com/sciapp/gr/releases).

Set environment variable GRDIR.

```sh
export GRDIR="your/path/to/gr"
```

* macOS Catalina and macOS Mojave: See the "How to open an app that hasn’t been notarized or is from an unidentified developer" section of [Safely open apps on your Mac](https://support.apple.com/en-us/HT202491) in the Apple documentation.

### Using your package manager

* The third party GR packages for Mac, Linux and Windows are available (for advanced users).
* If you find any problem, please report the issue [here](https://github.com/red-data-tools/GR.rb/issues).

#### Mac - Homebrew

```sh
brew install libgr
```

Set environment variable GRDIR.

```sh
export GRDIR=$(brew --prefix libgr)
```

#### Linux - APT Yum

[packages.red-data-tools.org](https://github.com/red-data-tools/packages.red-data-tools.org) provides `libgr-dev` and `libgr3-dev`.

#### Windows - MSYS2

If you are using Rubyinstaller, pacman will automatically install [mingw-w64-gr](https://packages.msys2.org/base/mingw-w64-gr) when the gem is installed.
