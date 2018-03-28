Back: [building](https://github.com/Acry/ncc/wiki/building)

**Attention:** `make install` will install everything to `$(HOME)/.local` Prefix by default.

Fix your PATH and include search dir.

[Why and how?](https://github.com/Acry/ncc/wiki/building_for_homedir)

**REST OF THIS PAGE HAS NO USE YET!!!**


Either 'make install' as root, 

`$ sudo make install`

or:

1.
- `make` and the file _ncc_ should appear in objdir/

2.
- Copy the file _doc/nognu_ to _/usr/include_.

- `$ sudo doc/nognu /usr/include`

- This file is used to fix some madness of libc header files and remove some
GNU extensions which violate the C grammar and can be removed without
problems.

- If you don't want to copy it to _/usr/include_, edit _config.h_ and
recompile.

3.
- With `make nccnav` the file _nccnav_ should also appear in nccnav.

- Copy this file to _/usr/bin_ and make a symbolic link nccnavi -> nccnav if
   you want auto-indent
   
Next: usage