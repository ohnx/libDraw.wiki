#Enable Video mode in BareMetal-OS
Naturally, a graphics library **needs** video to draw things.

Here's a guide on how to enable video mode in Pure64/BareMetal-OS

Go into the Pure64/src directory and edit the file `sysvar.asm`.

Line 11 should read
```
cfg_vesa:               db 0    ; By default VESA is disabled. Set to 1 to enable.
```
Change the value to 1:
```
cfg_vesa:               db 1    ; By default VESA is disabled. Set to 1 to enable.
```
and rebuild Pure64 (run ./build.sh if you're using BareMetal scripts)