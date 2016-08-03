[LaTeX](https://www.latex-project.org), [TeX](https://en.wikipedia.org/wiki/TeX) and [METAFONT](https://en.wikipedia.org/wiki/Metafont) are not preinstalled on Mac OS X. This is a guide for designers how to install and work with METAFONT on Mac OS X:

## Install MacTeX
The main LaTeX distribution for Mac OS X is MacTeX. This package contains the LaTeX distribution, several editors (including TeXShop we need later on) and other useful stuff. Head over to [MacTeX](http://www.tug.org/mactex/index.html) from the [TeX Users Group](http://www.tug.org). If you follow the [link](http://www.tug.org/mactex/mactex-download.html) you can immediately download it. Note that the package is about 2 GB and thus may take a while to be downloaded (depending on your internet connection).

Once you’ve downloaded the distribution, install it by double-clicking the `.dmg` file. The rest is just the same installation procedure as any other Mac software.

Now, open your _Applications_ folder and search for a folder called _TeX_. It contains everything you need. [TeXShop](https://en.wikipedia.org/wiki/TeXShop) and [TeXworks](https://www.tug.org/texworks/) are both open source LaTeX editors, released under the [GPL](http://www.gnu.org/licenses/gpl-3.0.en.html). You can start right away working with them.
(1)

## Install the command line developer tool (cc)
Part of OS X is its powerful command-line interface, where we can make use of a number of tools for configuring and customizing the system, and run programs as METAFONT and scripts.
While OS X ships with a number of common commands, by default Apple does not include those that are used for checking out, compiling, and otherwise managing code for developing applications.
There are three ways you can get them on your Mac: 
* install Apple's XCode developer suite, which is available via the [Mac App Store](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12) for free
* get it over the [Apple developer website](https://developer.apple.com/xcode/)
* open the Terminal _(HD > Programs > Utilities > Terminal)_, type `make` or any desired common developer command, and press Enter, and then when prompted you can install the developer tools
￼

When installed, the developer tools will be placed in the _Macintosh HD > Library > Developer_ directory, which you can peruse to see what exactly has been installed. To uninstall these tools, simply remove the _Developer_ folder from the _Macintosh HD > Library_ directory.
(2)

## Install XQuartz/X11
The XQuartz project is an open-source implementation of the X Window System that runs on OS X. [Download](https://www.xquartz.org/) the package, install and restart your computer to make X11 your default server.

## Get started with METAFONT
Open the Terminal _(HD > Programs > Utilities > Terminal)_, type `mf` and press Enter. The terminal should return: 

`This is METAFONT, Version 2.7182818 (TeX Live 2016)` 

`**`

That is the confirmation that METAFONT runs on your system. METAFONT displays a `**` prompt, which is METAFONT’s way of asking you for an input file name. METAFONT source files are suffixed _.mf_ and if you don't have MF files ready you can force quit the routine by pressing `control-D`.

While creating fonts, it is useful to enlarge the character shapes enough to be able to make out small details. This blowing-up process is called proofing. METAFONT works together with _GFtoDVI_, another program created as part of the TeX project, to do this. The only thing is that current versions of MacTeX don’t include the _gray.tfm_ file anymore that you will need for METAFONTs proofing mode. To generate this file, type `mktextfm gray` and press Enter. Done.

1. download one of our [Metaflop fonts](https://github.com/metaflop/metaflop-www/tree/master/mf) or get a METAFONT from the [CTAN archive](https://www.ctan.org/tex-archive/fonts)
2. open the Terminal (HD > Programs > Utilities > Terminal)
3. go to your local MF file folder `cd /local path`
4. enter a METAFONT source file name, e.g. _font.mf_ and execute it with `mf font`
5. METAFONT generates a bitmap output called  _font.2602gf_ and a _font.log_ file. The _gf (generic font)_ file is suffixed _.*gf_ respectively, where, in a typical unix installation, the _*_ stands for the font resolution.
6. `gftodvi font` generates a bitmap needed for large-scale proofs called _font.dvi_
7. open _font.dvi_ in TeXShop, that will generate and display _font.pdf_


## METAFONT proofing for TeXShop
1. go to our [Metaflop miscellaneous](https://github.com/metaflop/metaflop-misc) site, download and save [MFproof.engine](https://github.com/metaflop/metaflop-misc/blob/master/MFproof.engine)
2. open the Terminal (HD > Programs > Utilities > Terminal)
3. copy the file to your local TeXShop folder `cp /local path/MFproof.engine ~/Library/TeXShop/Engines`
4. go to the local TeXShop engines folder `cd ~/Library/TeXShop/Engines`
5. change the file permission `chmod ugo+rwx "MFproof.engine"`
6. open TeXShop
7. open a METAFONT source file name, e.g. _font.mf_ in TeXShop
8. choose „MFproof“ from the pulldown menu beside the Typeset button on any document window
9. press Typeset 

- - -
(1) Installing LaTeX on Mac OS X, http://www.howtotex.com/howto/installing-latex-on-mac-os-x/  
(2) Install command line developer tools in OS X, Topher Kessler, http://www.cnet.com/how-to/install-command-line-developer-tools-in-os-x/