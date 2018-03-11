Back: [fetch ncc](https://github.com/Acry/ncc/wiki/building/fetch-ncc)

`$ cd ncc`

`$ git checkout remotes/origin/cpp_work`

Targets:
default target is building ncc only.

`$ make -j $(expr $(nproc) + 1)`

If you want to build ncc and the ncurces based viewer named nccnav:

`$ make -j $(expr $(nproc) + 1) all`

or you can just build the targets `ncc` | `nccnav`

`$ make clean` will remove ncc's objectfiles

`$ make distclean`

will rm all built files including the build-directory

Next: [install](https://github.com/Acry/ncc/wiki/install)
