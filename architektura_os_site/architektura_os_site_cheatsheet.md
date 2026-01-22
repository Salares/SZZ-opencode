# Architektura operacnich systemu a pocitacovych siti - cheatsheet

## Typy operacnich systemu a vazba na site
- Jednoucelove vs viceucelove, batch, time-sharing, real-time.
- Desktop, server, embedded, mobilni, distribucni OS.
- Vazba na site: sitove sluzby, sdileni zdroju, klient-server.
Prakticka poznamka: Uved, ze serverovy OS je optimalizovan pro dostupnost a sitove sluzby.

## Hierarchicka struktura OS
- Kernel (monoliticky, mikrokernel), system call rozhrani.
- User space: aplikace, shell, systemove utility.
- Ovladace, HAL, knihovny.
Prakticka poznamka: Nakresli vrstvy: hardware -> kernel -> user space.

## Sprava procesu
- Proces = program + adresni prostor + zdroje.
- Thread = lehci jednotka uvnitr procesu.
- Multitasking: prepinani procesu, scheduler.
- Multithreading: paralelni beh, synchronizace.
Prakticka poznamka: Uved rozdil mezi kontextovym prepinanim procesu a vlakna.

## Sprava pameti
- Metody: souvisla alokace, segmentace, strankovani, virtualni pamet.
- Adresni prostor procesu: code, data, heap, stack.
- Dynamicke promenne na heap, zivotnost pres malloc/new.
- Stranky, page table, TLB.
Prakticka poznamka: Vysvetli, ze stack roste dolu a heap nahoru.

## Souborove systemy
- Windows: NTFS (ACL, journaling), FAT32 (jednoduche).
- Linux: ext4, XFS, Btrfs.
- Inody, adresare, metadata, prava.
Prakticka poznamka: Uved, ze journaling zlepsuje obnovu po padu.
