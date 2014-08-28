### Note on using nroff for displaying man pages
The default output device of nroff is a TELETYPE Model 37.
If that output is piped to `more`(1) or `less`(1) some control codes can't
be interpreted which results in wrong display of man pages.
For a correct presentation the output should be piped through `col`(1):

```bash
nroff -man <filename> | col | less
```
A further possibility would be to change the output device.
E.g. option `-Ttn300` also produces reasonable results.
