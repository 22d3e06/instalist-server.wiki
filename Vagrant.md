Issue: https://github.com/22d3e06/instalist-server/issues/7

Elkészítette: Matkovics Gábor (LAXFOA)

***

A Vagrant felállítását a program [Getting Started](https://www.vagrantup.com/intro/getting-started/index.html) oldala alapján végeztem.

[Vagrant](https://www.vagrantup.com/) telepítése után, hozzáadtam a projekthez egy Vagrantfile-t.

[VirtualBox](https://www.virtualbox.org/) telepítése után beállítottam box-nak (base image-nek) a "hashicorp/precise64" nevű Ubuntu box-ot.

[Git](https://git-scm.com/) telepítése után, a Git ssh-jának helyét hozzáadtam a PATH rendszerváltozóhoz. Ezután a virtuális géphez létrehoztam ssh kapcsolatot, és a /vagrant mappában eléhetőek voltak a projekt fájljai.

A fájlok és mappák listázása a virtuális Ubuntuban Vagranttal:
![](http://i.imgur.com/x3bGECr.png)