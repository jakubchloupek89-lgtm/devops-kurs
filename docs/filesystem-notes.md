# Notatki: system plików w Linuxie

## /etc
Katalog, w którym widać pliki konfiguracyjne systemu i aplikacji, które doinstalowałem.

## /var/log
Katalog zawierający logi ze zdarzeń w systemie, np. logowanie przez SSH czy komendy sudo.

## /proc
Katalog wirtualny, nie jest zapisany na dysku, tylko tworzony w czasie rzeczywistym na bieżąco. Liczby widoczne po lewej stronie to numery PID, po jednym katalogu na działający proces. Nazwy to informacje o systemie i sprzęcie.

## Konfiguracja Gita
Plik konfiguracyjny Gita leży w katalogu domowym użytkownika: `/home/kuba/.gitconfig` (pokazuje to `git config --list --show-origin`).

## Rozmiary katalogów w /var
Polecenie `sudo du -sh /var/*` pokazuje rozmiar podkatalogów w KB i MB. Największy jest /var/cache, który zajmuje 264 MB.

```
48K     /var/backups
264M    /var/cache
268K    /var/crash
257M    /var/lib
4.0K    /var/local
0       /var/lock
32M     /var/log
4.0K    /var/mail
4.0K    /var/opt
0       /var/run
4.0K    /var/snap
16K     /var/spool
60K     /var/tmp 
```

### export
 przekazuje zmienną w dół, do procesów uruchomionych z tej powłoki, a nie w bok, do innych sesji. Żeby zmienna była dostępna zawsze, zapisuje się ją w ~/.profile.