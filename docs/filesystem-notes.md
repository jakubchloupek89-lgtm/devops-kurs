##  /proc 
To katalog wirtualny, nie jest zapisany na dysku, tylko jest tworzony w czasie rzeczywistym na bieżąco. Liczby widoczne po lewej stronie to numery PID, po jednym katalogu na działający proces, nazwy to informację o systemie i sprzęcie.

## /etc 
To katalog w którym widać pliki konfiguracyjne systemu i aplikacji które doinstalowałem.

## /var/log 
To katalog zawierający logi ze zdarzeń w systemie, np. logowanie przez ssh czy komendy sudo.
Plik konfiguracyjny Gita leży w katalogu domowym użytkownika: /home/kuba/.gitconfig (pokazuje to git config --list --show-origin)

## Konfiguracja Gita
Plik konfiguracyjny Gita leży w katalogu domowym użytkownika: `/home/kuba/.gitconfig` (pokazuje to `git config --list --show-origin`).

## Rozmiary katalogów w /var
 Liczby widoczne po wykonaniu polecenia du -sh /var/* pokazują rozmiar w MB i KB poszczególnych podkatalogów w katalogu /var, największy /var/cache. Zajmuje 264 MB.

kuba@devopsserv:~$ sudo du -sh /var/*

[sudo] password for kuba: 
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