# LetsGoHam

Unity WebGL game build.

## GitHub Pages

The current build uses Brotli-compressed `.unityweb` files with Unity's Brotli decompressor bundled in the loader. This lets the browser decompress the files without requiring GitHub Pages to set a `Content-Encoding: br` response header.

To publish the game, enable GitHub Pages in **Settings → Pages**, selecting the `main` branch and `/(root)`.
