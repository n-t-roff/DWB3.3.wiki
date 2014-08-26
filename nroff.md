### Note on using nroff for displaying man pages
The default output device of nroff is a TELETYPE Model 37.
If that output is piped to `more`(1) or `less`(1) some control codes can't
be interpreted which results in wrong display of man pages.
Better results can be achieved with e.g. nroff option `-Ttn300`.
