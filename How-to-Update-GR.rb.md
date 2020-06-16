## Workflow

1. New version of sciapp/gr is released.

2. Update packages
    1. Homebrew: Send pull request to homebrew-core to update `libgr` package (optional).
    1. Linux: Update the red-data-tools packages (optilnal).
    1. Windows: Update the MSYS2 package (optional).

3. Review file changes in `sciapp/gr`, `GR.jl`, `python-gr`

4. Update `lib/ffi.rb` in GR, GR3, GRM.

5. Update `gr.rb` and `gr3.rb`.

* Implicit type conversion - Fiddle's rule
  * Ruby's `Integer` and `Float` are automatically converted to C types: `int`, `float`, and `double`.
  * You do not need to convert the `String`.
  * Be careful if you want to pass an array or a pointer as an argument. 

* Implicit type conversion - GR.rb's rule
  * Arrays are converted to the default type. 
  * If the argument type is not the default type, you must convert it manually. 
  * You can use GRCommonUtils methods such as `int`, `float`, `double`, and `uint` for this purpose.

* GR.rb DSL
  * `inquiry` methods are provided for passing a pointer as an argument. 
  * If you need a "pointer of pointer", you have to handle it yourself.

6. Add some tests if possible.

7. Leave it for a few days to check if sciapp team does not release a minor update. 

8. Release a new version of gem.