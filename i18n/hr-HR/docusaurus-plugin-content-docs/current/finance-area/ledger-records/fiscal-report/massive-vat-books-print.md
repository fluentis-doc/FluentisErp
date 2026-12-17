---
title: Masovni ispis PDV zapisa
sidebar_position: 11
---

Cilj ove funkcionalnosti pojednostavniti je i ubrzati periodični ispis svih PDV zapisa: za svaki zapis/razdoblje u pozadini se generira izvješće koje se pretvara u PDF, a zatim se sva izvješća objedinjuju u jednu datoteku koju je moguće poslati na ispis ili pohraniti u Fluentisov sustav za upravljanje dokumentacijom.

Za upravljanje postupkom masovnog ispisa dodana su sljedeća polja u [**tablicu PDV zapisa**](/docs/configurations/tables/finance/vat-books):

- U polju **Vrsta zapisa** dodana je vrsta **Zbirni**, kako bi se označio zapis na kojem se ispisuje Periodični obračun PDV-a i koji je potrebno izuzeti iz postupka masovnog ispisa redovnih PDV zapisa (u kojima se evidentiraju ulazna i izlazna kretanja).
- Polje **Ispis**, koje nije obavezno, omogućuje povezivanje određenog obrasca ispisa sa svakim PDV zapisom.

**Godina**: godina na koju se odnosi ispis; predlaže se trenutačna godina.

## PARAMETRI ISPISA

- **Konačni**: kao i kod pojedinačnih ispisa, blokira izmjene odabranih zapisa za obuhvaćeno razdoblje.
- Odabir između otvaranja generirane PDF datoteke i njezina spremanja u sustav za upravljanje dokumentacijom.
- Ako se odabere spremanje u sustav za upravljanje dokumentacijom, omogućuje se unos polja **Vrsta dokumenta** za arhiviranje (padajući izbornik odnosi se na opću tablicu sustava za upravljanje dokumentacijom *Vrste dokumenata*) i **Naziv datoteke**.

## TABLICE ZA ODABIR

Na lijevoj strani nalazi se tablica za odabir zapisa koji će biti uključeni u masovni ispis, pomoću potvrdnog okvira **Odabrano**.

Odabirom zapisa (čak i prije označavanja potvrdnog okvira) omogućuje se u **tablici s desne strane** odabir **razdoblja** (mjeseca ili tromjesečja) **za ispis**, također označavanjem odgovarajućeg potvrdnog okvira.

Neposredno iznad tablice nalaze se dva polja **Razdoblje od** – **Razdoblje do**, koja su zadano postavljena na *Siječanj* i *razdoblje koje prethodi današnjem datumu* (primjerice studeni ako se maska pokrene u prosincu). Ako, primjerice, želimo ispisati samo prvo tromjesečje svih zapisa, preporučuje se odmah postaviti polje *Razdoblje do* na *Ožujak*.

Ispod se prikazuju sva razdoblja, ovisno o zapisu odabranom u lijevoj tablici. U slučaju odabira ispisa *Konačni*, Fluentis će za svaki zapis prikazati samo razdoblja koja još nisu konačno ispisana.

Potvrdni okvir **Označi sve** omogućuje odabir svih razdoblja koja još nisu konačno ispisana, zaključno s razdobljem određenim u polju *Razdoblje do*.

:::danger[Pozor]
U lijevom dijelu Fluentis namjerno ne prikazuje zapise vrste **Zbirni**, jer se oni ne ispisuju ovim postupkom, već putem postupka [**Periodični obračun PDV-a**](/docs/finance-area/ledger-records/fiscal-report/period-vat-settlement).

U stupcu **Ispis** prikazan je zadani obrazac ispisa definiran u tablici [**PDV zapisi**](/docs/configurations/tables/finance/vat-books) (ako nije definiran, koristi se zadano izvješće PDV zapisi). Obrazac je moguće ručno promijeniti i na ovom mjestu, dok su ostala polja u tablici informativnog karaktera.
:::

:::tip[Preporučeni postupak]
Nakon otvaranja maske preporučuje se sljedeći redoslijed:

- Promijeniti godinu, ako je potrebno.
- Odabrati hoće li se izvršiti konačni ili privremeni ispis.
- Odabrati hoće li se datoteka otvoriti ili spremiti u sustav za upravljanje dokumentacijom.
- Postaviti raspon razdoblja za ispis.
- Označiti **Označi sve** u lijevom dijelu. Korisniku će se prikazati sljedeća poruka: "Želite li postaviti oznaku *provjereno* (odnosno odabrano) i za odgovarajuće razdoblje (odnosno u desnom dijelu)?" Tom porukom Fluentis traži potvrdu označavanja svih razdoblja (unutar postavljenog raspona) za sve označene zapise. Ovaj je način praktičniji od korištenja opcije *Označi sve* u desnom dijelu, pri čemu bi bilo potrebno svaki put zasebno odabrati zapis na lijevoj strani.
:::

## IZVRŠAVANJE ISPISA

Za upravljanje ispisom na vrpci izbornika dostupna su dva gumba:

**Izvrši**: pokreće izradu PDF datoteke koja objedinjuje sve odabrane zapise u jednu datoteku.

**Dokumenti**: omogućuje prikaz popisa PDF datoteka koje su već arhivirane (na objektu FSVatRegister).

:::note[Napomena]
Kao što je navedeno, izvršavanje redom obrađuje svaki odabrani zapis/razdoblje, na isti način kao kod postojećeg ispisa **PDV zapisa** u Fluentisu. Stoga se može pojaviti više poruka koje se odnose na pojedina razdoblja, primjerice o nedostajućim protokolima ili njihovom neispravnom redoslijedu (provjera se provodi ako je za pojedini zapis u tablici **PDV zapisi** označena opcija *Kontrola protokola*).

Zbog toga se preporučuje najprije izvršiti privremeni ispis, a tek nakon toga konačni ispis.

**POZOR**: kada se označi opcija **Konačni**, Fluentis ponovno učitava razdoblja za ispis za pojedine zapise i pritom poništava oznake odabira na razdobljima.
:::

Rezultat izvršavanja razlikuje se ovisno o tome je li odabrana mogućnost pregleda ili spremanja datoteke. U prvom slučaju prikazat će se obrazac za pretpregled, postavljen na zadani pisač sustava, iz kojeg je moguće pokrenuti sam postupak ispisa.

**POZOR**: u slučaju odabira opcije *Konačni*, tek pokretanjem fizičkog ispisa (ili generiranjem PDF datoteke) blokiraju se knjiženja i u tablici se pohranjuju podaci o svim ispisanim razdobljima.

Ako je odabrano arhiviranje u sustavu za upravljanje dokumentacijom, Fluentis će jednostavno prikazati poruku o dovršetku postupka.

Ako je bila označena opcija *Konačni*, u tom su slučaju već izvršeni i blokiranje knjiženja i arhiviranje podataka o ispisanim razdobljima u tablici. Nakon toga moguće je otvoriti popis priloženih datoteka i otvoriti upravo izrađenu datoteku kako bi se, prema potrebi, pokrenuo fizički ispis.