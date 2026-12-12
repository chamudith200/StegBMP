# bmp.h

A lightweight, single-header C library for reading, writing, and generating uncompressed 24-bit BMP image files.

## Features

- Single-header (`#include "bmp.h"`), zero external dependencies beyond the C standard library
- Packed `BMP_FileHeader` and `BMP_InfoHeader` structs matching the on-disk BITMAPINFOHEADER layout
- Automatic 4-byte row padding calculation and zero-initialized padding bytes
- Uncompressed 24-bit BGR pixel reading, writing, solid fill, and horizontal gradient generation
- Explicit caller-owned memory management via `BMP_Free()`

## Usage

Drop `bmp.h` into your project and include it:

```c
#include "bmp.h"

int main(void) {
    /* Create a 256x256 solid blue image (BGR order) */
    uint8_t blue[3] = {255, 0, 0};
    BMP_CreateSolidFill("solid.bmp", 256, 256, blue);

    /* Create a 256x256 horizontal gradient from blue to orange */
    uint8_t c1[3] = {255, 100, 0};
    uint8_t c2[3] = {45, 101, 233};
    BMP_CreateGradientFill("gradient.bmp", 256, 256, c1, c2);

    /* Read an existing BMP and write a copy */
    BMP img;
    if (BMP_ReadFile(&img, "gradient.bmp") == BMP_SUCCESS) {
        BMP_CreateFile(&img, "copy.bmp");
        BMP_Free(&img);
    }

    return 0;
}
```

Compile with any C11 (or C99) compiler:

```bash
gcc -Wall -Wextra -std=c11 main.c -o main
```

Define `#define DBG 1` before `#include "bmp.h"` to enable debug logging.

## API Reference

| Function | Description |
| --- | --- |
| `void BMP_InitHeader(BMP *bmp, int width, int height)` | Initializes headers, row padding, and buffer size for an uncompressed 24-bit BMP. |
| `int BMP_ReadFile(BMP *bmp, const char *fileName)` | Reads an uncompressed 24-bit BMP from disk and allocates `bmp->pixelData`. |
| `int BMP_CreateFile(const BMP *bmp, const char *fileName)` | Writes an initialized `BMP` struct and its pixel buffer to disk. |
| `int BMP_FillSolid(BMP *bmp, const uint8_t color[3])` | Allocates and fills `bmp->pixelData` with a solid BGR color. |
| `int BMP_FillGradient(BMP *bmp, const uint8_t color1[3], const uint8_t color2[3])` | Allocates and fills `bmp->pixelData` with a horizontal BGR gradient. |
| `int BMP_CreateSolidFill(const char *fileName, int height, int width, const uint8_t color[3])` | One-shot helper to generate and save a solid-color BMP. |
| `int BMP_CreateGradientFill(const char *fileName, int height, int width, const uint8_t color1[3], const uint8_t color2[3])` | One-shot helper to generate and save a horizontal-gradient BMP. |
| `void BMP_Free(BMP *bmp)` | Frees `bmp->pixelData` and resets buffer metadata. |

## Memory Ownership

Functions that populate `bmp->pixelData` (`BMP_ReadFile`, `BMP_FillSolid`, `BMP_FillGradient`) allocate the pixel buffer on the heap. Always call `BMP_Free(&bmp)` when finished. The one-shot helpers (`BMP_CreateSolidFill`, `BMP_CreateGradientFill`) manage and free their buffers internally.

## Notes

- Pixel channels are stored in **BGR** order (`{blue, green, red}`), matching the BMP specification.
- Only uncompressed 24-bit BMP files (`BitsPerPixel == 24`, `Compression == 0`) are supported.
# bmp.h

    A lightweight, single-header C library for reading, writing, and generating uncompressed 24-bit BMP image files.

    ## Features

    - Single-header (`#include "bmp.h"`), zero external dependencies beyond the C standard library
    - Packed `BMP_FileHeader` and `BMP_InfoHeader` structs matching the on-disk BITMAPINFOHEADER layout
    - Automatic 4-byte row padding calculation and zero-initialized padding bytes
    - Uncompressed 24-bit BGR pixel reading, writing, solid fill, and horizontal gradient generation
    - Explicit caller-owned memory management via `BMP_Free()`

    ## Usage

    Drop `bmp.h` into your project and include it:

    ```c
    #include "bmp.h"

    int main(void) {
        /* Create a 256x256 solid blue image (BGR order) */
        uint8_t blue[3] = {255, 0, 0};
        BMP_CreateSolidFill("solid.bmp", 256, 256, blue);

        /* Create a 256x256 horizontal gradient from blue to orange */
        uint8_t c1[3] = {255, 100, 0};
        uint8_t c2[3] = {45, 101, 233};
        BMP_CreateGradientFill("gradient.bmp", 256, 256, c1, c2);

        /* Read an existing BMP and write a copy */
        BMP img;
        if (BMP_ReadFile(&img, "gradient.bmp") == BMP_SUCCESS) {
            BMP_CreateFile(&img, "copy.bmp");
            BMP_Free(&img);
        }

        return 0;
    }

  Compile with any C11 (or C99) compiler:

    gcc -Wall -Wextra -std=c11 main.c -o main

  Define #define DBG 1 before #include "bmp.h" to enable debug logging.

  API Reference

   Function                                                                                              │ Description
  ───────────────────────────────────────────────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────
   void BMP_InitHeader(BMP *bmp, int width, int height)                                                  │ Initializes headers, row padding, and buffer size for an uncompressed 24-bit BMP.
   int BMP_ReadFile(BMP *bmp, const char *fileName)                                                      │ Reads an uncompressed 24-bit BMP from disk and allocates bmp->pixelData.
   int BMP_CreateFile(const BMP *bmp, const char *fileName)                                              │ Writes an initialized BMP struct and its pixel buffer to disk.
   int BMP_FillSolid(BMP *bmp, const uint8_t color[3])                                                   │ Allocates and fills bmp->pixelData with a solid BGR color.
   int BMP_FillGradient(BMP *bmp, const uint8_t color1[3], const uint8_t color2[3])                      │ Allocates and fills bmp->pixelData with a horizontal BGR gradient.
   int BMP_CreateSolidFill(const char *fileName, int height, int width, const uint8_t color[3])          │ One-shot helper to generate and save a solid-color BMP.
   int BMP_CreateGradientFill(const char *fileName, int height, int width, const uint8_t color1[3],      │ One-shot helper to generate and save a horizontal-gradient BMP.
   const uint8_t color2[3])                                                                              │
   void BMP_Free(BMP *bmp)                                                                               │ Frees bmp->pixelData and resets buffer metadata.

  Memory Ownership

  Functions that populate bmp->pixelData (BMP_ReadFile, BMP_FillSolid, BMP_FillGradient) allocate the pixel buffer on the heap. Always call BMP_Free(&bmp) when finished. The one-shot
  helpers (BMP_CreateSolidFill, BMP_CreateGradientFill) manage and free their buffers internally.

  Notes

  • Pixel channels are stored in BGR order ({blue, green, red}), matching the BMP specification.
  • Only uncompressed 24-bit BMP files (BitsPerPixel == 24, Compression == 0) are supported.
