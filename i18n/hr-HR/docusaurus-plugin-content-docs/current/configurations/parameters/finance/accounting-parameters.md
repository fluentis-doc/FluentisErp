---
title: Računovodstveni parametri (knjiženja)
sidebar_position: 2
---

:::tip[Fast Start]
Na ovu tablicu primjenjuje se postupak [**Fast Start**](/docs/guide/fast-start).

Ako se konfiguracija želi provesti ručno, potrebno je slijediti kontrolni popis na povezanoj stranici.
:::

Obrazac Računovodstveni parametri omogućuje definiranje različitih parametara upravljanja **za svaku odabranu poslovnu godinu**.

:::tip VAŽNO
Za **svaku poslovnu godinu** mora postojati zapis koji sadržava različite detaljne parametre. Stoga je **svaku novu godinu** potrebno inicijalizirati izradom novog zapisa parametara putem gumba **Novo**.

Prilikom izrade novog zapisa parametara program pita želite li izraditi i [**ostale brojače za novu godinu**](/docs/configurations/utility/new-year-counter-generation).
:::

#### Posebni gumbi

> **Spremi:** spremanje postavki za odabranu godinu.

> **Unos konta:** služi za unos konta u tablicu Popis konta kupaca/dobavljača. Ova postavka omogućuje automatsku zamjenu općeg konta iz računovodstvenog predloška analitičkim kontom nositelja poreznog dokumenta te blokiranje ili upozoravanje na nekompatibilna konta.

> **Izbriši konto:** služi za brisanje prethodno unesenih konta.

> **Poništi konačne ispise:** služi za poništavanje konačnih ispisa dnevnika knjiženja. Nakon poništavanja konačnog ispisa korisnik mora resetirati odgovarajući brojač, koji odgovara polju ***Datum posljednjeg ispisa dnevnika knjiženja*** u odjeljku ***Podaci o godini***. To se polje sastoji od tri polja koja sadržavaju datum, posljednji redak i posljednju stranicu konačnog ispisa.

> **Poništi knjigu osnovnih sredstava:** služi za poništavanje konačnih ispisa knjige osnovnih sredstava. Nakon poništavanja konačnog ispisa korisnik mora resetirati brojač stranica koji odgovara polju ***Posljednja ispisana stranica knjige osnovnih sredstava*** u odjeljku ***Podaci o godini***.

> **Pomakni gore:** pomiče odabrani redak prema gore unutar tablice „Predloženi centri troška / profitni centri”, čime mu dodjeljuje viši prioritet.

> **Pomakni dolje:** pomiče odabrani redak prema dolje unutar tablice „Predloženi centri troška / profitni centri”, čime mu dodjeljuje niži prioritet.

## **1. Općenito**

### 1.1 Podaci o godini

- **(Početak/Kraj) poslovne godine:** Definira raspon datuma knjiženja za odabranu poslovnu godinu. Svako računovodstveno knjiženje, na temelju provjera prethodno navedenih polja, svrstava se u poslovnu godinu kojoj pripada prema tim datumima. Rasponi se ne smiju preklapati između različitih poslovnih godina.

- **(Početak/Kraj) razdoblja obračuna:** Neobavezna polja čiji se unos preporučuje. Definiraju raspon datuma obračuna koji se može obrađivati unutar knjiženja odabrane poslovne godine.

- **(Početak/Kraj) razdoblja unosa:** Obavezna polja koja definiraju raspon datuma dokumenta koji se može obrađivati unutar knjiženja odabrane poslovne godine.

- **Zatvaranje prethodne poslovne godine:** Definira datum zatvaranja prethodne poslovne godine.

- **Datum posljednjeg ispisa dnevnika knjiženja:** Pohranjuje posljednji datum konačnog ispisa za tekuću poslovnu godinu. Prilikom otvaranja nove poslovne godine ovaj datum mora odgovarati datumu zatvaranja prethodne poslovne godine.

- **Saldo duguje/potražuje:** Pohranjuje posljednje salde duguje/potražuje dnevnika knjiženja odabrane poslovne godine koji su konačno ispisani. Prilikom izrade nove poslovne godine ova polja moraju biti postavljena na nulu.

- **Datum / Posljednji redak / Posljednja ispisana stranica dnevnika knjiženja:** Pohranjuje datum, posljednju stranicu i posljednji redak konačnog ispisa dnevnika knjiženja odabrane poslovne godine. Prilikom izrade nove poslovne godine ovo polje mora biti postavljeno na nulu.

- **Posljednja ispisana stranica knjige osnovnih sredstava:** Pohranjuje broj posljednje stranice konačnog ispisa knjige osnovnih sredstava za odabranu poslovnu godinu. Prilikom izrade nove poslovne godine ovo polje mora biti postavljeno na nulu.

- **Računovodstveni predložak za otvaranje i zatvaranje konta:** Ova dva neobavezna polja omogućuju unaprijed definiranje računovodstvenih predložaka koji će se upotrebljavati u postupcima zatvaranja i otvaranja konta.

- **Postotak razmjernog odbitka (pro-rata):** Polje omogućuje postavljanje postotne vrijednosti razmjernog odbitka (pro-rata) koja vrijedi za odabranu poslovnu godinu. Ako se ova opcija ne upotrebljava, polje ostavite praznim ili postavite vrijednost na 100%.

:::tip[Info]
Upravljanje razmjernim odbitkom (pro-rata) može se provoditi i na drugi način, umjesto putem ovog jedinstvenog polja koje vrijedi za sve PDV registre. Moguće ga je konfigurirati zasebno za svaki PDV registar, čime se podržava i upravljanje s više djelatnosti za potrebe PDV-a koje imaju različite postotke razmjernog odbitka. Pogledajte [**PDV registri**](/docs/configurations/tables/finance/vat-books) i [**Vrsta djelatnosti PDV-a**](/docs/configurations/tables/finance/vat-activity-type).
:::

- **Vrsta knjiženja PDV-a:** Polje omogućuje definiranje zadane vrste knjiženja stopa PDV-a na različitim analitičkim kontima kontnog plana.

- **Mjesečno zatvaranje:** Ako je aktivirano, mijenja način rada postupka *Automatsko zatvaranje konta* kako bi ga bilo moguće izvršavati na mjesečnoj razini, što je propisano u nekim inozemnim lokalizacijama (osobito u istočnoj Europi). **Ova se postavka ne preporučuje za Italiju.**

:::danger[Pažnja]
Ova oznaka mora biti deaktivirana za uobičajeno računovodstvo u Italiji. Ako se aktivira (primjerice, slučajno), osim određenih razlika u obrascu za izvršavanje zatvaranja konta, neće biti moguće izračunavati i obrađivati vremenska razgraničenja u obrascu *Korektivna knjiženja*.
:::

- **Upravljanje provizijama:** Aktivira funkcionalnosti za upravljanje obračunom provizija agenata u modulu Administracija.

- **Faktor revalorizacije:** Označava faktor povećanja vrijednosti osnovnih sredstava iz godine u godinu za potrebe amortizacije. Izračun se provodi posebno u modulu Kontroling, a ostali detalji obrađuju se na kartici *Amortizacija za kontroling* unutar kartice osnovnog sredstva. Ova se postavka upotrebljava i u obrascu [*Kategorije osnovnih sredstava za kontroling*](/docs/configurations/tables/controlling/analytical-accounting/controlling-asset-categories).

  **PRIMJER:** Ako se unese vrijednost 1.1, vrijednost osnovnog sredstva koja služi kao osnovica za amortizaciju povećavat će se svake godine za 10%. Tako će osnovno sredstvo početne vrijednosti 1000 u godini x+1 imati vrijednost 1.100, a u godini x+2 dodatno će se povećati za novi iznos prema istoj logici.

- **Porezni režim:** Opći podatak koji je potrebno popuniti radi upravljanja svim automatiziranim postupcima i referencama povezanima s oporezivanjem i elektroničkim fakturiranjem.

- **Promet:** Upotrebljava se za izračun određenih pokazatelja u okviru funkcionalnosti izvještavanja o financijskom stanju, čija je svrha sprječavanje poslovnih kriza.

- **Obračun PDV-a:** Postavlja učestalost periodičnih obračuna PDV-a. Oznake se međusobno isključuju. Dvije glavne opcije odnose se na mjesečnu ili tromjesečnu učestalost, ovisno o ostvarenom prometu (pogledajte propise o PDV-u), dok se treća odnosi na subjekte koji su po svojoj prirodi tromjesečni obveznici, u skladu s posebnim režimom iz članka 74. DPR-a 633/72.

- **Minimalni iznos obveze za uplatu PDV-a:** Predstavlja iznos (koji se može mijenjati ovisno o propisima o PDV-u) ispod kojeg se eventualna obveza utvrđena periodičnim obračunom PDV-a ne mora podmiriti. Ovo polje utječe na ispise periodičnog obračuna i obradu tromjesečne prijave (Li.Pe.).

- **Vrsta zaokruživanja PDV-a:** Određuje zaokruživanje PDV-a uvijek naviše odabirom opcije „Lire” ili prema logici za euro.

- **PDV registri:** Definira hoće li se PDV registri ispisivati prema datumu knjiženja ili datumu obračuna PDV-a unutar odabranog razdoblja. Za korisnike koji ne primjenjuju mogućnost odgođenog fakturiranja do 15. dana sljedećeg mjeseca, rezultat je jednak.

- **Datum obračuna limita jednak je:** Definira treba li datum obračuna limita koji se dodjeljuje PDV kretanjima sa stopom povezanom s limitom biti određen prema datumu knjiženja ili datumu dokumenta.

- **Numeracija:** Omogućuje povezivanje svakog odabranog godišta s brojačem za konačna računovodstvena knjiženja i knjiženja u statusu „privremeno”. To je korisno u slučaju povremenih promjena pravila numeracije, umjesto fiksnog definiranja brojača u tablici [Numeracija računovodstvenih knjiženja](/docs/configurations/tables/fluentis-numerations).

  Ako numeracija nije postavljena u ovom obrascu, sustav će je prema zadanim postavkama potražiti u tablici *Numeracija računovodstvenih knjiženja*.

  Postavka brojača za konačna i privremena knjiženja dostupna je i unutar svakog pojedinog računovodstvenog predloška (radi razlikovanja numeracije za svaku vrstu knjiženja, kako to zahtijevaju neke inozemne lokalizacije, osobito francuska), i to **[ *u zaglavlju računovodstvenog predloška* ](/docs/configurations/tables/finance/ledger-records-templates/insert-ledger-records-templates)**.

  Ako brojač nije postavljen u računovodstvenom predlošku, prema zadanim postavkama upotrijebit će se onaj definiran u ovom obrascu općih parametara. Ako brojač nije definiran ni ovdje, upotrijebit će se, kao što je prethodno navedeno, onaj iz opće tablice.

- **Samoizdani račun:** Odjeljak sadržava parametre za izradu samoizdanog računa iz računovodstvenih knjiženja radi slanja podataka o nabavama u SdI. [**Pogledajte posebne parametre**](/docs/finance-area/e-invoice/auto-invoice/parameters).

- **Intrastat:** Odjeljak sadržava nekoliko polja povezanih s obradom i izvozom Intrastat obrazaca.

- **Prikaži detalje o prirodi transakcije:** Nedavnom izmjenom propisa uvedena je dodatna razrada polja prirode transakcije, koja se može prikazati aktiviranjem ove oznake. (Napominjemo da ovo detaljno polje popunjavaju subjekti koji tijekom godine premašuju prag od 20 milijuna eura za isporuke iskazane u obrascu Intra 1 bis ili nabave iskazane u obrascu Intra 2 bis.) Za detalje o kodiranju novog stupca B koji se odnosi na razradu prirode transakcije pogledajte upute nadležnog ministarstva.

- **Identifikacijska oznaka ovlaštenog korisnika:** U ovom polju moguće je definirati oznaku koja će se upotrebljavati u nazivu izvezene datoteke sa seznamima (navedena je i u zaglavlju zapisa praćenja) za potrebe slanja datoteka putem kanala Entratel.

- **Učestalost Intrastat prijava – nabava/prodaja:** Padajući izbornici omogućuju postavljanje mjesečne ili tromjesečne učestalosti, zasebno za nabavu i prodaju. Ovisno o odabranoj učestalosti, u skladu s propisima, zahtijeva se veća ili manja razina detalja pri unosu podataka.

  **NAPOMENA:** Trenutačno je tromjesečna učestalost za nabavu ukinuta.

- **PDV na razliku u cijeni:** U ovom se odjeljku unose posebni parametri za upravljanje funkcionalnostima povezanima s posebnim postupkom oporezivanja marže.

  Za detalje pogledajte [**ovdje**](/docs/finance-area/particular-cases/VAT_regime-del-maine).

  ### 1.2 Popis konta kupaca/dobavljača

- **Povezivanje** vrsta konta kupaca, dobavljača, banaka i agenata s odgovarajućim kontima (sintetičkim kontima bez šifre analitičkog konta), koje je potrebno provesti u ovoj tablici, iako nije obavezno, **<u>izrazito se preporučuje</u>** kako bi se omogućilo funkcioniranje različitih automatiziranih postupaka unutar ERP sustava.

  Posebno izdvajamo dva slučaja:

  1. Nakon izrade kontakta u šifarniku, prilikom dodjele vrste konta i naknadnog unosa detalja u šifarnik, ovaj parametar omogućuje automatsko kreiranje novog analitičkog konta namijenjenog odgovarajućem kupcu, dobavljaču, agentu ili banci te njegovo smještanje pod odgovarajuće sintetičko konto. Bez ovog povezivanja dodjelu bi trebalo unijeti ručno.

  2. Unutar računovodstvenih predložaka, osobito onih za knjiženje računa, shema knjiženja koja sadržava određeno sintetičko konto omogućuje, putem navedenog povezivanja, provjeru upotrebljava li se u knjiženju odgovarajuće konto iz šifarnika (primjerice, konto dobavljača pri knjiženju nabave umjesto istoimenog konta koje pripada vrsti kupca). Ovisno o postavci odgovarajućeg sigurnosnog parametra u računovodstvenom predlošku, unos se može i blokirati.

  **PAŽNJA:** Ova postavka omogućuje automatsku zamjenu općeg konta iz računovodstvenog predloška analitičkim kontom nositelja poreznog dokumenta. Stoga, ako postavka nije definirana, automatizirani postupci računovodstvenih predložaka neće ispravno funkcionirati, što će onemogućiti automatsko knjiženje računa.

### 1.3 Predlaganje centara troška/profitnih centara prema: {#center-proposal}

Odjeljak definira logički redoslijed određivanja računovodstvenih vrijednosti centara troška/profitnih centara.

Kriteriji dostupni u ovom odjeljku mogu se premještati pomoću gumba *Pomakni gore* / *Pomakni dolje* na vrpci izbornika, kako bi se odredio prioritet njihova čitanja. Čitanje se uvijek odvija odozgo prema dolje: prvo se provjerava prvi kriterij s popisa, a ako se ne pronađe centar troška (CDC), prelazi se na drugi i tako dalje.

**<u>NAPOMENA:</u>** Trenutačno se kriterij *Industrijski trošak* smatra zastarjelim, stoga će se podaci prvenstveno preuzimati iz kontnog plana ili šifarnika kupaca.

## **2. Konta**

Na ovoj kartici detaljno se definiraju konta iz kontnog plana koja će se upotrebljavati u različitim automatskim postupcima knjiženja koje izvršava ERP sustav.

### Grupa PDV konta

- **Analitički konto ulaznog PDV-a**: omogućuje postavljanje analitičkog konta koji će se predložiti pri automatskom knjiženju prijenosa PDV-a prilikom konačnog ispisa periodičnog obračuna PDV-a.
- **Analitički konto izlaznog PDV-a**: omogućuje postavljanje analitičkog konta koji će se predložiti pri automatskom knjiženju prijenosa PDV-a prilikom konačnog ispisa periodičnog obračuna PDV-a.
- **Obveze prema državi**: omogućuje postavljanje analitičkog konta koji će se predložiti pri automatskom knjiženju prijenosa PDV-a prilikom konačnog ispisa periodičnog obračuna PDV-a.
- **Potraživanja od države**: omogućuje postavljanje analitičkog konta potraživanja od države koji će se predložiti pri automatskom knjiženju prijenosa PDV-a prilikom konačnog ispisa periodičnog obračuna PDV-a.
- **Trošak neodbitnog PDV-a zbog razmjernog odbitka (pro-rata):** omogućuje postavljanje konta troška na koji će se automatski knjižiti dio neodbitnog PDV-a nastao zbog primjene razmjernog odbitka PDV-a (pro-rata) prilikom periodičnog obračuna.
- **Protustavka kamata na tromjesečni obračun PDV-a:** omogućuje automatizaciju knjiženja kamata na obveze nastalih zbog tromjesečnog obračuna PDV-a, unosom željenog konta protustavke (troška).

### Grupa završnih konta

- **Početno stanje bilance:** omogućuje postavljanje analitičkog konta koji će se predložiti za automatsko otvaranje konta.
- **Dobit tekuće poslovne godine:** omogućuje postavljanje analitičkog konta koji će se predložiti za automatsko zatvaranje/otvaranje konta.
- **Gubitak tekuće poslovne godine:** omogućuje postavljanje analitičkog konta koji će se predložiti za automatsko zatvaranje/otvaranje konta.
- **Dobit prethodne poslovne godine:** omogućuje postavljanje analitičkog konta koji će se predložiti za automatsko zatvaranje/otvaranje konta.
- **Gubitak prethodne poslovne godine:** omogućuje postavljanje analitičkog konta koji će se predložiti za automatsko zatvaranje/otvaranje konta.
- **Račun dobiti i gubitka:** omogućuje postavljanje analitičkog konta koji će se predložiti za automatsko zatvaranje konta.

### Grupa izvanrednih konta

- **Kapitalni gubici:** omogućuje postavljanje analitičkog konta koje će se upotrebljavati za evidentiranje negativnih financijskih razlika nastalih prodajom osnovnih sredstava.
- **Kapitalni dobici:** omogućuje postavljanje analitičkog konta koje će se upotrebljavati za evidentiranje pozitivnih financijskih razlika nastalih prodajom osnovnih sredstava.
- **Izvanredni prihodi:** omogućuje postavljanje analitičkog konta koje će se upotrebljavati za evidentiranje izvanrednih prihoda (upotrebljava se i pri upravljanju popustima i odobrenjima).
- **Izvanredni rashodi:** omogućuje postavljanje analitičkog konta koje će se upotrebljavati za evidentiranje izvanrednih rashoda (upotrebljava se i pri upravljanju popustima i odobrenjima).
- **Izvanredni dobici:** omogućuje postavljanje analitičkog konta koje će se upotrebljavati za evidentiranje izvanrednih dobitaka.
- **Izvanredni gubici:** omogućuje postavljanje analitičkog konta koje će se upotrebljavati za evidentiranje izvanrednih gubitaka.

### Ostala polja za konta

- **Konto naplaćenih iznosa:** omogućuje postavljanje analitičkog konta fiktivnog kupca za bilančno evidentiranje naplaćenih iznosa.
- **Protustavka naplaćenih iznosa:** aktivno ako je prethodno polje Konto naplaćenih iznosa aktivirano. Omogućuje postavljanje analitičkog konta protustavke za evidentiranje prihoda od naplaćenih iznosa koji se raspoređuju.
- **Stopa PDV-a za naplaćene iznose:** aktivno ako je prethodno polje Konto naplaćenih iznosa aktivirano. Omogućuje postavljanje stope PDV-a za evidentiranje naplaćenih iznosa koji se raspoređuju.

- **Računi za primanje:** omogućuje postavljanje općeg analitičkog konta koji će se upotrebljavati u postupku „Knjiženje računa za primanje” u modulu „Nabavni računi” ili pri knjiženju nabavnih računa određene [vrste](/docs/configurations/tables/purchase/purchase-invoices-type) koja predviđa upravljanje obračunskim razdobljem.

- **Računi za izdavanje:** omogućuje postavljanje općeg analitičkog konta koji će se upotrebljavati pri knjiženju prodajnih računa određene [vrste](/docs/configurations/tables/sales/invoices-type) koja predviđa upravljanje obračunskim razdobljem.

- **Knjižna odobrenja za primanje:** omogućuje postavljanje općeg analitičkog konta koji će se upotrebljavati u postupku „Knjiženje računa za primanje” u modulu „Nabavni računi” ili pri knjiženju knjižnih odobrenja zaprimljenih od dobavljača određene [vrste](/docs/configurations/tables/purchase/purchase-invoices-type) koja predviđa upravljanje obračunskim razdobljem.

- **Knjižna odobrenja za izdavanje:** omogućuje postavljanje općeg analitičkog konta koji će se upotrebljavati pri knjiženju knjižnih odobrenja izdanih kupcima određene [vrste](/docs/configurations/tables/sales/invoices-type) koja predviđa upravljanje obračunskim razdobljem.

- **Aktivna vremenska razgraničenja:** omogućuje postavljanje općeg analitičkog konta koji će se upotrebljavati u postupku automatskih korekcija u modulu „Međugodišnja zatvaranja”.

- **Aktivna obračunata razgraničenja:** omogućuje postavljanje općeg analitičkog konta koji će se upotrebljavati u postupku automatskih korekcija u modulu „Međugodišnja zatvaranja”.

- **Pasivna vremenska razgraničenja:** omogućuje postavljanje općeg analitičkog konta koji će se upotrebljavati u postupku automatskih korekcija u modulu „Međugodišnja zatvaranja”.

- **Pasivna obračunata razgraničenja:** omogućuje postavljanje općeg analitičkog konta koji će se upotrebljavati u postupku automatskih korekcija u modulu „Međugodišnja zatvaranja”.

- **Konto INAIL:** omogućuje postavljanje općeg analitičkog konta koji će se upotrebljavati u postupku knjiženja obrasca F24.

- **Konto INPS / socijalno osiguranje:** omogućuje postavljanje općeg analitičkog konta koji će se upotrebljavati u postupku knjiženja obrasca F24.

- **Konto ostalih poreza:** omogućuje postavljanje općeg analitičkog konta koji će se upotrebljavati u postupku knjiženja obrasca F24.

- **Analitički konto samoizdanog računa:** omogućuje postavljanje analitičkog konta za izradu samoizdanog računa iz računovodstvenih knjiženja radi slanja podataka o nabavama u SdI. [**Pogledajte posebne parametre**](/docs/finance-area/e-invoice/auto-invoice/parameters).

## Tablica vrsta kretanja računovodstvenih predložaka

Ovaj odjeljak (tablica s desne strane) omogućuje povezivanje posebnog analitičkog konta PDV-a sa svakom **vrstom kretanja** (računovodstvenih predložaka) i, prema potrebi, **vrstom PDV transakcije**.

Povezivanje s **vrstom kretanja** omogućuje preciznije usmjeravanje konta na koja se knjiži PDV. Primjerice, omogućuje razlikovanje konta obveze za PDV na naplaćene iznose od konta koji se upotrebljava za račune.

**PAŽNJA:** Svi računovodstveni predlošci koji imaju istu vrstu kretanja moraju imati isto analitičko konto PDV-a.

Povezivanje s *vrstom PDV transakcije* namijenjeno je upravljanju slučajevima jednofaznog poreza, primjerice u lokalizaciji za San Marino, gdje je potrebno definirati posebno analitičko konto za svaku vrstu robe.

**PAŽNJA:** Vrste PDV transakcija razlikuju se ovisno o lokalizaciji. Stoga se prethodni primjer odnosi na lokalizaciju za San Marino, dok će za Italiju biti dostupne druge stavke. Primjerice, PDV na usluge, poljoprivredni PDV ili PDV na robu obuhvaćenu posebnim postupkom oporezivanja marže (*rabljena roba*) moguće je knjižiti na zasebna konta.

<details>

<summary>**Detaljan opis logike dodjele konta PDV-a** Kliknite za proširenje!</summary>

U objekte FSPostingVat i FSPostingTax dodano je polje **VatAccount**, koje se popunjava prema sljedećoj logici:

- Analitičkim kontom PDV-a/poreza povezanim s pojedinom stopom, prema *Vrsti knjiženja PDV-a* primijenjenoj na knjiženje (u pravilu vrsti definiranoj u **računovodstvenim parametrima**).
- Ako prethodno navedena vrijednost nije definirana (null), preuzima se iz **nove postavke analitičkog konta PDV-a povezane s vrstom kretanja računovodstvenog predloška koji se upotrebljava u knjiženju i vrstom PDV transakcije**.
- Ako prethodno navedena vrijednost nije definirana (null), preuzima se iz nove postavke analitičkog konta PDV-a povezane s vrstom kretanja računovodstvenog predloška koji se upotrebljava u knjiženju, pri čemu je vrsta PDV transakcije prazna.
- Ako je vrijednost i dalje null, upotrebljava se standardni analitički konto ulaznog/izlaznog PDV-a definiran u računovodstvenim parametrima.

Neznatno je izmijenjena i logika popunjavanja redaka dnevnika knjiženja koji imaju vrstu iznosa *Odbitni PDV i analitički konto PDV-a*. Za njih se sada primjenjuje sljedeća logika:

- Analitičkim kontom PDV-a/poreza povezanim s pojedinom stopom, prema *Vrsti knjiženja PDV-a* primijenjenoj na knjiženje (u pravilu vrsti definiranoj u računovodstvenim parametrima).
- Ako prethodno navedena vrijednost nije definirana (null), preuzima se iz nove postavke analitičkog konta PDV-a povezane s vrstom kretanja računovodstvenog predloška koji se upotrebljava u knjiženju i vrstom PDV transakcije.
- Ako prethodno navedena vrijednost nije definirana (null), preuzima se iz nove postavke analitičkog konta PDV-a povezane s vrstom kretanja računovodstvenog predloška koji se upotrebljava u knjiženju, pri čemu je vrsta PDV transakcije prazna.
- Ako je vrijednost i dalje null, upotrebljava se konto iz retka računovodstvenog predloška.

</details>

## **3. Blokiranje obračunskih razdoblja**

Na ovoj kartici moguće je upravljati blokiranjem (i eventualnim deblokiranjem) računovodstvenih razdoblja, uključujući i djelomično blokiranje, kako bi se spriječile neželjene izmjene podataka.

:::tip[**Gumb Zatvaranje obračunskog razdoblja**]
Klikom na gumb *Zatvaranje obračunskog razdoblja* otvara se skočni prozor s dva filtra za odabir raspona datuma koji želite blokirati. Filtar se primjenjuje na datum obračuna naveden **u zaglavlju** knjiženja.

Dostupna je i opcija blokiranja obračunskih razdoblja na razini pojedinačnih redaka.
:::

Nakon potvrde odabira, blokirani raspon prikazat će se u tablici.

Moguće je izvršiti *rollback* (gumb **Vrati zatvoreno razdoblje**) kako bi se razdoblje ponovno otvorilo ili izraditi novu blokadu (koja može započeti dan nakon završetka prethodne blokade).

:::note[Info]
Što se događa prilikom blokiranja razdoblja: na svim knjiženjima izvršava se *update* kojim se bilježi da je razdoblje blokirano i koji ga je korisnik blokirao.

Neće biti moguće mijenjati knjiženja, brisati ih ni izvršavati *rollback*, kao ni unositi nova knjiženja s datumom obračuna u zaglavlju koji pripada blokiranom rasponu.

Neobavezna oznaka **Blokiranje obračunskog razdoblja na razini redaka** omogućuje dodatnu kontrolu: blokira spremanje i naknadnih knjiženja koja u redcima dnevnika knjiženja imaju **ekonomski** datum obračuna unutar zatvorenog raspona. Time se sprječava naknadno evidentiranje bilo kakvih dopuna ili ispravaka putem korektivnih knjiženja.
:::

**Na slici:** zelenom bojom označeno je **računovodstveno** obračunsko razdoblje u zaglavlju knjiženja, na koje se primjenjuje blokada na temelju odabranog raspona datuma; crvenom bojom označeno je **ekonomsko** obračunsko razdoblje, koje se može dodatno blokirati.

![](/img/it-it/configurations/parameters/finance/accounting-parameters/comp_cont_eco.png)

## 4. Video upute za parametre

:::important Vidi također
[**VIDEO UPUTE ZA PARAMETRE**](/docs/video/finance/intro)
:::