Change working directory to the Trinity codebase distribution and just run make:

```bash
$> make
```

If nothing fails, this will produce the library `libthe_trinity.a`. You can start using Trinity in your applications by linking against that library and adding Trinity's directory in the list of directories to be searched for header files using -I, like so:

```bash
$> clang++ -std=c++1z -I ${TRINITY_BASEDIR} -L ${TRINITY_BASEDIR} -lthe_trinity google_search.cpp
```
This example assumes that environment variable TRINITY_BASEDIR is set to the Trinity codebase directory and that your application is implemented in google_search.cpp


## Dependancies
Trinity makes use of [Daniel Lemire](https://twitter.com/lemire)(and friends)'s excellent [FastPFOR library](https://github.com/lemire/FastPFor); its used in the Lucene Codec implementation.

