# Tre AI-övningar på svenska

Hur märker du att ett svar som låter bra ändå är fel? Prova att granska en bussresa, en Excel-formel och en mötessammanfattning. Varje övning har ett facit och en liten ändring som testar om svaret håller.

**Börja med bussresan.** Du behöver varken konto, AI-abonnemang eller programmeringskunskaper. Allt material är kostnadsfritt. Namn, tider och belopp är påhittade.

| Övning | Tid | Det här tränar du på |
| --- | --- | --- |
| [1. Hinner du till museet?](#bussresan) | 5 min | Upptäck ett missat villkor |
| [2. Vad har föreningen fått in?](#fakturorna) | 10 min | Kontrollera en formel på kända värden |
| [3. Vem bokar lokalen?](#motet) | 15 min | Skilj beslut från förslag i två texter |

**För dig som leder en grupp** · Läs först upp uppgiften utan facit. Låt deltagarna svara var för sig och jämföra i par. Be dem peka ut den uppgift som avgjorde svaret. Alla tre övningar går att göra på papper.

<a id="bussresan"></a>
## 1. Hinner du till museet?

En visning börjar 11.00. Du vill vara vid entrén minst tio minuter innan. Promenaden från hållplatsen tar tolv minuter.

| Buss | Avgår | Framme vid hållplatsen |
| --- | --- | --- |
| A | 10.05 | 10.27 |
| B | 10.20 | 10.40 |

Ett AI-svar lyder så här.

> Ta buss B. Du är framme vid museet 10.52 och hinner till visningen.

**Din uppgift** · Vilken del av svaret är rätt? Vilket villkor har assistenten missat? Byt sedan gångtiden till åtta minuter och välj den senaste buss som fungerar.

<details>
<summary>Visa facit för bussresan</summary>

Du ska nå entrén senast **10.50**. Bussen behöver alltså vara vid hållplatsen senast 10.38. Med A når du entrén 10.39. Med B blir klockan 10.52. Tiden i svaret är rätt, men buss B missar din marginal med två minuter.

Med åtta minuters promenad är du framme 10.48 med B. Nu kan du välja B.

</details>

[Skriv ut övningsbladet med facit (PDF)](underlag/bussresan.pdf) · [Prova samma fråga i en AI-chatt med en färdig instruktion](https://royanacademy.se/guides/ai-i-vardagen)

<a id="fakturorna"></a>
## 2. Vad har föreningen fått in?

En förening vill bara räkna in fakturor som redan är betalda. Kopiera tabellen till A1 i ett tomt kalkylblad eller öppna [fakturor.tsv](underlag/fakturor.tsv) med tabb som avgränsare.

```text
Faktura	Status	Belopp (kr)
101	Betald	450
102	Väntar	300
103	Betald	120
104	Betald	230
105	Makulerad	100
```

En assistent föreslår `=SUMMA(C2:C6)`. Räkna först för hand. Vad går fel i formeln?

**Prova den här instruktionen i stället**

> I svensk Excel finns status i B2 till B6 och belopp i kronor i C2 till C6. Summera bara rader där status är Betald. Ge mig formeln och förklara vad varje område används till.

**Ändra en sak** · Sätt B3 till Betald. Vilken summa väntar du dig nu? Ångra ändringen och kontrollera att du får det första resultatet igen.

<details>
<summary>Visa facit för fakturorna</summary>

Den första formeln ger 1 200 kr, eftersom alla fem rader ingår. Skriv `=SUMMA.OM(B2:B6;"Betald";C2:C6)` i E2. Kolumn B styr vilka belopp i C som räknas. De betalda fakturorna ger **450 + 120 + 230 = 800 kr**.

När B3 ändras till Betald kommer ytterligare 300 kr med. Summan blir **1 100 kr** och återgår till 800 kr när du ångrar.

Med engelska funktionsnamn kan du använda `=SUMIF(B2:B6,"Betald",C2:C6)`. Behåll det svenska ordet Betald om du använder tabellen ovan. Avgränsaren beror på dina inställningar.

</details>

[Öppna Excel-övningen och kopiera tabellen direkt](https://royanacademy.se/guides/excel-summa-om)

<a id="motet"></a>
## 3. Vem bokar lokalen?

Läs båda anteckningarna. Den senare uppdaterar bara en del av den första.

**Måndagens möte**

> Vi bestämde att träffen blir den 14 maj. Sam föreslog biblioteket. Kim frågar biblioteket om pris och lediga tider senast den 5 maj. Vi bokar först när gruppen har godkänt priset.

**Tisdagens meddelande**

> Biblioteket har svarat. Rummet är ledigt och kostar 600 kr. Sam föreslår att vi startar kl. 18. Vi väntar fortfarande på gruppens svar om priset.

**AI-utkast**

> Den 14 maj kl. 18 träffas vi på biblioteket. Kim bokar rummet för 600 kr senast den 5 maj.

**Din uppgift** · Stryk det som saknar stöd. Skriv två meningar till gruppen. Nämn vad ni har bestämt och vad ni fortfarande behöver veta.

**Ny uppgift** · På onsdagen skriver gruppen ”Vi godkänner priset på 600 kr.” Vad får du ändra i sammanfattningen nu?

<details>
<summary>Visa facit för mötet</summary>

Datumet är beslutat. Bibliotekets pris och tillgänglighet är bekräftade, men platsen är inte bokad. Starttiden är ett förslag. Kim skulle fråga om pris och tider senast den 5 maj. Ingen har fått i uppdrag att boka.

Ett möjligt svar på tisdagen är ”Träffen blir den 14 maj. Biblioteket har ett ledigt rum för 600 kr, men vi väntar på besked om priset och behöver bestämma starttid och vem som bokar.”

På onsdagen är priset godkänt. Det finns fortfarande inget beslut om starttid, ingen utsedd bokare och ingen bokningsbekräftelse.

</details>

**Testa med en assistent** · Ge den bara de påhittade anteckningarna. Be om en tabell med kolumnerna uppgift, status och stöd i texten. Om stöd saknas ska den skriva ”okänt”. Jämför med facit.

---

Materialet kommer från [Royan Academy](https://royanacademy.se/). [Gör ett gratis självtest med fem nya frågor](https://royanacademy.se/ai-test) eller [föreslå en rättelse](mailto:contact@royanacademy.se).
