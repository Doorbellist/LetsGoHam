# LetsGoHam

Unity WebGL game build.

## GitHub Pages

The current build uses Brotli-compressed `.br` files. Unity's loader expects the host to send `Content-Encoding: br` for these files, and GitHub Pages doesn't let this repository configure that response header. In Unity 6, set **Compression Format** to **Disabled** in the Web Player Settings before building for GitHub Pages; a decompression-fallback option isn't required.

Replace the build files with the new export, then enable Pages in **Settings → Pages**, selecting the `main` branch and `/(root)`.
