The best technique I found so far is a web service [https://www.codecogs.com/latex/eqneditor.php](https://www.codecogs.com/latex/eqneditor.php) where you can enter a LaTex equation on the webpage and get an image and an HTML snippet to embed into your Markdown page like this:

<a href="https://www.codecogs.com/eqnedit.php?latex=E=mc^2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?E=mc^2" title="E=mc^2" /></a>

The snippet contains an `<img src=...>` tag to get the server to return an image, optionally wrapped in an `<a href=...>` tag so that clicking on the image will take you to their equation editor to edit the equation.

**Note:** The result is more reliably if you ask it for the "URL Encoded" output format and use that URL, even if you paste it into the img src tag of the "HTML (Edit)" output format or into the Markdown image link format `![alt_text](image_URL)`.

An example from `docs/metabolism.md`: <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\mathrm{minimize&space;}&space;\,&space;\sum_i&space;\left|&space;1-\frac{C_i}{C_{o,i}}&space;\right|\" target="_blank"><img src="https://latex.codecogs.com/png.latex?%5Clarge%20%5Cmathrm%7Bminimize%20%7D%20%5C%2C%20%5Csum_i%20%5Cleft%7C%201-%5Cfrac%7BC_i%7D%7BC_%7Bo%2Ci%7D%7D%20%5Cright%7C" title="\large \mathrm{minimize } \, \sum_i \left| 1-\frac{C_i}{C_{o,i}} \right|\" /></a>

or without the hyperlink: ![an equation using URL encoding](https://latex.codecogs.com/gif.latex?%5Clarge%20%5Cmathrm%7Bminimize%20%7D%20%5C%2C%20%5Csum_i%20%5Cleft%7C%201-%5Cfrac%7BC_i%7D%7BC_%7Bo%2Ci%7D%7D%20%5Cright%7C)

![mm_equation](https://latex.codecogs.com/gif.latex?%5Clarge%20v_%7Bo%2Cj%7D%20%3D%20k_%7Bcat%7D%20%5Ccdot%20E%20%5Ccdot%20%5Cbigg%20%28%20%5Cfrac%7BC_1%7D%7BC_1%20&plus;%20K_%7Bm%2C1%7D%7D%20%5Cbigg%20%29%20%5Ccdot%20%5Cbigg%20%28%20%5Cfrac%7BC_2%7D%7BC_2%20&plus;%20K_%7Bm%2C2%7D%7D%20%5Cbigg%20%29%20%5Chdots%20%5Cbigg%20%28%20%5Cfrac%7BC_n%7D%7BC_n%20&plus;%20K_%7Bm%2Cn%7D%7D%20%5Cbigg%20%29)

## More techniques discussed

* [on a GitHub Markup Issue](https://github.com/github/markup/issues/897)
* [on Stack Overflow](https://stackoverflow.com/q/1381741/1682419)
* [Survey of Syntax for Math in MarkDown](https://github.com/cben/mathdown/wiki/math-in-markdown)
* There are web services to display GitHub documents in ipython and other formats, but those servers can't fetch the document from a private repo.
* We could write a client-side git commit hook (GitHub doesn't support server-side git hooks) to convert math latex markup into images, but it looks like everyone needing it would have to install a latex-to-pdf renderer and then using imagemagick or something to convert that output to PNG format, or something similar.