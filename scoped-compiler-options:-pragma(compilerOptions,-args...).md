(originally proposed in https://github.com/dlang/dmd/pull/7882#issuecomment-365218499)

## motivation
Oftentimes you want to apply compiler options only on a given scope, eg:

* optimize a hotspot with aggressive optimizations (eg including -noboundscheck) without affecting rest of code which may keep all safety nets in place

* apply debugging option `-debug` to only a scope (eg function, group of functions or a block etc) that you're interested in debugging because -debug has lots of [side effects](https://github.com/dlang/dmd/pull/7882#issuecomment-365491093) (eg bloat, runtime, verbosity)

Here's how nim does that:

https://nim-lang.org/docs/manual.html#pragmas-push-and-pop-pragmas
```nim
#here's an example with a particular compile option (`checks:off`) being locally applied
{.push checks: off.}
# compile this section without runtime checks as it is speed critical
# ... some code ...
{.pop.} # restore old settings
```

## proposed syntax
in D could look something like this, taking advantage of scoping rules of pragmas (3 types: single decl, all following decls, or inside {})
```d
pragma(compilerOptions, "-debug"){
  // compile this section with `-debug`
  // ... some code ...
}
// old settings restored
```

## examples of useful compilerOptions flags
arguments inside could be diverse, eg:
`-noboundscheck -O -inline -debug -vtls -vgc`
etc, sky is the limit (wherever it makes sense, not all options might make sense, eg `-vcolumns`)

## other use case: dependency based compiler flags
This also enables other interesting use cases, such as writing scripts without having to worry about using the right compiler flags

```
dmd -i -version=with_pyd main.d # linker / import flags (locally) added
dmd -i main.d # no linker / import flags added
```

```d
module python_wrapper;
version(with_pyd){
  // great for quick debugging; could be disallowed in production
  pragma(compilerOptions, "-Ipyd/import -Lpyd/lib -L-lpython"): 
  // now we can use pyd without worrying 
  import pyd;
}
else{
  // alternative implementation or even  `static assert(0);`
}
```

## syntax discussion
Exact syntax is a separate topic ; eg one might want to use abstracted options if we want to work with multiple compilers, but strings are good because they're simple to generate at CT using library functions that could depend on version(ldc) or platform for eg.