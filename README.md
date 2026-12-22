# Image Toolkit

A lightweight, browser-based image utility for compressing, converting, and resizing images without uploading them to a server.

**Live demo:** https://amannishad20.github.io/image-toolkit/

## Features

- **Compress**: Adjust quality or target an approximate file size. Supports JPEG and WebP.
- **Convert**: Change images to PNG, JPEG, or WebP, with AVIF support when the browser can encode it.
- **Resize**: Use preset dimensions or enter custom width and height values. Images can be center-cropped or stretched to fit.
- **Live preview**: Compare the original and edited image with a draggable split view.
- **File details**: View original dimensions and file size before downloading.
- **Privacy-friendly**: Processing happens locally in the browser. Metadata such as EXIF/GPS data is removed from downloads.
- **Multiple input methods**: Choose a file, drag and drop an image, or paste from the clipboard.
- **Responsive theme**: Automatically follows the system light/dark preference, with a manual theme toggle.

## Running locally

No build step or dependencies are required.

1. Clone the repository:
   ```bash
   git clone https://github.com/AmanNishad20/image-toolkit.git
   cd image-toolkit
   ```

2. Start a local server:
   ```bash
   python3 -m http.server 8000
   ```

3. Open http://localhost:8000 in a browser.

You can also open `index.html` directly, though a local server is recommended for browser compatibility.

## Browser support

Image Toolkit uses the browser's `Canvas` and `File API`. Supported formats and quality controls depend on the browser and image format. PNG is lossless, while JPEG and WebP provide the quality and compression controls.

## Tech stack

- HTML
- CSS
- Vanilla JavaScript

## License

This project is available under the [MIT License](LICENSE).
