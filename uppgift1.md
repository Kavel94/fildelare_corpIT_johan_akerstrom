# Uppgift 1 – Intern fildelning med NFS

## Utgångsläge

Jag använde de tre virtuella maskinerna från [uppgift 2](./uppgift2.md).
Maskinen `nfs-server-iac` ska dela en katalog som båda klienterna kan läsa och skriva i.
I uppgift 2 verifierade jag att maskinerna fungerade och att de kunde nå varandra på nätverket.

## Förberedelse av NFS-servern

Från repots rotmapp på min Windows-dator anslöt jag till servern med `vagrant ssh nfs-server-iac`.
Inne på servern körde jag `sudo dnf install nfs-utils` för att se till att NFS-verktygen (Network File System) fanns installerade.

Jag valde `/srv/nfs/corpIT_Fildelare` som plats för de gemensamma filerna eftersom katalogen ska användas av serverns fildelningstjänst.
srv står för service och om jag har förstått och lärt mig rätt används `/srv` för data som datorn tillhandahåller genom en tjänst.
I den här labben är NFS tjänsten och filerna som klienterna ska komma åt är tjänstens data. Därför kändes det som en logisk directory.

Jag skapade katalogen med `sudo mkdir -p /srv/nfs/corpIT_Fildelare` och kontrollerade med `ls -ld /srv/nfs/corpIT_Fildelare` att den fanns.
Kommandot visar även katalogens ägare, grupp och rättigheter.

## Dela ut mappen från NFS-servern

På servern gick jag till `/etc` och öppnade filen `exports` med `sudo vi exports`. Filen var tom. Jag lade till följande rad för att dela utmappen till mina två klienter:

`/srv/nfs/corpIT_Fildelare 192.168.56.50(rw,sync,root_squash) 192.168.56.51(rw,sync,root_squash)`

Jag angav klienternas privata IP-adresser för att begränsa delningen till de två maskinerna.
Alternativet `rw` tillåter både läsning och skrivning via NFS.
Mappens Linux-behörigheter styr sedan vilka användare som får skapa filer i den.

När jag hade sparat filen `/etc/exports` startade jag NFS-tjänsten och aktiverade den vid uppstart.
`sudo systemctl enable --now nfs-server`

Jag körde `sudo exportfs -ra` för att läsa in ändringarna i `/etc/exports`. 
Därefter kontrollerade jag med `sudo exportfs -v` att mappen delades ut till båda klienternas IP-adresser.

## Montera delningen på klienterna

På varje klient skapade jag katalogen `/mnt/corpIT_Fildelare` som monteringspunkt för serverns NFS-delning. Jag valde `/mnt` eftersom det ären vanlig plats i Linux för filsystem som monteras manuellt.

Jag behövde också installera `nfs-utils` på båda klienterna.

Sen körde jag `sudo mount -t nfs 192.168.56.10:/srv/nfs/corpIT_Fildelare /mnt/corpIT_Fildelare` för att montera delningen på klienterna.
Jag körde samma monteringskommando på båda klienterna eftersom båda ska ansluta till samma katalog på NFS-servern:

Sen kunde jag kontrollera monteringen med `findmnt --mountpoint /mnt/corpIT_Fildelare`.
Utskriften visade att klientens lokala monteringspunkt var kopplad till `192.168.56.10:/srv/nfs/corpIT_Fildelare` på servern.

Även här blev det tjohoo, success! :)

## Felsökning av skrivbehörighet

När jag försökte skapa filen `testdokument.txt` från klient 2 fick jag felmeddelandet `Permission denied`.
Med `findmnt --mountpoint /mnt/corpIT_Fildelare` såg jag att monteringen innehåller rw som innebär att NFS tillåter skrivning.
Däremot behöver användarkontot `vagrant` också skrivbehörighet i katalogen på servern.

I det här fallet löste jag problemet enkelt tack vare att jag använder kontot `vagrant` på alla tre maskiner.
Då kunde jag köra `sudo chown vagrant /srv/nfs/corpIT_Fildelare` på servern. Där `chown`= change owner.

På ett riktigt företag hade jag kunnat behålla `root` som ägare av mappen. I `/etc/exports` hade jag angett vilka datorer som får 
ansluta till delningen, precis som jag har gjort nu i labben med klienternas IP-adresser.

För att styra vilka anställda som får skapa filer hade jag kunnat ge en grupp skrivbehörighet till mappen på servern.
Varje anställds användarkonto som ska ha behörighet läggs då till i gruppen. 
Då går det att logga in med ett eget konto och skriva i mappen från en godkänd dator.

## Bilagor och användbara källor'

Jag har sökt information för hur jag skulle konfigurera serverns export konfigurationsfil `/etc/exports` samt hur jag ska montera delningen på klienterna här:

[https://introserv.com/tutorials/setting-up-an-nfs-server-on-linux-to-share-directory-via-nfs/](https://introserv.com/tutorials/setting-up-an-nfs-server-on-linux-to-share-directory-via-nfs/)

[https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/5/html/deployment_guide/s1-nfs-server-config-exports](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/5/html/deployment_guide/s1-nfs-server-config-exports)




