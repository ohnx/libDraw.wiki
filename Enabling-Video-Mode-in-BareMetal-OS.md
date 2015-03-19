#Enable Video mode in BareMetal-OS
Enabling video in BareMetal-OS is actually something in the bootloader, Pure64.
Go into the Pure64/src directory and edit the file `sysvar.asm`
Line 11 should read
```
cfg_vesa:               db 0    ; By default VESA is disabled. Set to 1 to enable.
```
Change the value to 1:
```
cfg_vesa:               db 1    ; By default VESA is disabled. Set to 1 to enable.
```
and rebuild Pure64 (run ./build.sh if you're using BareMetal scripts)