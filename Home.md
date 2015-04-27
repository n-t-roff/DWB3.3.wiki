# Download, installation and usage

## Download

The source code can be downloaded as a zip archive with the "Download ZIP"
button or with the git command
```bash
git clone https://github.com/n-t-roff/DWB3.3.git
```
A git repository can be kept up-to-date with `git pull`.

## Installation

For the configuration the file dwb.mk can be modified, although reasonable
defaults has been set.
Default installation directory is
```bash
/usr/local/dwb
```
This would require to add `/usr/local/dwb/man/man1` and
`/usr/local/dwb/man/man5` to the systems man path.
Other settings should only be changed if really necessary.  E.g. the variable
```makefile
SYSTEM=BSD4_2
```
must be left unchanged regardless of the OS.

The software is build with
```bash
make -f dwb.mk
```
and installed with
```bash
make -f dwb.mk install
```
After installation locally build data is cleaned up with
```bash
make -f dwb.mk clobber
```
Please note that the included README file is kept unchanged from the original DWB package.
Parts of it's contents may be outdated.

## Note on using nroff for displaying man pages

The default output device of nroff is a TELETYPE Model 37.
If that output is piped to `more`(1) or `less`(1) some control codes can't
be interpreted which results in wrong display of man pages.
For a correct presentation the output should be piped through `col`(1):
```bash
nroff -man <filename> | col -x | less
```

Note that DWB is of limited use for viewing today's manual pages.
mdoc(7) had not been available when DWB 3.3 was released so this macro
package is not included.
Well written manual pages using man(7) usually should work but some
(e.g. generated from other languages) are using special groff(1)
features which are not available in DWB.
On the other hand many DWB manual pages are only formated correctly by
DWB itself since there are some DWB extensions in it's man macros.
groff(1), Heirloom nroff, or mandoc(1) should not be used to view DWB
manual pages.

# Porting status

## Tested operating systems (amd64 architecture)

* OpenBSD 5.7-CURRENT
* NetBSD 7-CURRENT
* FreeBSD 8.4, 9.3, 10.1, and 11-CURRENT
* Linux: Slackware 14.1 and OpenSUSE 13.2

## Tested components

Not all tools and macro packages had been tested yet.
Partly because they are not important anymore or because of lack of input files or just because there had not been time for it yet.
The following list gives an overview.
If there are problems with an tested or untested item please report that to the
[issue list](https://github.com/n-t-roff/DWB3.3/issues).

### Tools

* nroff - typewriter text formatting
* troff - typesetter text formatting
* xpand - expand calls in troff and nroff files<br />
  (AT&T variant of BSD's soelim)
* tbl - prepare tables for nroff or troff
* eqn - format mathematical text for troff
* neqn - format mathematical text for nroff
* grap - pic preprocessor for drawing graphs
* pic - troff preprocessor for drawing pictures
* picasso - a line drawing program
* dpost - troff postprocessor for PostScript printers
* col - filter reverse line-feeds
* diffmk - mark differences between files
* checkdoc - check integrity of input for MM document file
* dwbv - identify DWB version
* tc - troff output interpreter

### Macro packages

* ms - macros for formatting manuscripts
* mm - the MM macro package for formatting documents
* man - macros for formatting UNIX system manual page entries
* mcolor - color and reverse video macro<br />
  (Enables changing between arbitrary colors for foreground and background inside the
   document)
* mpictures - picture inclusion macros
* mps - troff macros for PostScript printers<br />
  (This macro package includes mcolor and mpictures)

## Yet untested components

### Tools

* deroff - strip troff, eqn, and tbl sequences
* mptx - the macro package for formatting a permuted index
* ndx - create a subject-page index for a document
* ptx - make permuted index
* subj - generate a list of subjects from a document
* dpcl - troff postprocessor for PCL-based printers
* dsplit - split troff output into segments
* gc2pic - gc for troff
* hyphen - find hyphenated words
* L1toa - convert Latin-1 to ASCII
* atoL1 - convert ASCII to Latin-1
* atoL1sim - convert ASCII to simulated Latin-1
* Scripts mm(1) and mmt(1) - does someone use them?
* grabit - recover the text representation of PostScript objects
* hardcopy - redirects output from PostScript file operators to paper
* picpack - PostScript picture packing preprocessor
* postbgi - PostScript translator for BGI (Basic Graphical Instructions) files
* postdaisy - PostScript translator for Diablo 630 files
* postdmd - PostScript translator for DMD bitmap files
* postgif - PostScript translator for GIF files
* postio - serial interface for PostScript printers
* postmd - matrix display program for PostScript printers
* postplot - PostScript translator for plot(4) graphics files
* postprint - PostScript translator for text files
* postreverse - reverse the page order in a PostScript file
* posttek - PostScript translator for Tektronix 4014 files
* printfont - font listing program for PostScript printers
* psencoding - check or set the default PostScript font encoding
* trofftable - output a PostScript program that builds a font width table
* dnroff - troff postprocessor for nroff devices

### Macro packages

* mcs - macros for formatting document cover sheets
* msafe - a macro package for a safer troff
* mv - a troff macro package for typesetting viewgraphs and slides
* mview - a troff macro package for typesetting viewgraphs
