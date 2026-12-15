# Reflektioner – CorpIT Fildelare

## Val av arbetsordning

Jag valde att börja med uppgift 2 eftersom jag ändå behöver en server och två klienter när jag ska konfigurera NFS i uppgift 1.
Genom att skapa maskinerna med Vagrant kan jag testa att nätverket fungerar och sedan använda samma maskiner för fildelningen.
Jag arbetar i Warp med Git Bash och redigerar filerna i Vim, som jag är van vid sedan tidigare.

## Vad jag lärde mig av uppgift 1

Jag har lärt mig hur man exporterar en katalog på en NFS-server och hur man sedan monterar den på klienterna.

Jag har också lärt mig att man kan konfigurera monteringen i `/etc/fstab` för att den ska ske automatiskt även efter en omstart.

## Vad jag lärde mig av uppgift 2

Om jag hade gjort detta manuellt i VirtualBox hade jag skapat en server och en klient, klonat klienten och sedan ändrat bland annat värdnamn och IP-adress för att göra det unikt.

Fördelen med Vagrant och att kunna spinna upp maskinerna med hjälp av att konfigurera en `Vagrantfile` är att det går snabbare.
Men också att det är väldigt tydligt att skriva in i koden vad som är gemensamt för alla tre maskiner, som minne och antal processorer, och vad som behöver vara unikt för varje maskin, som värdnamn och ip-adress.

Jag såg också att `vagrant status` och `ping` ger svar på två frågor som krävs för att kunna gå vidare med NFS.
Statusen visar att maskinerna är igång och fungerar medan pingtestet även ger svar på att servern och klienterna kan nå varandra på nätverket.

## Svårigheter och felsökning

En svårighet jag stötte på var att jag inte kunde skapa filer från klienterna trots att katalogen var monterad med läs- och skrivbehörighet (`rw`).
Jag lärde mig då att jag även behöver ta hänsyn till katalogens behörigheter i Linux.Problemet löstes genom att ändra ägare på katalogen från `root` till `vagrant` med hjälp av kommandot `chown`.

I en företagsmiljö hade jag istället kunnat behålla `root` som ägare och administrera användarnas behörigheter genom grupper.
Det hade underlättat administrationen när anställda behöver få eller fråntas åtkomst till den delade katalogen.

## Användning av LLM

Jag har använt LLM/ChatGPT som ett hjälpmedel för att snabbt hitta Linuxkommandon och minska risken för syntaxfel.
Jag har även använt ChatGPT som bollplank vid felsökning av skrivbehörigheter efter en lyckad export och montering av den delade katalogen.
