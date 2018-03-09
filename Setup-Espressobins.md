Installeer ubuntu 16.04 volgens de instructies [hierzo](http://wiki.espressobin.net/tiki-index.php?page=Boot+from+removable+storage+-+Ubuntu#Preparing_removable_media_2)

  * smijt een ethernetkabel in de meest rechtse poort en verbind het ander eind met een netwerk waar dhcp op draait
  * voeg een wachtwoord toe met `passwd` (default "tetten")
  * voer `systemctl disable ondemand` en `pkill ondemand` uit om ervoor te zorgen dat er geen kernel panics gebeuren
  * voer `ifconfig eth0 up` en `dhclient wan` uit om te kunnen verbinden met het wereldwijde web
  * update apt met `sudo apt-get update`
  * voor uw eigen gemak, installer `aptitude` met `sudo apt-get install aptitude`
    - installeer ssh met `aptitude install openssh-server`
    - installeer brctl met `aptitude install bridge-utils`

### networking setup
copypaste de volgende config naar `/etc/network/interfaces` en pas de config toe met `/etc/init.d/networking restart`

```
# interfaces(5) file used by ifup(8) and ifdown(8)
# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d

# loopback
auto lo
iface lo inet loopback

# bring up the physical NIC
auto eth0
iface eth0 inet manual
       pre-up ip link set eth0 up
       post-down ip link set eth0 down

# bring up the wan port to the NIC
auto wan
iface wan inet static
       pre-up ip link set eth0 up
       address xxx.xxx.xxx.xxx
       netmask xxx.xxx.xxx.xxx
       gateway xxx.xxx.xxx.xxx
```

### SSH setup
  * na het succesvol installeren van openssh, pas de lijn `PermitRootLogin without-password` aan naar `PermitRootLogin yes` in `/etc/ssh/sshd_config`
  * herstart de ssh service met `sudo service ssh restart`
  * kopieer uw lokale key naar de ebin met `ssh-copy-id root@<IP>`



