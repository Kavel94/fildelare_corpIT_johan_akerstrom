# Uppgift 2 – Skapa en server och två klienter med Vagrant

Målet här är att skapa tre virtuella maskiner på min windows-dator med hjälp av vagrant och virtualbox. En maskin ska agera NFS-server och de två andra ska fungera som klienter enligt uppgift 1.

## Installation - Värddator

Jag började med att installera Vagrant på min värddator med Windows. VirtualBox finns redan installerat sedan tidigare. 
Installationen gjorde jag via Git Bash i Warp med följande kommando: `winget install --id Hashicorp.Vagrant --exact`

LLM-användning: Här använde jag ChatGPT för att fråga vilket kommando jag kunde använda för att installera Vagrant på Windows 
via Warp med Git Bash. 

Därefter startade jag om terminalen och körde `vagrant --version`. Kommandot visade att version 2.4.9 var installerad.

## Konfiguration av maskinerna

På lektionen 2026-12-11 gick vi igenom vagrant kommandon och hur man skapade en vagrant konfiguration.

I repots rotmapp körde jag `vagrant init`, som skapade en konfigurationsfil med namnet `Vagrantfile`.

Jag öppnade filen med `vim Vagrantfile`, tog bort exempelkommentarerna och lade in konfigurationen för mina tre maskiner:

Som grund för alla tre valde jag Oracles Vagrant-box `oraclelinux/10` för VirtualBox. 
Jag gav varje maskin 1024 MB RAM och en virtuell CPU. 
Jag stängde även av Vagrants standarddelning av projektmappen eftersom jag i uppgift 1 ska konfigurera en egen delad mapp med NFS.

Varje maskin fick ett eget värdnamn och en fast IP-adress i samma privata subnät.

Roll | Värdnamn | IP-adress

Server  | nsf-server-iac | 192.168.56.10

Klient1 | nsf-client-iac | 192.168.56.50

Klient2 | nsf-client2-iac| 192.168.56.51

Se [Vagrantfile](./Vagrantfile) för fullständig konfiguration. 

## Uppstart och kontroll

När jag hade sparat min `Vagrantfile` körde jag `vagrant up` från repots rotmapp.
Vagrant laddade ned Oracle Linux-boxen och använde den för att skapa och starta tre separata maskiner i VirtualBox.
Med `vagrant status` kontrollerade jag att alla tre visades som `running`, vilket de gjorde.

Jag kunde sedan logga in på maskinerna via SSH med `vagrant ssh` följt av respektive maskins värdnamn.

På servern körde jag `hostname` för att kontrollera värdnamnet och `ip -br addr` för att se nätverkskorten och deras adresser.

Resultatet visade att jag var inloggad på `nfs-server-iac` och att nätverkskortet `eth1` hade adressen `192.168.56.10/24`.

Slutligen testade jag nätverkskontakten från servern genom att köra `ping -c 3 192.168.56.50` och `ping -c 3 192.168.56.51`.
Båda klienterna svarade på 3 av 3 paket och jag fick verifierat att alla tre maskiner kördes och att servern kunde nå båda klienterna på det privata nätverket. Tjoho, allting fungerar som det ska! :)

## Avsluta

För att stänga ned maskinerna kör jag `vagrant destroy` och väljer yes för att radera maskinerna som skapades.

## Bilagor

Vagrant status visas att servern och båda klienterna körs

![Vagrant status visar att servern och båda klienterna körs](./bilder/vagrant_status.png)

Servern och klienterna som spinnas upp av vargant syns även här i VirtualBox.

![De tre virtuella maskinerna i VirtualBox](./bilder/VirtualBox_status.png)

Här nedan visas SSH-inloggning till den maskin som agerar server samt pingtest för att visa anslutningen till klienterna.

![SSH-inloggning på servern och ping till båda klienterna med 0 % paketförlust](./bilder/Vagrant_ssh_hostname_ping.png)


