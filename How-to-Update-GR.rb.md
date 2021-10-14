## Workflow

The following workflow is written so that you can maintain GR.rb even if you are not getting enough sleep.

1. New version of [sciapp/gr](https://github.com/sciapp/gr) is released.

2. Update packages
    1. Homebrew: Send pull request to [homebrew-core](https://github.com/Homebrew/homebrew-core/issues?q=libgr) to update `libgr` package (optional).
    1. Windows: Update the [MINGW](https://github.com/msys2/MINGW-packages/tree/master/mingw-w64-gr) package (optional).
    1. Linux: Update the [red-data-tools](https://github.com/red-data-tools/packages.red-data-tools.org) packages (optilnal).

3. Review file changes in `sciapp/gr`, `GR.jl`, `python-gr`
    * https://github.com/sciapp/gr/compare/

4. Update `lib/ffi.rb` in GR, GR3, GRM.
    * [gr.h](https://github.com/sciapp/gr/blob/master/lib/gr/gr.h) [[blame](https://github.com/sciapp/gr/blame/master/lib/gr/gr.h)]
    * [gr3.h](https://github.com/sciapp/gr/blob/master/lib/gr3/gr3.h) [[blame](https://github.com/sciapp/gr/blame/master/lib/gr3/gr3.h)]
    * [grm](https://github.com/sciapp/gr/tree/master/lib/grm)

5. Update `gr.rb` and `gr3.rb`.
    * [GR.jl](https://github.com/jheinen/GR.jl)
        * https://github.com/jheinen/GR.jl/compare
    * [GRUtils.jl](https://github.com/heliosdrm/GRUtils.jl)
    * [python-gr](https://github.com/sciapp/python-gr)

6. Add some tests if possible.

7. Leave it for a few days to check if sciapp team does not release a minor update. 

8. Release a new version of the gem.

## Fiddle's implicit type conversion
  * Ruby's `Integer` and `Float` are automatically converted to C types: `int`, `float`, and `double`.
  * You do not need to convert the `String`.
  * Be careful if you want to pass an array or a pointer as an argument. 

## GR.rb's implicit type conversion
  * Arrays are converted to the default type. 
  * If the argument type is not the default type, you must convert it manually. 
  * You can use GRCommonUtils methods such as `int`, `float`, `double`, and `uint` for this purpose.

## GR.rb DSL
  * `inquiry` methods are provided for passing a pointer as an argument. 
  * If you need a "pointer of pointer", you have to handle it yourself.

## CI
  * The CI of Github Actions takes about 20 minutes.
  * If you put [skip ci] in the commit message, you can skip ci.