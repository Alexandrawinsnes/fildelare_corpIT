# Uppgift 2 - Vagrant

## Använd vagrant i din hostmaskin för att spinna upp 3st VM, en server och två klienter



## Installation
Installationen av vagrant hade jag gjort sedan tidigare och kontrollerat att vagrant är installerat
```bash
brew install --cask vagrant
vagrant --version
```


Detta visar att vagrant är installerat
![Kontrollera att vagrant är installerat](bilder/vagrant.png)



## Startar upp Visual Code Studio
Öppnar upp mapp och väljer fildelare_corpIT, väljer "yes i trust authors" för att kunna genomföra ändringar via terminalen.


Jag öppnar sedan upp terminalen och skapar en mapp "vagrant" och även en fil "Vagrantfile"
```bash
mkdir vagrant
cd vagrant
touch Vagrantfile
```


## Skapar en server och två klienter
```ruby
Vagrant.configure("2") do |config|
    config.vm.box = "oraclelinux/10-aarch64"
    config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10-aarch64.json"


    config.vm.provider "virtualbox" do |vb|
        vb.memory = 1024
        vb.cpus = 1
    end

    config.vm.synced_folder ".", "/vagrant", disabled: true

# Skapar en server med en unik IP-adress
    config.vm.define "nfs-server-iac" do |s|
        s.vm.hostname = "nfs-server-iac"
        s.vm.network "private_network", ip: "192.168.56.10"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end

# Skapar min klient 1 med unikt IP-adress
    config.vm.define "nfs-klient1-iac" do |s|
        s.vm.hostname = "nfs-klient1-iac"
        s.vm.network "private_network", ip: "192.168.56.50"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end

# Skapar min klient 2 med unikt IP-adress
    config.vm.define "nfs-klient2-iac" do |s|
        s.vm.hostname = "nfs-klient2-iac"
        s.vm.network "private_network", ip: "192.168.56.60"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end

end
```

## Starta maskinerna
Jag ser till att jag står i min mapp vagrant där Vagrantfile finns

Jag skriver sedan detta för att maskinerna ska skapas och starta
```bash
vagrant up
```

Kontrollerar status genom att
```bash
vagrant status
```

Alla tre jag skapade visas nu som running
![vagrant status](bilder/status.png)


## Testa att servern når klienterna
Loggar först in på servern
```bash
vagrant ssh nfs-server-iac
```

Pingar till klienterna för att se att de faktiskt når varandra
```bash
ping  192.168.56.50
ping  192.168.56.60
```
Båda svarade vilket betyder att det fungerar 

Jag stoppar ping med Ctrl+C

## Ta bort serven och de två klienterna
Här loggar jag först ut från servern genom att skriva exit och kör sedan
```bash
vagrant destroy -f
```





