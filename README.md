# fildelare_corpIT
## Linux 2

## Syfte
Syftet mmed denna uppgift är att applicera mina kunskaper inom Linux för att kunna hjälpa företaget CorpIT att sätta upp intern fildelning.

## Översikt
Jag har skapat sex virtuella maskiner, de tre första är till uppgift 1 och de tre sista är för uppgift 2.

![Virtuella maskinerna i VirtualBox](bilder/Maskiner.png)


## Dokumentation
Skapar repo fildelare_corpIT

- Uppgift1.md - detaljerad dokummentation om hur jag gjorde uppgift 1

- Uppgift2.md - detaljerad dokummentation om hur jag gjorde uppgift 2

- Reflektioner.md - noterat lärdomar och svårigheter

- ReadME-md - Highlights

## Uppgift 1 - NFS server och Linuxklienter
- Skapar en server och två klienter som kan dela filer med varandra

Jag är inloggad på min server och här kan vi se att mappen /srv/nfs/share delas med de två klienterna. Det är klienternas IP-adresser som visas i bilden nedan.

![Visar mappen som delas med klienterna](bilder/exportfs.png)

- Jag testade därifrån att skapa och flytta filer till den delade mappen

Exempel från klient 2

![Resultat](bilder/klienten2.png)


## Uppgift 2 - Vagrant
- Använde mig av vagrant för att skapa en server och två klienter
Vagrant up för att skapa och starta maskinerna



I bilden nedan ser vi att jag har tre maskiner som står som running, detta efter maskinerna är skapade och jag kört "vagrant status"

![Running](bilder/vagrantstatus.png)


