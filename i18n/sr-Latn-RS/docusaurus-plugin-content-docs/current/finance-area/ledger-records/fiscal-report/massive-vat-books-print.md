---
title: Masovna štampa PDV registara
sidebar_position: 11
---

Cilj ove funkcionalnosti je pojednostavljivanje i ubrzavanje periodične štampe svih PDV registara: za svaki registar/period u pozadini se generiše izveštaj koji se pretvara u PDF, a zatim se svi izveštaji objedinjuju u jednu datoteku koju je moguće poslati na štampu ili sačuvati u Fluentisov sistem za upravljanje dokumentacijom.

Za upravljanje postupkom masovne štampe dodata su sledeća polja u [**tabelu PDV registara**](/docs/configurations/tables/finance/vat-books):

- U polju **Tip registra** dodat je tip **Zbirni**, kako bi se označio registar na kojem se štampa Periodični obračun PDV-a i koji je potrebno izuzeti iz postupka masovne štampe redovnih PDV registara (u kojima se evidentiraju ulazna i izlazna kretanja).
- Polje **Štampa**, koje nije obavezno, omogućava povezivanje određenog obrasca štampe sa svakim PDV registrom.

**Godina**: godina na koju se odnosi štampa; predlaže se tekuća godina.

## PARAMETRI ŠTAMPE

- **Konačno**: kao i kod pojedinačnih štampi, blokira izmene odabranih registara za obuhvaćeni period.
- Izbor između otvaranja generisane PDF datoteke i njenog čuvanja u sistemu za upravljanje dokumentacijom.
- Ako se odabere čuvanje u sistemu za upravljanje dokumentacijom, omogućava se unos polja **Tip dokumenta** za arhiviranje (padajući meni odnosi se na opštu tabelu sistema za upravljanje dokumentacijom *Tipovi dokumenata*) i **Naziv datoteke**.

## TABELE ZA IZBOR

Na levoj strani nalazi se tabela za izbor registara koji će biti uključeni u masovnu štampu, pomoću polja za potvrdu **Odabrano**.

Izborom registra (čak i pre označavanja polja za potvrdu) omogućava se u **tabeli sa desne strane** izbor **perioda** (meseca ili tromesečja) **za štampu**, takođe označavanjem odgovarajućeg polja za potvrdu.

Neposredno iznad tabele nalaze se dva polja **Period od** – **Period do**, koja su podrazumevano postavljena na *Januar* i *period koji prethodi današnjem datumu* (na primer, novembar ako se maska pokrene u decembru). Ako, na primer, želimo da odštampamo samo prvo tromesečje svih registara, preporučuje se da odmah postavimo polje *Period do* na *Mart*.

Ispod se prikazuju svi periodi, u zavisnosti od registra odabranog u levoj tabeli. U slučaju izbora štampe *Konačno*, Fluentis će za svaki registar prikazati samo periode koji još nisu konačno odštampani.

Polje za potvrdu **Označi sve** omogućava izbor svih perioda koji još nisu konačno odštampani, zaključno sa periodom određenim u polju *Period do*.

:::danger[Pažnja]
U levom delu Fluentis namerno ne prikazuje registre tipa **Zbirni**, jer se oni ne štampaju ovim postupkom, već putem postupka [**Periodični obračun PDV-a**](/docs/finance-area/ledger-records/fiscal-report/period-vat-settlement).

U koloni **Štampa** prikazan je podrazumevani obrazac štampe definisan u tabeli [**PDV registri**](/docs/configurations/tables/finance/vat-books) (ako nije definisan, koristi se podrazumevani izveštaj PDV registri). Obrazac je moguće ručno promeniti i na ovom mestu, dok su ostala polja u tabeli informativnog karaktera.
:::

:::tip[Preporučeni postupak]
Nakon otvaranja maske preporučuje se sledeći redosled:

- Promeniti godinu, ako je potrebno.
- Odabrati da li će se izvršiti konačna ili privremena štampa.
- Odabrati da li će se datoteka otvoriti ili sačuvati u sistemu za upravljanje dokumentacijom.
- Postaviti raspon perioda za štampu.
- Označiti **Označi sve** u levom delu. Korisniku će se prikazati sledeća poruka: "Želite li da postavite oznaku *provereno* (odnosno odabrano) i za odgovarajući period (odnosno u desnom delu)?" Tom porukom Fluentis traži potvrdu označavanja svih perioda (unutar postavljenog raspona) za sve označene registre. Ovaj način je praktičniji od korišćenja opcije *Označi sve* u desnom delu, pri čemu bi bilo potrebno svaki put zasebno odabrati registar na levoj strani.
:::

## IZVRŠAVANJE ŠTAMPE

Za upravljanje štampom na traci menija dostupna su dva dugmeta:

**Izvrši**: pokreće kreiranje PDF datoteke koja objedinjuje sve odabrane registre u jednu datoteku.

**Dokumenti**: omogućava prikaz spiska PDF datoteka koje su već arhivirane (na objektu FSVatRegister).

:::note[Napomena]
Kao što je navedeno, izvršavanje redom obrađuje svaki odabrani registar/period, na isti način kao kod postojećeg ispisa **PDV registara** u Fluentisu. Zato se može pojaviti više poruka koje se odnose na pojedinačne periode, na primer o nedostajućim protokolima ili njihovom neispravnom redosledu (provera se sprovodi ako je za pojedinačni registar u tabeli **PDV registri** označena opcija *Kontrola protokola*).

Zbog toga se preporučuje da se najpre izvrši privremena štampa, a tek nakon toga konačna štampa.

**PAŽNJA**: kada se označi opcija **Konačno**, Fluentis ponovo učitava periode za štampu za pojedinačne registre i pritom poništava oznake izbora na periodima.
:::

Rezultat izvršavanja razlikuje se u zavisnosti od toga da li je odabrana mogućnost pregleda ili čuvanja datoteke. U prvom slučaju prikazaće se obrazac za pregled, postavljen na podrazumevani sistemski štampač, iz kojeg je moguće pokrenuti sam postupak štampe.

**PAŽNJA**: u slučaju izbora opcije *Konačno*, tek pokretanjem fizičke štampe (ili generisanjem PDF datoteke) blokiraju se knjiženja i u tabeli se čuvaju podaci o svim odštampanim periodima.

Ako je odabrano arhiviranje u sistemu za upravljanje dokumentacijom, Fluentis će jednostavno prikazati poruku o završetku postupka.

Ako je bila označena opcija *Konačno*, u tom slučaju već su izvršeni i blokiranje knjiženja i arhiviranje podataka o odštampanim periodima u tabeli. Nakon toga moguće je otvoriti spisak priloženih datoteka i otvoriti upravo kreiranu datoteku kako bi se, prema potrebi, pokrenula fizička štampa.