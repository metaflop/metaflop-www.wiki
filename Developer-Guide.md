## General

Metaflop is a [JavaScript](https://en.wikipedia.org/wiki/JavaScript) powered web interface, a [Sinatra](https://en.wikipedia.org/wiki/Sinatra_(software)) based backend and a unix tool chain that generates the preview and output fonts. The outputs are downloadable as [OpenType](https://en.wikipedia.org/wiki/OpenType) font or a webfont package including [EOT](https://en.wikipedia.org/wiki/Embedded_OpenType),[WOFF](https://en.wikipedia.org/wiki/Web_Open_Font_Format), SVG and [TTF](https://en.wikipedia.org/wiki/TrueType).

## Prerequisites

* ruby >= 1.9.2 ([rbenv](http://rbenv.org/) or [rvm](http://beginrescueend.com/) recommended)
* bundler
  ``$ gem install bundler``
* required rubies
  ``$ bundle``
* texlive
* texlive-metapost
* fontforge
* lcdf-typetools
* [sfnt2woff](http://people.mozilla.com/~jkew/woff/)
* [ttf2eot](https://github.com/metaflop/ttf2eot)
* t1utils
* python
* python libs: fontforge, argparse
* mysql

## Getting started

1. Install the prerequisites above
2. Create a mysql database named *metaflop_development*
3. Copy the file *config/db.yml.sample* to *config/db.yml* and update the mysql username and password
4. `$ rackup`
5. Go to [localhost:9292](http://localhost:9292)

## Deployment

Create a file *.env* with the content

    PARTY_FOUL_OAUTH_TOKEN=<github repo oauth token>

in */path/to/shared* on your server.