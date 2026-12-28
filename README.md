Examination – Databaser: Case A – Djurkliniken Tassen
Detta projekt är en relationsdatabas i SQL Server (dbo) för Djurkliniken Tassen. Målet med databasen är att ersätta manuella anteckningar och lösa listor med en säker, normaliserad databas (3NF) och rollbaserad behörighet som håller ordning på ägare, djur, veterinärer, specialiteter, behandlingar, besök och journalanteckningar.
 
Snabbmeny
1. Hur man kör SQL-skripten
2. Slutligt ER-diagram och kort om tabellerna
3. Ändringar och antaganden efter muntlig redovisning
4. Säkerhet och personuppgifter
5. Reflektion (VG)
1. Hur man kör SQL-skripten
01_create.sql – Skapar databasen och alla 9 normaliserade tabeller (3NF), nycklar och regler (idempotent).
02_seed.sql – Lägger in start- och testdata i alla tabeller (idempotent).
03_queries.sql – Kör 6 SQL-frågor som svarar på uppgiftens frågor (JOIN, NULL-filter, sortering och summering).
04_security.sql – Skapar roller och behörigheter (Roll_Reception, Roll_Veterinar), inklusive DENY på journalanteckningar för receptionen.
2. Slutligt ER-diagram och kort om tabellerna
Databasen består av 9 tabeller i 3NF:
 
Agare – Sparar djurägare och kontaktuppgifter.
Djur – Sparar patienter, djurslag, koppling till ägare samt chipmärkning (ArChipmarket, Chipnummer).
Veterinar – Sparar klinikens veterinärer och grunduppgifter.
Specialitet – Sparar medicinska specialiteter.
VeterinarSpecialitet – Kopplingstabell mellan veterinärer och deras specialiteter.
Behandling – Sparar behandlingstyper och Standardpris.
Besok – Sparar bokade och genomförda besök, datum/tid (BesoksdatumTid), status, djur och veterinär.
BesokBehandling – Kopplingstabell mellan besök och utförda behandlingar, inklusive PrisVidBesok.
Journalanteckning – Fristående tabell för journalanteckningar kopplad till Besok och Veterinar med automatisk tidsstämpel (SkapadDatum).
3. Ändringar och antaganden efter muntlig redovisning
Komplettering efter muntlig redovisning (Journalanteckning)
I samband med den muntliga redovisningen och genomgången av modellen valde jag att bryta ut Journalanteckning till en egen tabell i stället för att behålla den i Besok.
 
Så löste jag det: En fristående tabell Journalanteckning kopplad till Besok och Veterinar med SkapadDatum. Det gör att jag slipper tomma NULL-värden vid framtida bokningar och kan spara flera anteckningar per besök med tydlig spårbarhet.
Behörighetsstyrning: En egen tabell gör det enkelt att med DENY blockera receptionen från journalanteckningar utan att hindra dem från att hantera bokningar.
Övriga antaganden
Historisk prissättning: PrisVidBesok sparas i BesokBehandling så att äldre kvitton och summeringar inte ändras retroaktivt om Behandling.Standardpris uppdateras i framtiden.
4. Säkerhet och personuppgifter
Känsliga uppgifter i databasen
Tabeller med kunduppgifter, patientdata och journaler ska inte vara öppna för alla:
 
Roll_Reception – Behöver se ägar-, djur- och bokningsuppgifter för att kunna ta emot kunder och boka tider, men nekas åtkomst (DENY) till Journalanteckning.
Roll_Veterinar – Har tillgång till medicinsk information och Journalanteckning för att kunna dokumentera och följa upp behandlingar.
Skydda lösenord i applikationen
Lösenord och anslutningssträngar ska aldrig skrivas direkt i programkoden eller laddas upp till GitHub. Istället ska de ligga i en separat miljövariabel eller i en lokal .env-fil som läggs i .gitignore.
 
Förhindra SQL-injektion
För att stoppa SQL-injektion ska applikationen alltid använda parametriserade frågor (Prepared Statements) när data skickas till databasen, i stället för att klistra ihop textsträngar direkt i SQL-frågan.
 
5. Reflektion (VG)
Jag har byggt en databas för Djurkliniken Tassen med fyra fungerande, idempotenta SQL-filer, normalisering till 3NF och rollbaserad säkerhet som uppfyller kraven för uppgiften. Vid genomgången av modellen justerade jag strukturen genom att bryta ut Journalanteckning till en egen tabell i stället för att lägga texten direkt i Besok. Det var ett medvetet designval där ett alternativ hade varit att ha en textkolumn i Besok, men en egen tabell gör att jag slipper tomma NULL-värden vid framtida bokningar, kan spara flera anteckningar per besök med datum (SkapadDatum) och ansvarig veterinär (VeterinarID), samt kan blockera receptionen från journalerna med DENY utan att hindra dem från att hantera bokningar. Ett annat viktigt designval var att spara PrisVidBesok i BesokBehandling i stället för att alltid hämta priset direkt från Behandling.Standardpris, så att historiska kvitton och summeringar inte ändras retroaktivt om kliniken justerar sina priser i framtiden. Samtidigt ser jag vissa risker med min lösning: alla i Roll_Veterinar har idag UPDATE-rättighet på hela Journalanteckning-tabellen, vilket innebär en risk att äldre anteckningar skrivs över av misstag. Det saknas även en databasregel i dbo.Djur som tvingar fram ett värde i Chipnummer när ArChipmarket är 1, och utan riktade index kan prestandan påverkas när datamängden växer. Om jag skulle bygga vidare på databasen skulle jag därför låsa signerade journalanteckningar så att man bara kan lägga till nya i stället för att ändra gamla, lägga till CHECK-begränsningar för både chipnummer och giltiga statusvärden i Besok, samt skapa index på vanliga sökfält som BesoksdatumTid.
