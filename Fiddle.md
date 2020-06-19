GR.rb uses Fiddle, not Ruby-FFI.

## Fiddle

Fiddle is a simple libffi wrapper library. It is one of the Ruby Standard Library. So users do not need to install a new gem.

* https://github.com/ruby/fiddle

Compared to [Ruby-ffi](https://github.com/ffi/ffi), Fiddle has very limited features. 

## Fiddley

Fiddley is a compatible layer for Fiddle and Ruby-FFI. 

* https://github.com/unak/fiddley

GR.rb includes some of Fiddley's code.

NOTE: The original Fiddley was licensed under the BSD-2-Clause license. That means this part of GR.rb is licensed under the BSD-2-Clause license. All other parts of GR.rb are licensed under the MIT license. Please be careful when redistributing GR.rb with modified code.