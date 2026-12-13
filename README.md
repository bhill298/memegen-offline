# Meme Generator
A simple meme generator built using the HTML5 Canvas library Fabric.Js. A fork of [Meme-it](https://github.com/Abd3lwahab/Meme-It).

Favicon image art originally from [@StrayRogue](http://twitter.com/strayrogue).

## Fonts
The fonts have been removed from this repo due to potential copyright issues. To see what fonts are expected, see `server/resources/css/fonts.css` and edit that file if needed. Any downloaded files should be placed in `server/resources/fonts`. If the fonts are installed locally on the user's machine, this will also work.

## Additional Features
This fork adds search, scripts for mass downloading images, some quality of life improvements to the image edit interface, and is designed for offline use unlike the original repo. The search is rudimentary and works by searching each word in the search box individually (space-separated) on the image filenames.

## Simple setup (Ubuntu)
Place images in `server/img/memes/` (delete placeholder image first). Scripts are provided to mass download memes (see below), but expect some manual effort to use those.
```
sudo apt install python3-twisted
python3 -m twisted web --listen tcp:8000 --path=./server
```
Alternatively, install with pip:
```
python3 -m pip install Twisted service-identity
```
This will work by default, but the js is written in a way that expects a query
of the image directory to return a list of image files like an ftp server.
Alternatively, you can use a php script to query the images from the server
(`get_images.php`) if you set the server up to handle php files. To enable
this, set `__use_php = true` in `server/resources/js/load-images.js`. You can
test this with e.g. `php -S localhost:8000`.

## Animated images

Choose an animated GIF, WebP or PNG (APNG) from the gallery or upload one. Scrub the timeline to see each frame. By default, edits apply to the whole animation. To change the caption partway through, go to the first frame that needs the new caption and click **Start Changes Here**. The new segment gets its own copy of the text, drawings and images.

### Export quality

The output format starts out the same as the template. Changing the format resets **Quality** to that format's default.

| Format | Low | Balanced | Full |
| --- | --- | --- | --- |
| GIF | ½ scale, 64 colors | ⅔ scale | Full scale (default) |
| WebP | Lossy, quality 70 | Lossy, quality 90 (default) | Lossless |
| APNG | Up to 128 colors | Up to 256 colors (default) | Full color |

GIF scale applies to both width and height. At ½ scale, a 640×480 GIF exports at 320×240. Full-quality WebP and APNG can take longer to encode. Converting to GIF can change transparency, colors and frame timing.

The browser processes animations locally. It scales the output to fit 2048 pixels per side and 2 megapixels before applying the quality setting. If a file won't open, try shortening it or reducing the frame dimensions.

Input limits are 50 MB, 300 frames, 4096 pixels per side, 4 megapixels per frame and 40 million pixels across all frames. Decoded frames and full-size output frames together must fit in 192 MiB.

### Firefox WebP downloads

Firefox can download a generated WebP and then open it in a new tab instead of
showing its usual download prompt. Its WebP-specific file action can override
the general **Always ask you where to save files** preference. To change this,
open **Settings → General → Files and Applications → Applications**, find
**WebP Image**, and select **Always ask** or **Save File**.

## Browser tests

The Playwright tests run in Chromium with a local server. Use Node.js 20 or newer.

```shell
npm install
npx playwright install chromium
npm test
```

Use `npm run test:ui` to run the same tests interactively.

## Downloading images
There are two python scripts provided: `download_memes_api.py` and `download_memes.py` (both require python3). The first one uses imgflip's API (https://imgflip.com/api) to get the top 100 most popular memes on their website and download them. This is fast and straightforward to use. `download_memes.py` downloads every meme on imgflip's website by using a headless browser script. This is slow (10s of minutes), hacky, and requires the additional python dependencies of `selenium` and `webdriver-manager` from pip. Additionally, you need chrome installed. Also note that if you use the latter script with a large enough count (`-n`), a lot of duplicate and low quality images will get downloaded that you will likely want to manually clean up.
