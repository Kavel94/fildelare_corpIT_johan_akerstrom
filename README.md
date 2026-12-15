# Fildelaren – CorpIT

## Bakgrund och syfte
Företaget CorpIT har valt att fasa ut Microsofts produkter för att öka sin IT-suveränitet. 
Som en del av detta arbete vill företaget ersätta OneDrive med en intern lösning för fildelning.

Syftet med denna laboration är att sätta upp en intern fildelning med hjälp av Oracle Linux och NFS.

## Infrastruktur
Med hjälp av Vagrant och VirtualBox har jag skapat tre virtuella maskiner med Oracle Linux 10.

|       Värdnamn    |       IP-adress   |  Funktion     |
|-------------------|-------------------|---------------|
|   nfs-server-iac  |	192.168.56.10   |  NFS-server   |
|   nfs-client-iac  |	192.168.56.50   |  NFS-klient   |
|   nfs-client2-iac |	192.168.56.51   |  NFS-klient   |

Skärmbilden nedan visar att maskinerna är skapade och aktiva/Running.

![De tre virtuella maskinerna i VirtualBox](./bilder/vagrant_status.png)

## Fildelning med NFS

På servern har jag skapat en delad katalog som båda klienterna har läs- och skrivbehörighet till.
*  Serverns katalog  `/srv/nfs/corpIT_Fildelare`
*  Klienternas monteringspunkt  `/mnt/corpIT_Fildelare`

Nedan visas vilka klienter som servern exporterar den delade katalogen till samt hur båda klienterna har monterat katalogen via NFS.

### Server

![exportfs](./bilder/exportfs.png)

### Klient 1

![findmnt](./bilder/findmnt_client1.png)
        
### Klient 2

![findmnt](./bilder/findmnt_client2.png)

Filer som skapas från någon av maskinerna blir tillgängliga och redigerbara på samtliga tre maskiner.

## Dokumentation
För en mer detaljerad beskrivning av hur jag har genomfört respektive uppgift, se nedanstående dokumentation.

- [Uppgift 1 – NSF - Sätt upp intern Fildelning](uppgift1.md)
- [Uppgift 2 – Spinna upp VM:s med Vagrant](uppgift2.md)
