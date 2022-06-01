Dieses basiert auf den SysGCC (https://gnutoolchains.com/m68k-elf/) + Newlib

Installation komplett (Compiler + NKC-Libs):
1. Download SysGCC (+ NKC Libs) von: https://www.dropbox.com/s/kyiu6gsimt5o8tr/SysGCC.zip?dl=0
2. Zip file nach C:\SysGCC extrahieren

Alternativ können hier nur das delta (NKC-Libs) runter gelade werden wenn den Compiler schon jemand installiert hat bzw. selber installieren will: https://www.dropbox.com/s/jrd6f06evnamlp6/SysGCC-delta.zip?dl=0

Damit es problemlos läuft brauchst man entweder Cygwin (https://cygwin.com/install.html) oder MSYS2 (https://www.msys2.org/wiki/MSYS2-installation/) oder (wie ich) die Linux Bash Shell für Windows (da kannst du Linux Programme auf Windows laufen lassen) - siehe https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/

Dabei ist auch eine Library (inkl. newlib-stub) im Spiel.

Diese ist im Verzeichnis  "SysGCC/m68k-elf/nkc_common/"
Den CPU-Typ (68008, 68000, 68020), sowie die I/O-Addressen stellst man im folgenden .h file ein: **SysGCC/m68k-elf/m68k-elf/include/ndrcomp/target.h**

-> Nach dem ändern musst man auch die nkc_common Library neu compilieren (und installieren)!

Das macht man wie folgt:

`make; make install`

Enthaltene Beispiele sind
- Dhrystone benchmark
- 4-gewinnt (benötigt GDP64-FPGA)

Bsp: Compilieren von Dhrystone benchmark

   `avg@Andi1:/mnt/c/SysGCC/m68k-elf/Examples/dhry$ make`

Danach ist das Ergebnis (Jados Executable) im Unterverzeichnis _out/  (dhry.68k)
