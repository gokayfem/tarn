# Tarn

A 4096 × 2048 mountain landscape rendered in **696 bytes of ARM64 machine code**.

[![A sunlit ridge and its shadow beneath streaked clouds](preview.png)](Tarn.png)

[Full-resolution image](Tarn.png) · [Literal hex](Tarn.hex) · [Raw machine code](Tarn.bin)

The CPU generates a noise table from a fixed seed, traces rays through a mountain range, and shades the rock, snow, sky, and distant haze. The renderer writes one grayscale byte per pixel. It reads no textures or scene files.

## What the 696 bytes include

Codex wrote the renderer as literal instruction bytes, including branch offsets. All scene constants fit inside the 174 four-byte instructions. The size includes the output loop and excludes the memory allocated at runtime.

[Tarn.hex](Tarn.hex) and [Tarn.bin](Tarn.bin) contain the same instructions. [macos.hex](macos.hex) supplies the Mach-O headers and padding needed to run them. The locally signed executable measured 34,640 bytes on the development Mac.

## Run on Apple Silicon macOS

From the repository root, place the machine code at file offset 768 and sign the executable locally. No assembler or compiler is required.

```sh
mkdir -p build
xxd -r macos.hex > build/Tarn
xxd -r -p Tarn.hex | dd of=build/Tarn bs=1 seek=768 conv=notrunc
chmod +x build/Tarn
codesign --force --sign - --identifier Tarn build/Tarn
codesign --verify --strict build/Tarn
./build/Tarn > build/Tarn.gray
```

The renderer uses macOS system calls directly. Redirect output to a regular file because it does not retry partial writes. The render took about 37 seconds on the development Mac.

The output is 8,388,608 bytes of headerless, 8-bit grayscale pixels in row order. To save a PNG with FFmpeg, run

```sh
ffmpeg -f rawvideo -pixel_format gray -video_size 4096x2048 -i build/Tarn.gray -frames:v 1 build/Tarn.png
```

## Verify

The first two commands compare the instruction bytes. The last checks the rendered pixels.

```sh
xxd -r -p Tarn.hex | cmp - Tarn.bin
dd if=build/Tarn bs=1 skip=768 count=696 2>/dev/null | cmp - Tarn.bin
echo 'e0f3641948eb6f1393ac243a6fec27cd3b168c436b3890a2b3e0633115bb1ba8  build/Tarn.gray' | shasum -a 256 -c -
```

## License

Code, documentation, and images are available under the [MIT license](LICENSE).

## Citation

If you use this repository in your work, please cite it using the BibTeX below or the [citation metadata](CITATION.cff). Please also cite any third-party work you use.

Repository maintained by [Gökay Aydoğan](https://www.researchgate.net/profile/Goekay-Aydogan-2) at [fal.ai](https://fal.ai) ([ORCID](https://orcid.org/0000-0002-2343-9433) · [gokay@fal.ai](mailto:gokay@fal.ai)).

<details>
<summary>📚 <i>BibTeX</i></summary>

```bibtex
@misc{aydogan2026tarn,
  author       = {Gökay Aydoğan},
  title        = {{Tarn}},
  year         = {2026},
  howpublished = {\url{https://github.com/gokayfem/tarn}},
  note         = {GitHub repository, fal.ai},
  url          = {https://github.com/gokayfem/tarn}
}
```

</details>
