# Eerste Hulp Bij Oracleproblemen
Welkom op de EHBO (Eerst Hulp bij Oracleproblemen) pagina. Hier vind je een aantal vaak voorkomende problemen die kunnen voorkomen bij verbinden met de database en de oplossingen. In de titel staat steeds de foutcode en foutmelding die je van je client krijgt met daaronder de acties die je kan ondernemen om de fout te verhelpen.

Tip: als je mij contacteert i.v.m. problemen, vermeld dan in je mail welke stappen je al geprobeerd hebt om het op te lossen en probeer meteen zo veel mogelijk informatie te geven (eventuele foutmeldingen, screenshot van wat er mis gaat, ...). Dan kan ik des te sneller helpen.

## ORA-01017: invalid username/password; logon denied
Controleer of je gebruikersnaam en wachtwoord correct zijn.

Je gebruikersnaam is je achternaam, aan elkaar geschreven + de eerste letter van je voornaam (vb.: hambrouckw). Bij SQL*Plus komt hier de toevoeging "@orcl" bij (v.b.: hambrouckw@orcl).

Het standaardwachtwoord is ora (kleine letters).

Als je zeker bent dat je gebruikersnaam en wachtwoord klopt, kan het zijn dat je gebruiker nog niet bestaat in de databank. Stuur mij in dat geval een mail om je gebruiker aan te maken.

## ORA-01035: ORACLE only available to users with RESTRICTED SESSION privilege
Zie ORA-12514: Cannot connect to database.

## ORA-01109: database not open
Stuur mij een mail om dit te melden.

## ORA-12170: TNS:Connect timeout occurred
Controleer of je verbonden bent met internet. Als je niet op de campus bent: controleer of je verbonden bent met de VPN van de school.

## ORA-12514: TNS:listener does not currently know of service requested in connect descriptor
Controleer of je verbonden bent met internet. Als je niet op de campus bent: controleer of je verbonden bent met de VPN van de school.

Controleer of je connectiegegevens allemaal kloppen (controleer vooral of je Connection type: Service Name hebt gekozen en niet SID). Voor meer informatie, zie: verbinden met de schooldatabank

## ORA-12514: Cannot connect to database.
De database is momenteel niet bereikbaar wegens onderhoud. Dit kan een paar minuten tot enkele uren duren.

## ORA-16000: database or pluggable database open for read-only access
De database staat momenteel in alleen-lezen-modus wegens onderhoud. Je kan tijdelijk enkel data lezen, niet aanpassen. Dit kan een paar minuten tot enkele uren duren.

## ORA-28000: The account is locked
Tijdens een examen of toets worden reguliere database-accounts tijdelijk geblokkeerd. Zodra het examen voorbij is, worden ze z.s.m. gedeblokkeerd. Als er geen examen/toets aan de gang is en je krijgt deze boodschap, stuur mij dan een mail om je account te deblokkeren.

## ORA-28002: the password will expire within x days
Door je wachtwoord te veranderen, reset je de vervaldatum. Je kan je wachtwoord veranderen door middel van het ALTER USER statement (https://docs.oracle.com/en/database/oracle/oracle-database/21/sqlrf/ALTER-USER.html).

Concreet moet je volgend commando ingeven:\
`ALTER USER user IDENTIFIED BY password;`

Waarbij je user vervangt door je username en password door een wachtwoord. Je kan een nieuw wachtwoord kiezen, maar ook hetzelfde dat je nu hebt (ora).

