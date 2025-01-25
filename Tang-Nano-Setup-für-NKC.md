* Programmierung Tang-Nano im Verlauf von diesem Chat https://nkcforum.de/forumdrc/index.php?mode=viewthread&forum_id=1&thread=194&z=4#post71
* Allgemeine Infos (Wiki) zum Tang-Nano: [url]https://wiki.sipeed.com/hardware/en/tang/tang-nano-20k/nano-20k.html[/url] Zum Programmieren benötigst man den Gowin Programmer (Link auf der Tang-Nano Wiki Seite.
* Die FPGA-Files (inkl. Erklärung was drin steckt) sind auf meiner github Seite: https://github.com/avg67/nkc/tree/main/tang_nano_20k 
* Für den Start (zum reinschnuppern) würd ich die FPGA-Files mit der ser. Key empfehlen (NKC_ser_key.fs für 68k, NKC_Z80_ser_key_ext_bus.fs für Z80). 
Die Tastatur (key) erfolgt dabei via virt. RS232 Schnittstelle wenn man das Tang-Nano an den PC ansteckst (bei mir z.B. COM11) mit 9600 Baud. 
* Ein SD-Card Image für 68k (Jados): https://github.com/avg67/nkc/blob/main/SW/Disks/sdcard_image_1GB_nkc_tang_nano_16_11_24.zip (Inhalt siehe A:Inhalt.txt)
* SD-Card Image für Z80 (CPM2.2): https://nkcforum.de/ndr/hardware/neu/mspeicher/sdio/index.html
* Schaltplan für die NKC-Busanbindung: https://github.com/avg67/nkc/blob/main/KiCad/GDP_FPGA_III/gdp.pdf
Diese funktioniert sowohl für Master (=CPU) als auch Slave (GDP mit ext. CPU) Betrieb inkl. PS/2 Ports für Maus und Tastatur.

https://nkcforum.de/index.html
