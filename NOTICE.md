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
