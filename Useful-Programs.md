# CHDMan

CHD is a compressed file format. It can be used for various emulators and is quite useful to save on space. You can use CHDMan to convert your bin/cue, bin/gdi, or iso files to chd.

[Download](https://github.com/Jetup13/Retroid-Pocket-2-Plus-FAQ/blob/main/Extra/chdman.zip)

Simply run this command or use the bat file included

> CUE/GDI/ISO to CHD (Standard)
```
for /r %%i in (*.cue, *.gdi, *.iso) do chdman createcd -i "%%i" -o "%%~ni.chd"
```

If for some reason you're getting a performance hit using chd try this instead:

> CUE/GDI to CHD (disabled LZMA)
```
for /r %%i in (*.cue, *.gdi, *.iso) do chdman createcd -i "%%i" -o "%%~ni.chd" -c cdzl,cdfl
```