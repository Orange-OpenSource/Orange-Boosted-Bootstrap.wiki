To add an example, please follow the steps : 

* Add your \<EXAMPLE> in `site/data/examples.yml`
* Place your files in `site/content/docs/5.2/examples/<EXAMPLE>/`, name the `html` file `index.html`
* Add 2 pictures that fit the final page state: 
  * Take a screenshot that fit both:
    * Ratio: ~ 1.6:1 
    * Resolution: at least 960px width
  * Resize the image ([website](https://www.iloveimg.com/resize-image)):
    * A first time to 960x600, rename it `<EXAMPLE>@2x.png`
    * A second time to 480x300, rename it `<EXAMPLE>.png`
  * Compress the images.
    * Via [ILoveImg](https://iloveimg.com) for all pictures.
    * Via [Oxipng](https://github.com/shssoichiro/oxipng) for `.png`s using `oxipng -omax -Z *.png`.
    * Via [jpegoptim](https://github.com/tjko/jpegoptim) for JPEG files (used upstream).
  * Place these renamed pictures in `site/static/docs/5.2/assets/img/examples/`

That's it :tada: