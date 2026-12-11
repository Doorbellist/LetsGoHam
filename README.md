# LetsGoHam

Unity WebGL game build.

## GitHub Pages

The current build uses Brotli-compressed `.br` files. GitHub Pages does not let this repository configure the `Content-Encoding: br` response header Unity expects, so this build needs to be re-exported from Unity with **Decompression Fallback** enabled before the Pages site can run reliably.

After replacing the build files with that export, enable Pages in **Settings → Pages**, selecting the `main` branch and `/(root)`.
