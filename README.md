# Luma's pages

The support page and the privacy policy of Luma, the live captions and translation app for iPhone, iPad and Mac, in English and Japanese. Published with GitHub Pages from the root of `main`.

Plain HTML and one stylesheet: no build step, no scripts, no analytics, no cookies, nothing fetched from another site. The addresses of the pages are in the app and in its App Store record, so a page keeps its path.

To look at the pages before publishing, serve the folder under the path it is published at:

```sh
mkdir -p /tmp/luma-pages && ln -sfn "$PWD" /tmp/luma-pages/luma-captions
python3 -m http.server 8000 --directory /tmp/luma-pages
# http://localhost:8000/luma-captions/
```
