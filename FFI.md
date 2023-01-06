## How to enable FFI?

In your `novika` command, put `ffi` as one of the runnables like so: `novika ffi examples/sdl.nk` or `novika ffi repl`.

## What types are available?

* `u8` for `uint8_t` or `char` (in the numeric sense). Represented by decimal in Novika.
* `u16` for `uint16_t`. Represented by decimal in Novika.
* `u32` for `uint32_t` or `unsigned int`. Represented by decimal in Novika.
* `u64` for `uint64_t` or `unsigned long`. Represented by decimal in Novika.
* `i8` for `int8_t`. Represented by decimal in Novika.
* `i16` for `int16_t`. Represented by decimal in Novika.
* `i32` for `int`. Represented by decimal in Novika.
* `i64` for `int64_t` or `long int`. Represented by decimal in Novika.
* `f32` for `float`. Represented by decimal in Novika.
* `f64` for `double`. Represented by decimal in Novika.
* `char` for `char`, but represented as a single-character quote in Novika
* `cstr` for `char*`, interpreted a null-termined C string. Represented by quote in Novika.
* `pointer` for `u64` pointer. Represented by decimal in Novika.
* `nothing` for `void`, can only be used as a function's return type
* `&<name>` is a struct reference (equivalent to `struct <name>*`) where *name* is the name of an entry holding a struct layout form (lookup-able in the caller block). Values of this type are represented by the corresponding *struct view form* -- a struct reference view form.
* `~<name>` is an inline struct (equivalent to `struct <name>`). Values of this type are represented by the corresponding *struct view form* -- an inline struct view form.
* `?<name>` is an inline union (equivalent to `union <name>`). Values of this type are represented by the corresponding *struct view form* -- a union view form.

## How to make my library visible to Novika?

To make your `.so` library visible to Novika on Linux:

1. Put it in global (at user's home) or local (in current folder) `env/` or `.novika/`, or
2. Put it in your distro's usual lookup path, e.g. `/usr/lib`. Novika should be able to pick it up, or
3. Provide it as a runnable: `novika ffi ... /path/to/shared/library.so ...`

On Windows, there are no default lookup paths. (1.) and (3.) still apply. The extension must be `.dll`.

On MacOS, I just don't know, but (1.) and (3.) should apply too. The extension must be `.dylib`.

## How to get a library handle inside Novika?

```novika
'<id-of-your-library>' ffi:getLibrary @: <some-name>
```


*Library identifier* is crafted by removing the `lib` prefix (if any), and removing the extension. **The identifier is case-sensitive**.

```novika
'SDL2' ffi:getLibrary @: _sdl "Will look for libSDL2.so/dll/dylib and SDL2.so/dll/dylib"
'crypto' ffi:getLibrary @: _crypto "Will look for libcrypto.so/dll/dylib and crypto.so/dll/dylib"
```

## How to declare a function?

```
'<id-of-your-library>' ffi:getLibrary @: <some-name>

[
  [ <name-of-function> <0+ argument types> -- <return type> ]
  [ <name-of-function> <0+ argument types> -- <return type> ]
  [ [ <name-of-function> <alias-in-novika> ] <0+ argument types> -- <return type> ]
  [ <name-of-variadic-function> <0+ argument types> [ <1+ allowed vararg types> ] -- <return type> ]
] <some-name>
```

Real-world example:

```novika
'sdl' ffi:getLibrary @: _sdl

[
  [ [ SDL_Init sdl:init ] u32 -- i32 ]
  [ [ SDL_GetError sdl:error ] -- cstr ]
  [ [ SDL_CreateWindow sdl:createWindow ] cstr i32 i32 i32 i32 u32 -- pointer ]
  [ [ SDL_CreateRenderer sdl:createRenderer ] pointer i32 u32 -- pointer ]
  [ [ SDL_RenderClear sdl:renderClear ] pointer -- i32 ]
  [ [ SDL_SetRenderDrawColor sdl:setRenderDrawColor ] pointer u8 u8 u8 u8 -- i32 ]
  [ [ SDL_RenderFillRect sdl:fillRect ] pointer &sdl:rect -- i32 ]
  [ [ SDL_RenderPresent sdl:renderPresent ] pointer -- nothing ]
  [ [ SDL_PollEvent sdl:pollEvent ] pointer -- i32 ]
  [ [ SDL_WaitEvent sdl:waitEvent ] pointer -- i32 ]
  [ [ SDL_Quit sdl:quit ] -- nothing ]
] _sdl
```

## How to declare a struct layout?

```novika
[
  <field name> <field type>
  <field name> <field type>
  <...>
] ffi:createLayout $: <some-name>
```

Self-references and forward references are allowed:

```novika
[
  self-referencing-field     &a "!!! But not ~a or ?a"
  forward-referencing-field  &b "Could also be ~b or ?b"
] ffi:createLayout $: a

[
  above-referencing-field  &a
] ffi:createLayout $: b
```

Real-world example:

```novika
[
  flags u32
  format &sdl:pixelFormat
  w i32
  h i32
  pitch i32
  pixels pointer
  userdata pointer
  locked i32
  list_blitmap pointer
  "Note how we use `pointer` instead of struct type here. We can do
   that when we don't want to define the layout for struct."
  clip_rect pointer
  map pointer
  refcount i32
] ffi:createLayout $: sdl:surface
```

## How to allocate/build/cast to a struct?
TODO

## How to allocate/build/cast to a union?
TODO

## How to set/get/update field in an existing struct/union?
TODO

## What is `ffi:hole`?
TODO

## What are `ffi:box` and `ffi:unbox`?
TODO

## Difference between `ffi:hole` and `ffi:box`
TODO

## Why is serializing FFI forms impossible?
TODO