### wariant pierwszy: wszystko na ekranie, bez tworzenia pliku:

```
kuba@devopsserv:~/piaskownica$ ls /etc /nie-istnieje
ls: cannot access '/nie-istnieje': No such file or directory
/etc:
adduser.conf                   iscsi                python3.12
alternatives                   issue                rc0.d
apparmor                       issue.net            rc1.d
apparmor.d                     kernel               rc2.d
apport                         landscape            rc3.d
apt                            ldap                 rc4.d
bash.bashrc                    ld.so.cache          rc5.d
bash_completion                ld.so.conf           rc6.d
bash_completion.d              ld.so.conf.d         rcS.d
bindresvport.blacklist         legal                resolv.conf
binfmt.d                       libaudit.conf        rmt
byobu                          libblockdev          rpc
ca-certificates                libibverbs.d         rsyslog.conf
ca-certificates.conf           libnl-3              rsyslog.d
ca-certificates.conf.dpkg-old  locale.alias         screenrc
cloud                          locale.conf          security
console-setup                  locale.gen           selinux
containerd                     localtime            sensors3.conf
credstore                      logcheck             sensors.d
credstore.encrypted            login.defs           services
cron.d                         logrotate.conf       sgml
cron.daily                     logrotate.d          shadow
cron.hourly                    lsb-release          shadow-
cron.monthly                   lvm                  shells
crontab                        machine-id           skel
cron.weekly                    magic                sos
cron.yearly                    magic.mime           ssh
cryptsetup-initramfs           manpath.config       ssl
crypttab                       mdadm                subgid
dbus-1                         mime.types           subgid-
debconf.conf                   mke2fs.conf          subuid
debian_version                 ModemManager         subuid-
default                        modprobe.d           sudo.conf
deluser.conf                   modules              sudoers
depmod.d                       modules-load.d       sudoers.d
dhcp                           mtab                 sudo_logsrvd.conf
dhcpcd.conf                    multipath            supercat
docker                         multipath.conf       sysctl.conf
dpkg                           nanorc               sysctl.d
e2scrub.conf                   needrestart          sysstat
environment                    netconfig            systemd
ethertypes                     netplan              terminfo
fonts                          network              thermald
fstab                          networkd-dispatcher  timezone
fuse.conf                      networks             tmpfiles.d
fwupd                          newt                 ubuntu-advantage
gai.conf                       nftables.conf        ucf.conf
gnutls                         nsswitch.conf        udev
gprofng.rc                     opt                  udisks2
groff                          os-release           ufw
group                          overlayroot.conf     update-manager
group-                         PackageKit           update-motd.d
grub.d                         pam.conf             update-notifier
gshadow                        pam.d                UPower
gshadow-                       passwd               usb_modeswitch.conf
gss                            passwd-              usb_modeswitch.d
hdparm.conf                    perl                 vconsole.conf
host.conf                      pki                  vim
hostname                       plymouth             vmware-tools
hosts                          pm                   vtrgb
hosts.allow                    polkit-1             wgetrc
hosts.deny                     pollinate            X11
init.d                         profile              xattr.conf
initramfs-tools                profile.d            xdg
inputrc                        protocols            xml
iproute2                       python3              zsh_command_not_found
```

### Notatki
wariant bez operatora wyświetli zawartość katalogu i błąd o braku lokalizacji

### wariant drugi operator: '>' 

```
kuba@devopsserv:~/piaskownica$ ls /etc /nie-istnieje > wyniki.txt
ls: cannot access '/nie-istnieje': No such file or directory
kuba@devopsserv:~/piaskownica$ cat wyniki.txt
/etc:
adduser.conf
alternatives
apparmor
apparmor.d
apport
apt
bash.bashrc
bash_completion
bash_completion.d
bindresvport.blacklist
binfmt.d
byobu
ca-certificates
ca-certificates.conf
ca-certificates.conf.dpkg-old
cloud
console-setup
containerd
credstore
credstore.encrypted
cron.d
cron.daily
cron.hourly
cron.monthly
crontab
cron.weekly
cron.yearly
cryptsetup-initramfs
crypttab
dbus-1
debconf.conf
debian_version
default
deluser.conf
depmod.d
dhcp
dhcpcd.conf
docker
dpkg
e2scrub.conf
environment
ethertypes
fonts
fstab
fuse.conf
fwupd
gai.conf
gnutls
gprofng.rc
groff
group
group-
grub.d
gshadow
gshadow-
gss
hdparm.conf
host.conf
hostname
hosts
hosts.allow
hosts.deny
init.d
initramfs-tools
inputrc
iproute2
iscsi
issue
issue.net
kernel
landscape
ldap
ld.so.cache
ld.so.conf
ld.so.conf.d
legal
libaudit.conf
libblockdev
libibverbs.d
libnl-3
locale.alias
locale.conf
locale.gen
localtime
logcheck
login.defs
logrotate.conf
logrotate.d
lsb-release
lvm
machine-id
magic
magic.mime
manpath.config
mdadm
mime.types
mke2fs.conf
ModemManager
modprobe.d
modules
modules-load.d
mtab
multipath
multipath.conf
nanorc
needrestart
netconfig
netplan
network
networkd-dispatcher
networks
newt
nftables.conf
nsswitch.conf
opt
os-release
overlayroot.conf
PackageKit
pam.conf
pam.d
passwd
passwd-
perl
pki
plymouth
pm
polkit-1
pollinate
profile
profile.d
protocols
python3
python3.12
rc0.d
rc1.d
rc2.d
rc3.d
rc4.d
rc5.d
rc6.d
rcS.d
resolv.conf
rmt
rpc
rsyslog.conf
rsyslog.d
screenrc
security
selinux
sensors3.conf
sensors.d
services
sgml
shadow
shadow-
shells
skel
sos
ssh
ssl
subgid
subgid-
subuid
subuid-
sudo.conf
sudoers
sudoers.d
sudo_logsrvd.conf
supercat
sysctl.conf
sysctl.d
sysstat
systemd
terminfo
thermald
timezone
tmpfiles.d
ubuntu-advantage
ucf.conf
udev
udisks2
ufw
update-manager
update-motd.d
update-notifier
UPower
usb_modeswitch.conf
usb_modeswitch.d
vconsole.conf
vim
vmware-tools
vtrgb
wgetrc
X11
xattr.conf
xdg
xml
zsh_command_not_found
```

### notatki
 Operator utworzy plik w moim przypadku wyniki.txt do którego zapisze listę zawartości katalogu /etc, oraz wyświetli błąd na ekranie ponieważ nie znajdzie lokalizacji /nie-istnieje.


### wariant trzeci operator: '2>'

```
ls /etc /nie-istnieje 2> bledy.txt
/etc:
adduser.conf                   dbus-1          hostname         logrotate.d          overlayroot.conf  rsyslog.d          thermald
alternatives                   debconf.conf    hosts            lsb-release          PackageKit        screenrc           timezone
apparmor                       debian_version  hosts.allow      lvm                  pam.conf          security           tmpfiles.d
apparmor.d                     default         hosts.deny       machine-id           pam.d             selinux            ubuntu-advantage
apport                         deluser.conf    init.d           magic                passwd            sensors3.conf      ucf.conf
apt                            depmod.d        initramfs-tools  magic.mime           passwd-           sensors.d          udev
bash.bashrc                    dhcp            inputrc          manpath.config       perl              services           udisks2
bash_completion                dhcpcd.conf     iproute2         mdadm                pki               sgml               ufw
bash_completion.d              docker          iscsi            mime.types           plymouth          shadow             update-manager
bindresvport.blacklist         dpkg            issue            mke2fs.conf          pm                shadow-            update-motd.d
binfmt.d                       e2scrub.conf    issue.net        ModemManager         polkit-1          shells             update-notifier
byobu                          environment     kernel           modprobe.d           pollinate         skel               UPower
ca-certificates                ethertypes      landscape        modules              profile           sos                usb_modeswitch.conf
ca-certificates.conf           fonts           ldap             modules-load.d       profile.d         ssh                usb_modeswitch.d
ca-certificates.conf.dpkg-old  fstab           ld.so.cache      mtab                 protocols         ssl                vconsole.conf
cloud                          fuse.conf       ld.so.conf       multipath            python3           subgid             vim
console-setup                  fwupd           ld.so.conf.d     multipath.conf       python3.12        subgid-            vmware-tools
containerd                     gai.conf        legal            nanorc               rc0.d             subuid             vtrgb
credstore                      gnutls          libaudit.conf    needrestart          rc1.d             subuid-            wgetrc
credstore.encrypted            gprofng.rc      libblockdev      netconfig            rc2.d             sudo.conf          X11
cron.d                         groff           libibverbs.d     netplan              rc3.d             sudoers            xattr.conf
cron.daily                     group           libnl-3          network              rc4.d             sudoers.d          xdg
cron.hourly                    group-          locale.alias     networkd-dispatcher  rc5.d             sudo_logsrvd.conf  xml
cron.monthly                   grub.d          locale.conf      networks             rc6.d             supercat           zsh_command_not_found
crontab                        gshadow         locale.gen       newt                 rcS.d             sysctl.conf
cron.weekly                    gshadow-        localtime        nftables.conf        resolv.conf       sysctl.d
cron.yearly                    gss             logcheck         nsswitch.conf        rmt               sysstat
cryptsetup-initramfs           hdparm.conf     login.defs       opt                  rpc               systemd
crypttab                       host.conf       logrotate.conf   os-release           rsyslog.conf      terminfo
kuba@devopsserv:~/piaskownica$ cat bledy.txt
ls: cannot access '/nie-istnieje': No such file or directory
```

### Notatki
Operator '2>' wyświetlił zawartość katalogu /etc i utworzył plik bledy.txt w którym zapisał błąd wskazujący na to, że lokalizacja /nie-istnieje nie istnieje.

### wariant czwarty: operator '&>'
```
kuba@devopsserv:~/piaskownica$ ls /etc /nie-istnieje &> wszystko.txt
kuba@devopsserv:~/piaskownica$ cat wszystko.txt
ls: cannot access '/nie-istnieje': No such file or directory
/etc:
adduser.conf
alternatives
apparmor
apparmor.d
apport
apt
bash.bashrc
bash_completion
bash_completion.d
bindresvport.blacklist
binfmt.d
byobu
ca-certificates
ca-certificates.conf
ca-certificates.conf.dpkg-old
cloud
console-setup
containerd
credstore
credstore.encrypted
cron.d
cron.daily
cron.hourly
cron.monthly
crontab
cron.weekly
cron.yearly
cryptsetup-initramfs
crypttab
dbus-1
debconf.conf
debian_version
default
deluser.conf
depmod.d
dhcp
dhcpcd.conf
docker
dpkg
e2scrub.conf
environment
ethertypes
fonts
fstab
fuse.conf
fwupd
gai.conf
gnutls
gprofng.rc
groff
group
group-
grub.d
gshadow
gshadow-
gss
hdparm.conf
host.conf
hostname
hosts
hosts.allow
hosts.deny
init.d
initramfs-tools
inputrc
iproute2
iscsi
issue
issue.net
kernel
landscape
ldap
ld.so.cache
ld.so.conf
ld.so.conf.d
legal
libaudit.conf
libblockdev
libibverbs.d
libnl-3
locale.alias
locale.conf
locale.gen
localtime
logcheck
login.defs
logrotate.conf
logrotate.d
lsb-release
lvm
machine-id
magic
magic.mime
manpath.config
mdadm
mime.types
mke2fs.conf
ModemManager
modprobe.d
modules
modules-load.d
mtab
multipath
multipath.conf
nanorc
needrestart
netconfig
netplan
network
networkd-dispatcher
networks
newt
nftables.conf
nsswitch.conf
opt
os-release
overlayroot.conf
PackageKit
pam.conf
pam.d
passwd
passwd-
perl
pki
plymouth
pm
polkit-1
pollinate
profile
profile.d
protocols
python3
python3.12
rc0.d
rc1.d
rc2.d
rc3.d
rc4.d
rc5.d
rc6.d
rcS.d
resolv.conf
rmt
rpc
rsyslog.conf
rsyslog.d
screenrc
security
selinux
sensors3.conf
sensors.d
services
sgml
shadow
shadow-
shells
skel
sos
ssh
ssl
subgid
subgid-
subuid
subuid-
sudo.conf
sudoers
sudoers.d
sudo_logsrvd.conf
supercat
sysctl.conf
sysctl.d
sysstat
systemd
terminfo
thermald
timezone
tmpfiles.d
ubuntu-advantage
ucf.conf
udev
udisks2
ufw
update-manager
update-motd.d
update-notifier
UPower
usb_modeswitch.conf
usb_modeswitch.d
vconsole.conf
vim
vmware-tools
vtrgb
wgetrc
X11
xattr.conf
xdg
xml
zsh_command_not_found
```
### Notatki
operator tworzy plik wszystko.txt zawiera w nim listę zawartości katalogu /etc i informację o błędzie (braku lokalizacji /nie-istnieje). Czyli nic nie wyświetla, jedynie zrzuca wyniki do pliku

### wariant piąty: operator '>>'

```
kuba@devopsserv:~/piaskownica$ echo "pierwsza linia" > dziennik.txt
kuba@devopsserv:~/piaskownica$ echo "druga linia" >> dziennik.txt
kuba@devopsserv:~/piaskownica$ cat dziennik.txt
pierwsza linia
druga linia

```

### notatki
Operator doda linię na końcu pliku, bardzo ważne jest to aby przy takiej edycji pamiętać o podwójnym znaku '>' ponieważ pojedynczy wyczyści zawartość zostawiając linię która sam dopisał.

### Podsumowanie
Rozpoznaję warianty po różnicy między zapisaniem wyniku do pliku lub wyświetlaniem go na ekranie:
widzę na ekranie błąd i listę to wiem, że przekierowania na obu kanałach nie było w ogóle. Jeżeli jest widoczny błąd na ekranie to wiem, że nie było przekierowania na drugim kanale, jeżeli widzę listę, a błędu nie to jest jasne, że kanał pierwszy nie został przekierwony, a w sytuacji kiedy w pliku wszystko.txt są wyniki podglądu zawartości folderu i komunikat o błędzie, to wiem, że oba kanały zostały przekierowane. 