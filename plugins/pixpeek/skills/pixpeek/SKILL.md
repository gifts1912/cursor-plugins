---
name: pixpeek
description: Read the format, pixel size, file size and EXIF (camera, lens, exposure, date taken, GPS) of a local image file with PixPeek, including PSD, TIFF, AVIF, JPEG XL, camera RAW and HEIC. Use when the user asks how big an image is, what format it really is, or when, where or with what camera a photo was taken.
---

# PixPeek

Call the `image_info` tool with the path of the image. It reads the file header and metadata only, on this computer; nothing is uploaded and pixels are not decoded.

- The answer lists the format, width and height in pixels, the file size, and the EXIF fields that are present.
- Camera RAW files (CR2, NEF, ARW, DNG and others) report no pixel size: their header describes the embedded thumbnail, not the photo. Say so instead of guessing.
- GPS coordinates are personal data. Report them only when the user asked about the location.
- The tool does not show the picture and does not convert it. To look at an image, the user clicks the file in the DeepSeek Harness file list: PixPeek opens it in the right sidebar, with zoom, rotation, EXIF and animation controls.
