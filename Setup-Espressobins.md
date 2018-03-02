Installeer ubuntu 16.04 volgens de instructies [hierzo](http://wiki.espressobin.net/tiki-index.php?page=Boot+from+removable+storage+-+Ubuntu)

  * voeg een wachtwoord toe met `passwd` (default "tetten")
  * voer `systemctl disable ondemand` en `pkill ondemand` uit om ervoor te zorgen dat er geen kernel panics gebeuren
  * voer `ifconfig eth0 up` en `dhclient wan` uit om te kunnen verbinden met het wereldwijde web
  * voor uw eigen gemak, installer `aptitude` met `sudo apt-get install aptitude`
installeer ssh met `aptitude install openssh-server`

### SSH setup
  * na het succesvol installeren van openssh, pas de lijn `PermitRootLogin without-password` aan naar `PermitRootLogin yes`
  * herstart de ssh service met `sudo service ssh restart`
  * kopieer uw lokale key naar de ebin met `ssh-copy-id root@<IP>`



