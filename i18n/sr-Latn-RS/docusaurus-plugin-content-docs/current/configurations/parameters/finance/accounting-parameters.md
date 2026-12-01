---
title: Računovodstveni parametri (knjiženja)
sidebar_position: 2
---

:::tip[Fast Start]
Na ovu tabelu primenjuje se postupak [**Fast Start**](/docs/guide/fast-start).

Ako konfiguraciju želite da sprovedete ručno, potrebno je da pratite kontrolnu listu na povezanoj stranici.
:::

Obrazac Računovodstveni parametri omogućava definisanje različitih parametara upravljanja **za svaku odabranu poslovnu godinu**.

:::tip VAŽNO
Za **svaku poslovnu godinu** mora da postoji zapis koji sadrži različite detaljne parametre. Zato je **svaku novu godinu** potrebno inicijalizovati kreiranjem novog zapisa parametara pomoću dugmeta **Novo**.

Prilikom kreiranja novog zapisa parametara program pita da li želite da kreirate i [**ostale brojače za novu godinu**](/docs/configurations/utility/new-year-counter-generation).
:::

#### Posebna dugmad

> **Sačuvaj:** čuvanje podešavanja za odabranu godinu.

> **Unos konta:** služi za unos konta u tabelu Popis konta kupaca/dobavljača. Ovo podešavanje omogućava automatsku zamenu opšteg konta iz računovodstvenog šablona analitičkim kontom nosioca poreskog dokumenta, kao i blokiranje ili upozoravanje na nekompatibilna konta.

> **Izbriši konto:** služi za brisanje prethodno unetih konta.

> **Poništi konačne štampe:** služi za poništavanje konačnih štampi dnevnika knjiženja. Nakon poništavanja konačne štampe korisnik mora da resetuje odgovarajući brojač, koji odgovara polju ***Datum poslednje štampe dnevnika knjiženja*** u odeljku ***Podaci o godini***. Ovo polje sastoji se od tri polja koja sadrže datum, poslednji red i poslednju stranicu konačne štampe.

> **Poništi knjigu osnovnih sredstava:** služi za poništavanje konačnih štampi knjige osnovnih sredstava. Nakon poništavanja konačne štampe korisnik mora da resetuje brojač stranica koji odgovara polju ***Poslednja odštampana stranica knjige osnovnih sredstava*** u odeljku ***Podaci o godini***.

> **Pomeri nagore:** pomera odabrani red nagore unutar tabele „Predloženi centri troška / centri prihoda”, čime mu dodeljuje viši prioritet.

> **Pomeri nadole:** pomera odabrani red nadole unutar tabele „Predloženi centri troška / centri prihoda”, čime mu dodeljuje niži prioritet.

## **1. Opšte**

### 1.1 Podaci o godini

- **(Početak/Kraj) poslovne godine:** Definiše raspon datuma knjiženja za odabranu poslovnu godinu. Svako računovodstveno knjiženje, na osnovu provera prethodno navedenih polja, svrstava se u poslovnu godinu kojoj pripada prema tim datumima. Rasponi ne smeju da se preklapaju između različitih poslovnih godina.

- **(Početak/Kraj) perioda obračuna:** Neobavezna polja čiji se unos preporučuje. Definišu raspon datuma obračuna koji se može obrađivati u okviru knjiženja odabrane poslovne godine.

- **(Početak/Kraj) perioda unosa:** Obavezna polja koja definišu raspon datuma dokumenta koji se može obrađivati u okviru knjiženja odabrane poslovne godine.

- **Zatvaranje prethodne poslovne godine:** Definiše datum zatvaranja prethodne poslovne godine.

- **Datum poslednje štampe dnevnika knjiženja:** Čuva poslednji datum konačne štampe za tekuću poslovnu godinu. Prilikom otvaranja nove poslovne godine ovaj datum mora da odgovara datumu zatvaranja prethodne poslovne godine.

- **Saldo duguje/potražuje:** Čuva poslednja stanja duguje/potražuje dnevnika knjiženja odabrane poslovne godine koja su konačno odštampana. Prilikom kreiranja nove poslovne godine ova polja moraju da budu postavljena na nulu.

- **Datum / Poslednji red / Poslednja odštampana stranica dnevnika knjiženja:** Čuva datum, poslednju stranicu i poslednji red konačne štampe dnevnika knjiženja odabrane poslovne godine. Prilikom kreiranja nove poslovne godine ovo polje mora da bude postavljeno na nulu.

- **Poslednja odštampana stranica knjige osnovnih sredstava:** Čuva broj poslednje stranice konačne štampe knjige osnovnih sredstava za odabranu poslovnu godinu. Prilikom kreiranja nove poslovne godine ovo polje mora da bude postavljeno na nulu.

- **Računovodstveni šablon za otvaranje i zatvaranje konta:** Ova dva neobavezna polja omogućavaju unapred definisanje računovodstvenih šablona koji će se koristiti u postupcima zatvaranja i otvaranja konta.

- **Procenat srazmernog odbitka (pro-rata):** Polje omogućava postavljanje procentualne vrednosti srazmernog odbitka (pro-rata) koja važi za odabranu poslovnu godinu. Ako se ova opcija ne koristi, ostavite polje praznim ili postavite vrednost na 100%.

:::tip[Info]
Upravljanje srazmernim odbitkom (pro-rata) može se sprovoditi i na drugi način, umesto putem ovog jedinstvenog polja koje važi za sve PDV registre. Moguće ga je konfigurisati zasebno za svaki PDV registar, čime se podržava i upravljanje sa više delatnosti za potrebe PDV-a koje imaju različite procente srazmernog odbitka. Pogledajte [**PDV registri**](/docs/configurations/tables/finance/vat-books) i [**Tip delatnosti PDV-a**](/docs/configurations/tables/finance/vat-activity-type).
:::

- **Tip knjiženja PDV-a:** Polje omogućava definisanje podrazumevanog tipa knjiženja stopa PDV-a na različitim analitičkim kontima kontnog plana.

- **Mesečno zatvaranje:** Ako je aktivirano, menja način rada postupka *Automatsko zatvaranje konta* kako bi ga bilo moguće izvršavati na mesečnom nivou, što je propisano u nekim inostranim lokalizacijama (naročito u istočnoj Evropi). **Ovo podešavanje se ne preporučuje za Italiju.**

:::danger[Pažnja]
Ova oznaka mora biti deaktivirana za uobičajeno računovodstvo u Italiji. Ako se aktivira (na primer, slučajno), osim određenih razlika u obrascu za izvršavanje zatvaranja konta, neće biti moguće izračunavati i obrađivati vremenska razgraničenja u obrascu *Korektivna knjiženja*.
:::

- **Upravljanje provizijama:** Aktivira funkcionalnosti za upravljanje obračunom provizija agenata u modulu Administracija.

- **Faktor revalorizacije:** Označava faktor povećanja vrednosti osnovnih sredstava iz godine u godinu za potrebe amortizacije. Obračun se sprovodi posebno u modulu Kontroling, a ostali detalji obrađuju se na kartici *Amortizacija za kontroling* unutar kartice osnovnog sredstva. Ovo podešavanje koristi se i u obrascu [*Kategorije osnovnih sredstava za kontroling*](/docs/configurations/tables/controlling/analytical-accounting/controlling-asset-categories).

  **PRIMER:** Ako se unese vrednost 1.1, vrednost osnovnog sredstva koja služi kao osnovica za amortizaciju povećavaće se svake godine za 10%. Tako će osnovno sredstvo početne vrednosti 1000 u godini x+1 imati vrednost 1.100, a u godini x+2 dodatno će se povećati za novi iznos prema istoj logici.

- **Poreski režim:** Opšti podatak koji je potrebno popuniti radi upravljanja svim automatizovanim postupcima i referencama povezanim sa oporezivanjem i elektronskim fakturisanjem.

- **Promet:** Koristi se za obračun određenih pokazatelja u okviru funkcionalnosti izveštavanja o finansijskom stanju, čija je svrha sprečavanje poslovnih kriza.

- **Obračun PDV-a:** Postavlja učestalost periodičnih obračuna PDV-a. Oznake se međusobno isključuju. Dve glavne opcije odnose se na mesečnu ili tromesečnu učestalost, u zavisnosti od ostvarenog prometa (pogledajte propise o PDV-u), dok se treća odnosi na subjekte koji su po svojoj prirodi tromesečni obveznici, u skladu sa posebnim režimom iz člana 74. DPR-a 633/72.

- **Minimalni iznos obaveze za uplatu PDV-a:** Predstavlja iznos (koji se može menjati u zavisnosti od propisa o PDV-u) ispod kojeg eventualna obaveza utvrđena periodičnim obračunom PDV-a ne mora da se izmiri. Ovo polje utiče na štampe periodičnog obračuna i obradu tromesečne prijave (Li.Pe.).

- **Tip zaokruživanja PDV-a:** Određuje zaokruživanje PDV-a uvek naviše, izborom opcije „Lire” ili prema logici za evro.

- **PDV registri:** Definiše da li će se PDV registri štampati prema datumu knjiženja ili datumu obračuna PDV-a unutar odabranog perioda. Za korisnike koji ne primenjuju mogućnost odloženog fakturisanja do 15. dana sledećeg meseca, rezultat je isti.

- **Datum obračuna limita jednak je:** Definiše da li datum obračuna limita koji se dodeljuje PDV kretanjima sa stopom povezanom sa limitom treba da bude određen prema datumu knjiženja ili datumu dokumenta.

- **Numerisanje:** Omogućava povezivanje svakog odabranog godišta sa brojačem za konačna računovodstvena knjiženja i knjiženja u statusu „privremeno”. Ovo je korisno u slučaju povremenih promena pravila numerisanja, umesto fiksnog definisanja brojača u tabeli [Numerisanje računovodstvenih knjiženja](/docs/configurations/tables/fluentis-numerations).

  Ako numerisanje nije postavljeno u ovom obrascu, sistem će ga podrazumevano potražiti u tabeli *Numerisanje računovodstvenih knjiženja*.

  Podešavanje brojača za konačna i privremena knjiženja dostupno je i unutar svakog pojedinačnog računovodstvenog šablona (radi razlikovanja numerisanja za svaku vrstu knjiženja, kako to zahtevaju neke inostrane lokalizacije, naročito francuska), i to **[ *u zaglavlju računovodstvenog šablona* ](/docs/configurations/tables/finance/ledger-records-templates/insert-ledger-records-templates)**.

  Ako brojač nije postavljen u računovodstvenom šablonu, podrazumevano će se koristiti onaj koji je definisan u ovom obrascu opštih parametara. Ako brojač nije definisan ni ovde, koristiće se, kao što je prethodno navedeno, onaj iz opšte tabele.

- **Samoizdavanje fakture:** Odeljak sadrži parametre za kreiranje samoizdate fakture iz računovodstvenih knjiženja radi slanja podataka o nabavkama u SdI. [**Pogledajte posebne parametre**](/docs/finance-area/e-invoice/auto-invoice/parameters).

- **Intrastat:** Odeljak sadrži nekoliko polja povezanih sa obradom i izvozom Intrastat obrazaca.

- **Prikaži detalje o prirodi transakcije:** Nedavnom izmenom propisa uvedena je dodatna razrada polja prirode transakcije, koja se može prikazati aktiviranjem ove oznake. (Napominjemo da ovo detaljno polje popunjavaju subjekti koji tokom godine premaše prag od 20 miliona evra za isporuke iskazane u obrascu Intra 1 bis ili nabavke iskazane u obrascu Intra 2 bis.) Za detalje o šifriranju nove kolone B koja se odnosi na razradu prirode transakcije pogledajte uputstva nadležnog ministarstva.

- **Identifikaciona oznaka ovlašćenog korisnika:** U ovom polju moguće je definisati oznaku koja će se koristiti u nazivu izvezene datoteke sa spiskovima (navedena je i u zaglavlju zapisa praćenja) za potrebe slanja datoteka putem kanala Entratel.

- **Učestalost Intrastat prijava – nabavka/prodaja:** Padajući meniji omogućavaju postavljanje mesečne ili tromesečne učestalosti, zasebno za nabavku i prodaju. U zavisnosti od odabrane učestalosti, u skladu sa propisima, zahteva se viši ili niži nivo detalja pri unosu podataka.

  **NAPOMENA:** Trenutno je tromesečna učestalost za nabavku ukinuta.

- **PDV na razliku u ceni:** U ovom odeljku unose se posebni parametri za upravljanje funkcionalnostima povezanim sa posebnim postupkom oporezivanja marže.

  Za detalje pogledajte [**ovde**](/docs/finance-area/particular-cases/VAT_regime-del-maine).

  ### 1.2 Popis konta kupaca/dobavljača

- **Povezivanje** tipova konta kupaca, dobavljača, banaka i agenata sa odgovarajućim kontima (sintetičkim kontima bez šifre analitičkog konta), koje je potrebno sprovesti u ovoj tabeli, iako nije obavezno, **<u>izričito se preporučuje</u>** kako bi se omogućilo funkcionisanje različitih automatizovanih postupaka unutar ERP sistema.

  Posebno izdvajamo dva slučaja:

  1. Nakon kreiranja kontakta u šifarniku, prilikom dodeljivanja tipa konta i naknadnog unosa detalja u šifarnik, ovaj parametar omogućava automatsko kreiranje novog analitičkog konta namenjenog odgovarajućem kupcu, dobavljaču, agentu ili banci, kao i njegovo smeštanje pod odgovarajuće sintetičko konto. Bez ovog povezivanja dodelu bi trebalo uneti ručno.

  2. Unutar računovodstvenih šablona, naročito onih za knjiženje faktura, šema knjiženja koja sadrži određeno sintetičko konto omogućava da se putem navedenog povezivanja proveri da li se u knjiženju koristi odgovarajuće konto iz šifarnika (na primer, konto dobavljača pri knjiženju nabavke umesto istoimenog konta koje pripada tipu kupca). U zavisnosti od podešavanja odgovarajućeg bezbednosnog parametra u računovodstvenom šablonu, unos se može i blokirati.

  **PAŽNJA:** Ovo podešavanje omogućava automatsku zamenu opšteg konta iz računovodstvenog šablona analitičkim kontom nosioca poreskog dokumenta. Zato, ako podešavanje nije definisano, automatizovani postupci računovodstvenih šablona neće ispravno funkcionisati, što će onemogućiti automatsko knjiženje faktura.

### 1.3 Predlaganje centara troška/centara prihoda prema: {#center-proposal}

Odeljak definiše logički redosled određivanja računovodstvenih vrednosti centara troška/centara prihoda.

Kriterijumi dostupni u ovom odeljku mogu se pomerati pomoću dugmadi *Pomeri nagore* / *Pomeri nadole* na traci menija, kako bi se odredio prioritet njihovog čitanja. Čitanje se uvek odvija odozgo nadole: prvo se proverava prvi kriterijum sa spiska, a ako se ne pronađe centar troška (CDC), prelazi se na drugi i tako dalje.

**<u>NAPOMENA:</u>** Trenutno se kriterijum *Industrijski trošak* smatra zastarelim, pa će se podaci prvenstveno preuzimati iz kontnog plana ili šifarnika kupaca.

## **2. Konta**

Na ovoj kartici detaljno se definišu konta iz kontnog plana koja će se koristiti u različitim automatskim postupcima knjiženja koje izvršava ERP sistem.

### Grupa PDV konta

- **Analitički konto ulaznog PDV-a**: omogućava postavljanje analitičkog konta koji će biti predložen pri automatskom knjiženju prenosa PDV-a prilikom konačne štampe periodičnog obračuna PDV-a.
- **Analitički konto izlaznog PDV-a**: omogućava postavljanje analitičkog konta koji će biti predložen pri automatskom knjiženju prenosa PDV-a prilikom konačne štampe periodičnog obračuna PDV-a.
- **Obaveze prema državi**: omogućava postavljanje analitičkog konta koji će biti predložen pri automatskom knjiženju prenosa PDV-a prilikom konačne štampe periodičnog obračuna PDV-a.
- **Potraživanja od države**: omogućava postavljanje analitičkog konta potraživanja od države koji će biti predložen pri automatskom knjiženju prenosa PDV-a prilikom konačne štampe periodičnog obračuna PDV-a.
- **Trošak neodbitnog PDV-a zbog srazmernog odbitka (pro-rata):** omogućava postavljanje konta troška na koji će se automatski knjižiti deo neodbitnog PDV-a nastao zbog primene srazmernog odbitka PDV-a (pro-rata) prilikom periodičnog obračuna.
- **Protivstavka kamata na tromesečni obračun PDV-a:** omogućava automatizaciju knjiženja kamata na obaveze nastale zbog tromesečnog obračuna PDV-a, unosom željenog konta protivstavke (troška).

### Grupa završnih konta

- **Početno stanje bilansa:** omogućava postavljanje analitičkog konta koji će biti predložen za automatsko otvaranje konta.
- **Dobit tekuće poslovne godine:** omogućava postavljanje analitičkog konta koji će biti predložen za automatsko zatvaranje/otvaranje konta.
- **Gubitak tekuće poslovne godine:** omogućava postavljanje analitičkog konta koji će biti predložen za automatsko zatvaranje/otvaranje konta.
- **Dobit prethodne poslovne godine:** omogućava postavljanje analitičkog konta koji će biti predložen za automatsko zatvaranje/otvaranje konta.
- **Gubitak prethodne poslovne godine:** omogućava postavljanje analitičkog konta koji će biti predložen za automatsko zatvaranje/otvaranje konta.
- **Račun dobiti i gubitka:** omogućava postavljanje analitičkog konta koji će biti predložen za automatsko zatvaranje konta.

### Grupa vanrednih konta

- **Kapitalni gubici:** omogućava postavljanje analitičkog konta koje će se koristiti za evidentiranje negativnih finansijskih razlika nastalih prodajom osnovnih sredstava.
- **Kapitalni dobici:** omogućava postavljanje analitičkog konta koje će se koristiti za evidentiranje pozitivnih finansijskih razlika nastalih prodajom osnovnih sredstava.
- **Vanredni prihodi:** omogućava postavljanje analitičkog konta koje će se koristiti za evidentiranje vanrednih prihoda (koristi se i pri upravljanju popustima i odobrenjima).
- **Vanredni rashodi:** omogućava postavljanje analitičkog konta koje će se koristiti za evidentiranje vanrednih rashoda (koristi se i pri upravljanju popustima i odobrenjima).
- **Vanredni dobici:** omogućava postavljanje analitičkog konta koje će se koristiti za evidentiranje vanrednih dobitaka.
- **Vanredni gubici:** omogućava postavljanje analitičkog konta koje će se koristiti za evidentiranje vanrednih gubitaka.

### Ostala polja za konta

- **Konto naplaćenih iznosa:** omogućava postavljanje analitičkog konta fiktivnog kupca za bilansno evidentiranje naplaćenih iznosa.
- **Protivstavka naplaćenih iznosa:** aktivno je ako je prethodno polje Konto naplaćenih iznosa aktivirano. Omogućava postavljanje analitičkog konta protivstavke za evidentiranje prihoda od naplaćenih iznosa koji se raspoređuju.
- **Stopa PDV-a za naplaćene iznose:** aktivno je ako je prethodno polje Konto naplaćenih iznosa aktivirano. Omogućava postavljanje stope PDV-a za evidentiranje naplaćenih iznosa koji se raspoređuju.

- **Fakture za primanje:** omogućava postavljanje opšteg analitičkog konta koji će se koristiti u postupku „Knjiženje faktura za primanje” u modulu „Nabavne fakture” ili pri knjiženju nabavnih faktura određenog [tipa](/docs/configurations/tables/purchase/purchase-invoices-type) koji predviđa upravljanje obračunskim periodom.

- **Fakture za izdavanje:** omogućava postavljanje opšteg analitičkog konta koji će se koristiti pri knjiženju prodajnih faktura određenog [tipa](/docs/configurations/tables/sales/invoices-type) koji predviđa upravljanje obračunskim periodom.

- **Knjižna odobrenja za primanje:** omogućava postavljanje opšteg analitičkog konta koji će se koristiti u postupku „Knjiženje faktura za primanje” u modulu „Nabavne fakture” ili pri knjiženju knjižnih odobrenja primljenih od dobavljača određenog [tipa](/docs/configurations/tables/purchase/purchase-invoices-type) koji predviđa upravljanje obračunskim periodom.

- **Knjižna odobrenja za izdavanje:** omogućava postavljanje opšteg analitičkog konta koji će se koristiti pri knjiženju knjižnih odobrenja izdatih kupcima određenog [tipa](/docs/configurations/tables/sales/invoices-type) koji predviđa upravljanje obračunskim periodom.

- **Aktivna vremenska razgraničenja:** omogućava postavljanje opšteg analitičkog konta koji će se koristiti u postupku automatskih korekcija u modulu „Međugodišnja zatvaranja”.

- **Aktivna obračunata razgraničenja:** omogućava postavljanje opšteg analitičkog konta koji će se koristiti u postupku automatskih korekcija u modulu „Međugodišnja zatvaranja”.

- **Pasivna vremenska razgraničenja:** omogućava postavljanje opšteg analitičkog konta koji će se koristiti u postupku automatskih korekcija u modulu „Međugodišnja zatvaranja”.

- **Pasivna obračunata razgraničenja:** omogućava postavljanje opšteg analitičkog konta koji će se koristiti u postupku automatskih korekcija u modulu „Međugodišnja zatvaranja”.

- **Konto INAIL:** omogućava postavljanje opšteg analitičkog konta koji će se koristiti u postupku knjiženja obrasca F24.

- **Konto INPS / socijalno osiguranje:** omogućava postavljanje opšteg analitičkog konta koji će se koristiti u postupku knjiženja obrasca F24.

- **Konto ostalih poreza:** omogućava postavljanje opšteg analitičkog konta koji će se koristiti u postupku knjiženja obrasca F24.

- **Analitički konto samoizdate fakture:** omogućava postavljanje analitičkog konta za kreiranje samoizdate fakture iz računovodstvenih knjiženja radi slanja podataka o nabavkama u SdI. [**Pogledajte posebne parametre**](/docs/finance-area/e-invoice/auto-invoice/parameters).

## Tabela tipova kretanja računovodstvenih šablona

Ovaj odeljak (tabela sa desne strane) omogućava povezivanje posebnog analitičkog konta PDV-a sa svakim **tipom kretanja** (računovodstvenih šablona) i, prema potrebi, **tipom PDV transakcije**.

Povezivanje sa **tipom kretanja** omogućava preciznije usmeravanje konta na koja se knjiži PDV. Na primer, omogućava razlikovanje konta obaveze za PDV na naplaćene iznose od konta koji se koristi za fakture.

**PAŽNJA:** Svi računovodstveni šabloni koji imaju isti tip kretanja moraju imati isto analitičko konto PDV-a.

Povezivanje sa *tipom PDV transakcije* namenjeno je upravljanju slučajevima jednofaznog poreza, na primer u lokalizaciji za San Marino, gde je potrebno definisati posebno analitičko konto za svaki tip robe.

**PAŽNJA:** Tipovi PDV transakcija razlikuju se u zavisnosti od lokalizacije. Zato se prethodni primer odnosi na lokalizaciju za San Marino, dok će za Italiju biti dostupne druge stavke. Na primer, PDV na usluge, poljoprivredni PDV ili PDV na robu obuhvaćenu posebnim postupkom oporezivanja marže (*polovna roba*) moguće je knjižiti na zasebna konta.

<details>

<summary>**Detaljan opis logike dodele konta PDV-a** Kliknite za proširenje!</summary>

U objekte FSPostingVat i FSPostingTax dodato je polje **VatAccount**, koje se popunjava prema sledećoj logici:

- Analitičkim kontom PDV-a/poreza povezanim sa pojedinačnom stopom, prema *Tipu knjiženja PDV-a* primenjenom na knjiženje (po pravilu tipu definisanom u **računovodstvenim parametrima**).
- Ako prethodno navedena vrednost nije definisana (null), preuzima se iz **novog podešavanja analitičkog konta PDV-a povezanog sa tipom kretanja računovodstvenog šablona koji se koristi u knjiženju i tipom PDV transakcije**.
- Ako prethodno navedena vrednost nije definisana (null), preuzima se iz novog podešavanja analitičkog konta PDV-a povezanog sa tipom kretanja računovodstvenog šablona koji se koristi u knjiženju, pri čemu je tip PDV transakcije prazan.
- Ako je vrednost i dalje null, koristi se standardni analitički konto ulaznog/izlaznog PDV-a definisan u računovodstvenim parametrima.

Neznatno je izmenjena i logika popunjavanja redova dnevnika knjiženja koji imaju tip iznosa *Odbitni PDV i analitički konto PDV-a*. Za njih se sada primenjuje sledeća logika:

- Analitičkim kontom PDV-a/poreza povezanim sa pojedinačnom stopom, prema *Tipu knjiženja PDV-a* primenjenom na knjiženje (po pravilu tipu definisanom u računovodstvenim parametrima).
- Ako prethodno navedena vrednost nije definisana (null), preuzima se iz novog podešavanja analitičkog konta PDV-a povezanog sa tipom kretanja računovodstvenog šablona koji se koristi u knjiženju i tipom PDV transakcije.
- Ako prethodno navedena vrednost nije definisana (null), preuzima se iz novog podešavanja analitičkog konta PDV-a povezanog sa tipom kretanja računovodstvenog šablona koji se koristi u knjiženju, pri čemu je tip PDV transakcije prazan.
- Ako je vrednost i dalje null, koristi se konto iz reda računovodstvenog šablona.

</details>

## **3. Blokiranje obračunskih perioda**

Na ovoj kartici moguće je upravljati blokiranjem (i eventualnim deblokiranjem) računovodstvenih perioda, uključujući i delimično blokiranje, kako bi se sprečile neželjene izmene podataka.

:::tip[**Dugme Zatvaranje obračunskog perioda**]
Klikom na dugme *Zatvaranje obračunskog perioda* otvara se iskačući prozor sa dva filtera za izbor raspona datuma koji želite da blokirate. Filter se primenjuje na datum obračuna naveden **u zaglavlju** knjiženja.

Dostupna je i opcija blokiranja obračunskih perioda na nivou pojedinačnih redova.
:::

Nakon potvrde izbora, blokirani raspon biće prikazan u tabeli.

Moguće je izvršiti *rollback* (dugme **Vrati zatvoreni period**) kako bi se period ponovo otvorio ili kreirati novu blokadu (koja može početi dan nakon završetka prethodne blokade).

:::note[Info]
Šta se dešava prilikom blokiranja perioda: na svim knjiženjima izvršava se *update* kojim se beleži da je period blokiran i koji ga je korisnik blokirao.

Neće biti moguće menjati knjiženja, brisati ih ni izvršavati *rollback*, kao ni unositi nova knjiženja sa datumom obračuna u zaglavlju koji pripada blokiranom rasponu.

Neobavezna oznaka **Blokiranje obračunskog perioda na nivou redova** omogućava dodatnu kontrolu: blokira čuvanje i naknadnih knjiženja koja u redovima dnevnika knjiženja imaju **ekonomski** datum obračuna unutar zatvorenog raspona. Time se sprečava naknadno evidentiranje bilo kakvih dopuna ili ispravki putem korektivnih knjiženja.
:::

**Na slici:** zelenom bojom označen je **računovodstveni** obračunski period u zaglavlju knjiženja, na koji se primenjuje blokada na osnovu odabranog raspona datuma; crvenom bojom označen je **ekonomski** obračunski period, koji se može dodatno blokirati.

![](/img/it-it/configurations/parameters/finance/accounting-parameters/comp_cont_eco.png)

## 4. Video uputstva za parametre

:::important Vidi takođe
[**VIDEO UPUTSTVA ZA PARAMETRE**](/docs/video/finance/intro)
:::