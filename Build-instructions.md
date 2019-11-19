First of all, in most cases you don't _need_ to build the font from scratch. There is always a `ttf`-file ready at [`fonts`](https://github.com/C1710/blobmoji/tree/master/fonts). But if you think you need to build the font, here is a quick instruction (_I know that the original repository includes some instructions but I had a little trouble with them myself_):

1. ~At the moment Python 2.7 is required~ Python 3 is now supported
2. As the image files provided need to be compressed, either [`zopflipng`](https://github.com/google/zopfli) or [`optipng`](optipng.sourceforge.net) is required.<br>
On Fedora both `zopflipng` and `optipng` is available. You can install it with `sudo dnf install zopflipng` (or `optipng`).<br>
On Ubuntu only `optipng` seems to be working (at least I didn't find `zopflipng` when using Ubuntu 16.04 running in Windows 10). You can install it with `sudo apt install optipng`.
3. Another package you'll need is [`cairo`](https://www.cairographics.org/) (and the equivalent header files).  
On Ubuntu you can install it with `sudo apt install libcairo2-dev`
4. You'll need [`fonttools`](https://github.com/fonttools/fonttools) and [`nototools`](https://github.com/googlei18n/nototools). At least on Ubuntu installing `fonttools` with `apt` **didn't** work for me. I recommend installing it with `pip`.
5. When everything is ready, try running `make -j` (inside the root folder of this repository). Note that this has little to no output
6. Once the build process is finished (it might take some minutes to build the font), there should be a file called `NotoColorEmoji.ttf`. This is the font you just created 😁 

If you need to render new svg-files, here's a short one-liner if you use Bash and `cairosvg` (inside the root directory):  
```bash
for s in svg/*.svg; do if [ ! -f png/128/${s:4:-3}png ]; then cairosvg -o png/128/${s:4:-3}png $s; fi; done
```  
**2019 update: At least if you use Ubuntu, you might want to switch to `cairosvg-py3`:** 
```bash
for s in svg/*.svg; do if [ ! -f png/128/${s:4:-3}png ]; then cairosvg-py3 -o png/128/${s:4:-3}png $s; fi; done
```  
**There might be some issues with `Module not found` or `no main()` - Uninstall it using `pip3 uninstall cairosvg` and then reinstall it using `apt`: `sudo apt install python3-cairosvg` (if you already had it installed you might use the `--reinstall` flag)**  
_(to be honest, I mostly wrote it down here for myself...)_