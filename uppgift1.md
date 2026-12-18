# Uppgift 1 - NFS server och Linuxklienter

## Skapa en VM som ska agera NFS server och två VM som ska vara klienter

För att få fram befintliga VM
```bash
VBoxManage list vms
```

Klona befinitligt VMi
```bash
VboxManage clonevm "nfs_server_dba26" --name "nfs_fildelare_server" --register
```



## Ta fram ip adressen

Loggar sedan in på min klonade VM inne i virtualbox för att få fram ip adressen till mitt nya vm. Eftersom att jag ska skapa två yttligare vm med två nya ip adresser såg jag till att spara denna för att lätt komma åt den.

Få fram ip adressen genom att köra 
```bash
ip a
```

Jag öppnade sedan min terminal i hostdatorn för att ssh in i min nfs_fildelare_server

ssh alexandrawinsnes@192.168.1.242


## SSH
För att kunna logga in i min server va SSH gör jag detta

Tillåter lösenordsinloggning
Passwordauthentication ska vara inställd på yes för att kunna ssh in till min server från min hostmaskin


skickar in ssh public key

Detta gör jag i min hostdator
 ```bash
ssh-copy-id alexandrawinsnes@192.168.1.242
```

Sedan kör jag detta och lägger in följande
```bash
vim ~/.ssh/config
 ```

Host nfs_fildelare_server
	Hostname 192.168.1.242
	User alexandrawinsnes
	Port 22

Detta gör att jag nu kan asnluta till min server genom att skriva detta
```bash
ssh nfs_fildelare_server
```



## Minska minne på min VM
Eftersom att VMet bara ska agera som en NFS server behöver den inte ha så mycket minne och därför minskade jag det. 

```bash
VboxManage modifyvm "nfs_fildelare_server" --memory 1024 --cpus 1 --vram 16

VboxManage modifyvm "nfs_fildelare_server" --graphicscontroller vmsvga --accelerate3d off

VboxManage showvminfo "nfs_fildelare_server" | grep -Ei 'memory|cpus|vram'
```



## 
```bash
VboxManage startvm "nfs_fildelare_server" --type headless
```
```bash
sudo systemctl set-default multi-user.target
```


## Installation
Installerar NFS och startar den
```bash
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server
```
---
## Skapar en mapp
Denna mapp ska delas med mina två klienter

```bash
sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share
```
---


## Klona två VM som ska agera klienter

Jag skapade mina två klienter genom att klona servern jag skapat för uppgiften. Viktigt att servern är avstängd för annars fungerar inte kloningen. Jag gjorde en länkad klon från en snapshot. (Fick i detta moment hjälp av AI för att kunna genomföra en länkad kloning)
```bash
Vboxanage snapshot "nfs_fildelare_server" take "bas"

VboxManage clonevm "nfs_fildelare_server" --name "nfs_fildelare_klient1" --snapshot "bas" --options link --register

VboxManage clonevm "nfs_fildelare_server" --name "nfs_fildelare_klient2" --snapshot "bas" --options link --register
```
Loggar in via Virtualbox i båda mina nya VM för att ta fram IP nummer

```bash
ip a
```

Som tur var fick alla mina VM olika Ip adresser och jag behövde därför inte ändra något/uppdatera dom

Loggar in på dessa via min hostmaskin
```bash
ssh alexandrawinsnes@192.168.1.243

ssh alexandrawinsnes@192.168.1.244
```


## Fortsättning på skapar mapp och delar med klienterna
Jag loggar in på min server

Sedan öppnar jag denna för att ställa in vilken mapp som servern ska dela med klienterna
```bash
sudo vim /etc/exports
```
Och lägger in detta med mina två klienters ip adress

![sudo vim /etc/exports](bilder/Vim.png)

Sedan behöver jag aktivera delningen av mappen, detta görs genom
```bash
sudo exportfs -ra
sudo exportfs -v
```

```bash
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload

sudo firewall-cmd --info-service=nfs
```


## SSH in till båda mina klient VM

Installera nfs
```bash
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nfs/share
	# lägger in serverns ip adress
sudo mount -t nfs 192.168.1.242:/srv/nfs/share /mnt/nfs/share
```

Gör detta permanent genom att gå in i /etc/fstab
```bash
sudo vim /etc/fstab
```
Lägger in detta i filen, ip adressen ska vara för servern

![sudo vim /etc/fstab](bilder/fstab.png)

## Delar med gruppen

Detta göra inne i servern och båda klienterna
```bash
sudo groupadd -g 2000 nfsusers
sudo usermod -aG nfsusers alexandrawinsnes
```

Inne i servern görs detta
```bash
sudo chgrp -R nfsusers /srv/nfs/share
sudo chmod -R 775 /srv/nfs/share
sudo chmod g+s share /srv/nfs/share
```
Ett exempel från klient 1
```bash
ls -ld /mnt/nfs/share
```

![klient1](bilder/exempel.png)



## Resultat
Nu ska min server och mina två klienter ha tillgång till samma mapp och därför kunna skapa filer, lägga filerna i denna mappen och att servern, klient 1 och klient 2 har tillgång att se dessa filer och läsa dom.

Se nedan hur jag skapade filer, flytta dem och la in text

Vi ser även i bilderna nedan att de kan se varandras filer och läsa filerna.



![resultat](bilder/servern.png)

![resultat](bilder/klienten1.png)

![resultat](bilder/klienten2.png)


Jag bytte hostname på min server och klienter för att tydligt kunna se vilken jag är inne på

```bash
sudo hostnamectl set-hostname nfs-fildelare-server
```




