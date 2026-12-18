# Uppgift 1 - NFS server och Linuxklienter

## Skapa en VM som ska agera NFS server och två VM som ska vara klienter
För att få fram befintliga VM
```bash
VBoxManage list vms
```

Klona befintligt VM
```bash
VBoxManage clonevm "nfs_server_dba26" --name "nfs_fildelare_server" --register
```


## Logga in med SSH

Loggar in på min klonade VM inne i virtualbox för att få fram ip adressen till mitt nya vm. Eftersom att jag ska skapa två ytterligare vm med två nya ip adresser såg jag till att spara denna för att lätt komma åt den. 
```bash
ip a
```

Fortsatt inloggad i servern via virtualbox gick jag in /etc/ssh/sshd_config för att ändra PasswordAuthentication till "yes" och startade därefter om
```bash
sudo vim /etc/ssh/sshd_config
sudo systemctl restart sshd
```

Jag öppnar sedan min terminal och loggar in på min server
```bash
ssh alexandrawinsnes@192.168.1.242
```

Jag går sedan tillbaka till min terminal i hostdatorn (jag är nu inte inloggad i serverm)för att inte behöva skriva in IP-numret vid inloggning
```bash
vim ~/.ssh/config
```
![vim ~/.ssh/config](bilder/bild.png)



## Minska minne på min VM
Eftersom att VMet bara ska agera som en NFS server behöver den inte ha så mycket minne och därför minskade jag det genom att köra det nedan i min hostdator 

```bash
VBoxManage modifyvm "nfs_fildelare_server" --memory 1024 --cpus 1 --vram 16
VBoxManage modifyvm "nfs_fildelare_server" --graphicscontroller vmsvga --accelerate3d off
VBoxManage showvminfo "nfs_fildelare_server" | grep -Ei 'memory|cpus|vram'
```
 
Detta görs i min hostdator för att starta VM:et i bakgrunden
```bash
VBoxManage startvm "nfs_fildelare_server" --type headless
```
Därefter när jag är inloggad i min server och ställde in att VM ska starta i textläge, detta för att det sparar minne
```bash
sudo systemctl set-default multi-user.target
```


## Installation och skapar den delade mappen
Installerar NFS och startar den
```bash
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server
```

Denna mapp ska delas med mina två klienter
```bash
sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share
```


## Klona två VM som ska agera klienter

Jag skapade mina två klienter genom att klona servern jag skapat för uppgiften. Viktigt att servern är avstängd för annars fungerar inte kloningen. Jag gjorde en länkad klon från en snapshot. (Fick i detta moment hjälp av AI för att kunna genomföra en länkad kloning)
```bash
VBoxManage snapshot "nfs_fildelare_server" take "bas"
VBoxManage clonevm "nfs_fildelare_server" --name "nfs_fildelare_klient1" --snapshot "bas" --options link --register
VBoxManage clonevm "nfs_fildelare_server" --name "nfs_fildelare_klient2" --snapshot "bas" --options link --register
```

Tar fram IP adresserna för mina klienter genom 
```bash
ip a 
```
i VirtualBox. Som tur var fick alla mina VM olika Ip adresser och jag behövde därför inte ändra något/uppdatera dom


Jag kan nu logga in på dessa via terminal i min hostmaskin
```bash
ssh alexandrawinsnes@192.168.1.243

ssh alexandrawinsnes@192.168.1.244
```


## Delar mappen med mina klienter
Jag loggar in på min server och ställer in att mina klienter får tillgång till mappen med klienternas IP-adresser
```bash
sudo vim /etc/exports
```

![sudo vim /etc/exports](bilder/Vim.png)


Sedan aktiverar jag delningen av mappen
```bash
sudo exportfs -ra
sudo exportfs -v
```

Öppnar brandväggen för NFS
```bash
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload
sudo firewall-cmd --info-service=nfs
```


## Lägger till mappen från klienternas håll
Installera nfs, IP-adressen tillör servern
```bash
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nfs/share
sudo mount -t nfs 192.168.1.242:/srv/nfs/share /mnt/nfs/share
```

Gör detta permanent genom att gå in i /etc/fstab och lägger till det nedan
```bash
sudo vim /etc/fstab
```

![sudo vim /etc/fstab](bilder/fstab.png)



## Delar med gruppen

Detta görs inne i servern och båda klienterna
```bash
sudo groupadd -g 2000 nfsusers
sudo usermod -aG nfsusers alexandrawinsnes
```

Detta görs endast Inne i servern
```bash
sudo chgrp -R nfsusers /srv/nfs/share
sudo chmod -R 775 /srv/nfs/share
sudo chmod g+s /srv/nfs/share
```

Ett exempel från klient 1
```bash
ls -ld /mnt/nfs/share
```
![klient1](bilder/exempel.png)



## Resultat
Nu ska min server och mina två klienter ha tillgång till samma mapp och därför kunna skapa filer, lägga filerna i denna mappen och att servern, klient 1 och klient 2 har tillgång att se dessa filer och läsa dom.

Se nedan hur jag skapade filer, flytta dem och la in text

Vi ser även i bilderna nedan att de kan se varandras filer och läsa filerna, skapa egna filer som de andra kan se


Dessa använde jag mig av för att se att delningen fungerade
```bash
Här ser vi att mappen delas med gruppen, nfsusers
ls -ld /mnt/nfs/share

Här ser vi alla filer som skapats i mappen, av andvändaren själv och de andra
ls -l /mnt/nfs/share

Här ser vi att vi kan se vad servern lagt in i filen
cat /mnt/nfs/share/servet.txt
```


![resultat](bilder/servern.png)

![resultat](bilder/klienten1.png)

![resultat](bilder/klienten2.png)


Jag bytte hostname på min server och klienter för att tydligt kunna se vilken jag är inne på

```bash
sudo hostnamectl set-hostname nfs-fildelare-server
```


