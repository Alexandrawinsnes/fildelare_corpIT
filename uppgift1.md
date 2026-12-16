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


