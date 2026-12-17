# Mapa mojej powłoki

| Polecenie | Poziom hierarchii (type) | Ścieżka (command -v / which) | Pakiet (dpkg -S) |
|-----------|--------------------------|------------------------------|------------------|
| ls | alias (`ls --color=auto`), który uruchamia plik programu | /usr/bin/ls | coreutils |
| cd | polecenie wbudowane (builtin) | brak pliku; command -v zwraca samo `cd`, which nic | wbudowane w Basha (pakiet bash) |
| echo | builtin (używany domyślnie) + osobny plik programu | builtin; plik: /usr/bin/echo | coreutils (plik) |
| grep | alias (`grep --color=auto`), który uruchamia plik programu | /usr/bin/grep | grep |
| tree | plik programu w $PATH | /usr/bin/tree | tree |

## Wyniki z terminala
```
### ls
kuba@devopsserv:~$ type -a ls
ls is aliased to `ls --color=auto'
ls is /usr/bin/ls
ls is /bin/ls
kuba@devopsserv:~$ command -v ls
alias ls='ls --color=auto'
kuba@devopsserv:~$ which ls
/usr/bin/ls
kuba@devopsserv:~$ dpkg -S /usr/bin/ls
coreutils: /usr/bin/ls
```
### cd
```
kuba@devopsserv:~$ type -a cd
cd is a shell builtin
kuba@devopsserv:~$ commad -v cd
commad: command not found
kuba@devopsserv:~$ command -v cd
cd
kuba@devopsserv:~$ which cd
```
### echo
```
type -a echo
echo is a shell builtin
echo is /usr/bin/echo
echo is /bin/echo
kuba@devopsserv:~$ command -v echo
echo
kuba@devopsserv:~$ which echo
/usr/bin/echo
kuba@devopsserv:~$ dpkg -s /usr/bin/echo
dpkg-query: error: --status needs a valid package name but '/usr/bin/echo' is not: illegal package name in specifier '/usr/bin/echo': must start with an alphanumeric character
Use --help for help about querying packages.
kuba@devopsserv:~$ dpkg -S /usr/bin/echo
coreutils: /usr/bin/echo
```

### grep
```
kuba@devopsserv:~$ type -a grep
grep is aliased to `grep --color=auto'
grep is /usr/bin/grep
grep is /bin/grep
kuba@devopsserv:~$ command -v grep
alias grep='grep --color=auto'
kuba@devopsserv:~$ which grep
/usr/bin/grep
kuba@devopsserv:~$ dpkg -S usr/bin/grep
grep: /usr/bin/grep
```

### tree
```
kuba@devopsserv:~$ type -a tree
tree is /usr/bin/tree
tree is /bin/tree
kuba@devopsserv:~$ command -v tree
/usr/bin/tree
kuba@devopsserv:~$ which tree
/usr/bin/tree
kuba@devopsserv:~$ dpkg -S /usr/bin/tree
tree: /usr/bin/tree
kuba@devopsserv:~$ 
```
