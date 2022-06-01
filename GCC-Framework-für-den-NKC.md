1. Download SysGCC (+ NKC Libs) von: https://www.dropbox.com/s/kyiu6gsimt5o8tr/SysGCC.zip?dl=0
2. zip file nach C:\SysGCC extrahieren

Damit es problemlos läuft brauchst man entweder Cygwin (https://cygwin.com/install.html) oder MSYS2 (https://www.msys2.org/wiki/MSYS2-installation/) oder (wie ich) die Linux Bash Shell für Windows (da kannst du Linux Programme auf Windows laufen lassen) - siehe https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/

Dabei ist auch eine Library (inkl. newlib-stub) im Spiel.

Diese ist im Verzeichnis  "SysGCC/m68k-elf/nkc_common/"
Den CPU-Typ (68008, 68000, 68020), sowie die I/O-Addressen stellst man im folgenden .h file ein: **SysGCC/m68k-elf/m68k-elf/include/ndrcomp/target.h**

-> Nach dem Ändern musst man auch die nkc_common Library neu compilieren (und installieren)!

Das macht man wie folgt:

`make; make install`

Enthaltene Beispiele sind
- Dhrystone benchmark
- 4-gewinnt (benötigt GDP64-FPGA)

Bsp: Compilieren von Dhrystone benchmark

`avg@Andi1:/mnt/c/SysGCC/m68k-elf/Examples/dhry$ make`
`m68k-elf-gcc.exe -c -g -Os -m68000 -Wall -fomit-frame-pointer -nostartfiles -std=gnu99 -Dndrcomp   dhry.c -o obj/dhry.o`
`dhry.c:481:18: warning: conflicting types for built-in function 'malloc' [enabled by default]`
 `extern char     *malloc ();`
                  `^`
`dhry.c: In function 'main':`
`dhry.c:989:5: warning: format '%d' expects argument of type 'int', but argument 2 has type 'long int' [-Wformat=]`
     `printf ("%6d \n\r", Microseconds);`
     `^`
`dhry.c:991:5: warning: format '%d' expects argument of type 'int', but argument 2 has type 'long int' [-Wformat=]`
     `printf ("%6d \n\r", Dhrystones_Per_Second);`
     `^`
`dhry.c:968:10: warning: 'Enum_Loc' may be used uninitialized in this function [-Wmaybe-uninitialized]`
   `printf ("Enum_Loc:            %d\n\r", Enum_Loc);`
          `^`
`dhry.c:910:32: warning: 'Int_3_Loc' may be used uninitialized in this function [-Wmaybe-uninitialized]`
     `Int_2_Loc = 7 * (Int_2_Loc - Int_3_Loc) - Int_1_Loc;`
                                `^`
`m68k-elf-gcc.exe -g -Os -m68000 -Wall -fomit-frame-pointer -nostartfiles -std=gnu99 -Dndrcomp   -c -o ./obj/crt0.o ../../nkc_common/crt0.c`
`m68k-elf-gcc.exe -g -Os -m68000 -Wall -fomit-frame-pointer -nostartfiles -std=gnu99 -Dndrcomp   -T ../../nkc_common/rm_ram1.ld -Wl,-Map,./_out/dhry.map    -o _out/dhry.elf ./obj/dhry.o`
`m68k-elf-objdump.exe -S ./_out/dhry.elf > ./_out/dhry.lst`
`m68k-elf-objcopy.exe --only-section=.text --only-section=.rodata --only-section=.vectors --only-section=.data --output-target=srec _out/dhry.elf ./_out/dhry.s19`
`m68k-elf-objcopy.exe --output-target=binary ./_out/dhry.elf ./_out/dhry.68k`
`m68k-elf-size.exe ./_out/*.elf`
   `text    data     bss     dec     hex filename`
  `35168    2400   12930   50498    c542 ./_out/dhry.elf`