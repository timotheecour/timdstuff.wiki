feedback on https://seb.wilzba.ch/b/2018/02/the-expressive-c17-coding-challenge-in-d/

* `enforce(colIndex >= 0, "Invalid column. Valid columns: %(%s, %)".format(lines.front));`
how about using the simplest form in the the solution? (simpler is better in the main solution IMO)
`enforce(colIndex >= 0, "Invalid column. Valid columns: %s".format(lines.front));`
(u could add `%(%s, %)` in discussion)

* `os.writefln("%-(%s,%)", lines.front);`
how about the simpler:
`os.writeln(lines.front.join(","));`
(you could add the other way in discussion)

* D scripts can be used as if they would be script files:
./main.d input.csv city London output.csv

=> in this discussion, you could show more common alternative ways, using: `dmd -run main.d input.csv city London output.csv` and `dmd main.d && ./main input.csv city London output.csv`

* which needs to inherit from Throwable (the root of all exceptions),
that's a bit inaccurate use of terminology, root of throwables is Throwable, which is common root for `Error` and `Exception`

* will look up a function in the current namespace
namespace sounds like C++; `scope` ? `module` ?

* as th Expressive C++17 Coding Challenge h
s/th/the/
(did you use smthg like `aspell` to spell check?)

* but it’s very similar to printf, although it does provide a few goodies like the special syntax for arrays %(%s, %).

I would say the main difference is it's typesafe (you haven't mentioned that), since %s works with all types

* How would such an error message look like?
`??:? _Dmain [0x7a34b17f]`

it's unfortunate that it doesn't show line numbers; ur other msg `It would just throw a nice Error:` does contain them; any way to use the compiler options that give line numbers for this printout?



* partial!(reverseArgs!joiner, "_"),
=> ","


* foreach (line; lines.parallel)
 => does that help with benchmark addressed in this blog? if so, maybe add the new performance numbers?

* to do use a GC
=> to use a GC

* RAII is supported (e.g. File you saw earlier is reference-counted and automatically deallocates its buffer and close the file once all references are dead)
not sure we want to conflate RAII and reference counting; RAII can be done without reference counting

* don’t have a built-in CSV library, it felt like cheating:
I find the code using `std.csv` actually less readable than main example so `cheating` seems inappropriate; also it's not a fair comparison since your std.csv based example (un-necessarily) uses `readText` (std.csv allows lazy range-based API IIRC); 
* wondering if it could be made a bit more readable without `pipe` and with a bit more statements than 1 giant statement.

* Language  LoC Words Characters  Time
IMO, best metric is number of tokens (which dscanner can get): invariant to size of variable names
(not sure how to get with C++ or rust but u could leave entries as blank for these languages)

* std.getopt sample code
maybe use defaultGetoptFormatter, enforce, and void main(...) ?

* GDC (uses the GCC backend) - similar points as LDC
=> (caveat: uses slightly out of date frontend) (in case users use GDC and expect to see all new dmd goodies)

* There’s also an excellent performance benchmark from Jon Degenhardt (member of eBay’s data science team) on how eBay’s tsv-utils 
=> both links point to same url https://github.com/eBay/tsv-utils-dlang/blob/master/docs/Performance.md

* D code can be as fast as C++ and often is even faster 
=> nothing in this paragraph explains why it could be faster ; maybe point to article that could support that or pointing to features like @pure, immutable, SIMD vectorization ; what else?
also pointing to @ilya's work on mir: http://blog.mir.dlang.io/glas/benchmark/openblas/2016/09/23/glas-gemm-benchmark.html

* Apart from the typical -O3 and -release flags, the performance-savvy can use -boundscheck=off
=> Apart from LDC's typical... (-O3 not in `dmd`)
however: doesn't `-release` imply -boundscheck=off ?
`-release   - Disables asserts, invariants, contracts and boundscheck `

shouldn't you add `-inline`? (and did u add that flag when getting benchmarks for D?)

* would be nice if benchmark would be more transparent, eg how about:
for benchmarks, these command lines were used:
```
rdmd --eval=... # generate test data
ldc2 -inline -release -O3 ...
# for rust: 
`wget https://gist.githubusercontent.com/steveklabnik/ad0a33acc82e21ca3f763e4278ad31a5/raw/7f59dbf7a4a9d7c0a80ffca16427a5641c9f5905/main.rs -O rust.rs`
time ./main ...
...
rustc -C opt-level=3 rust.rs
# for C++: ...
```

* shoot yourself in the feet 
foot

* 
unittest {
  assert(1 == 2);
}
=> maybe make it a passing unittest (eg: assert(1+1==2);)

* to emit unittest block
blocks

* go ahead and test your line with you this
test your line with this

* because there part of the testsuite
they're

* don’t forget that the full language specification is readable in one evening.
=> compared to C++ specification (https://www.iso.org/standard/68564.html) and its 1605 pages

* It’s possible to do three easy tweaks to make I/O faster in D:

=> maybe add corresponding speedup in your table?

* curious whether `MmFile` can be used for output file (not just input file) as well to make it faster?

* maybe add to https://dlang.org/blog/ ?

* FYI on this updated 17 LOC rust example:
 https://www.reddit.com/r/programming/comments/7xih66/the_expressive_c17_coding_challenge_in_d/du8wdwo/ 