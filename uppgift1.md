# Uppgift 1 - NFS server och Linuxklienter

## Skapa en VM som ska agera NFS server och två VM som ska vara klienter

-- För att få fram befintliga VM
VBoxManage list vms

-- Klona befinitligt VM
VboxManage clonevm "nfs_server_dba26" --name "nfs_fildelare_server" --register

Loggar sedan in på min klonade VM inne i virtualbox för att få fram ip adressen till mitt nya vm. Eftersom att jag ska skapa två yttligare vm med två nya ip adresser såg jag till att spara denna för att lätt komma åt den.

-- Få fram ip adressen genom att köra ip a

Jag öppnade sedan min terminal i hostdatorn för att ssh in i min nfs_fildelare_server

-- ssh alexandrawinsnes@192.168.1.24X

För att kunna logga in med ssh i min terminal i hostdator 


 att Passwordauthentication har yes för att kunna ssh in till min server från min hostmaskin

skickar in ssh public key
ssh-copy-id alexandrawinsnes@192.168.1.24X

i min hostmaskin vim ~/.ssh/config och lägger in 
Host nfs_fildelare_dba26
	Hostname 192.168.1.24X
	User alexandrawinsnes
	Port 22


Eftersom att VMet bara ska agera som en NFS server behöver den inte ha så mycket minne och minskade därför mängden. 

Vboxmanage modifyvm "nfs_fildelare_server" --memory 1024 --cpus 1 --vram 16


VboxManage modifyvm "nfs_fildelare_server" --graphicscontroller vmsvga --accelerate3d off

verify
VboxManage showvminfo "nfs_fildelare_server" | grep -Ei 'memory|cpus|vram'



sudo systemctl set-default multi-user.target


Installation
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server


Setup NFS
skapa en mapp under /srv för att dela data


sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share












