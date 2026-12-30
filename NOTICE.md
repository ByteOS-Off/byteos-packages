# ByteOS packages

Package index for ByteOS and the packaged TinyCC build.

## TinyCC (tcc.pbag)

TinyCC is licensed under the GNU Lesser General Public License v2.1.
The full license text is in COPYING.

Corresponding source, including the ByteOS port changes
(byteos/ freestanding libc layer, config.h, .byte output mode),
is published at:

    https://github.com/ByteOS-Off/tinycc

Modifications made for ByteOS:
- new byteos/ freestanding libc and syscall layer
- config.h for the ByteOS build
- --byte output (PBYTE v2) and --elf switch in tcc.c
- CONFIG_TCC_SEMLOCK/BACKTRACE/BCHECK/PIC disabled for ByteOS

## media-samples (media-samples.pbag)

The package installs media files into the current user's Music and Images
folders.

- `music/beethoven-symphony-iv.wav`: excerpt (first 4 seconds) of
  "Beethoven Symphony IV canonic passage.wav" by Ludwig van Beethoven,
  public domain, from Wikimedia Commons:
  https://commons.wikimedia.org/wiki/File:Beethoven_Symphony_IV_canonic_passage.wav
  Converted to 8-bit unsigned mono PCM WAV at 8000 Hz for ByteOS media playback.
- `images/demo.png`, `images/demo.jpg`, `images/demo.webp`, `images/demo.svg`:
  ByteOS sample images covering all image formats supported by media.plib.
