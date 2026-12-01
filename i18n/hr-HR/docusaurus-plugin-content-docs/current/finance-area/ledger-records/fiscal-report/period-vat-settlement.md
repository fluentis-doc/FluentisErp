---
title: Periodični obračun PDV-a (obrazac)
sidebar_position: 5
---

Ovim postupkom ispisa izračunava se pretporez i obveza PDV-a za referentno razdoblje. Za ovaj izvještaj nije obavezno da su PDV registri za to razdoblje već ispisani. Međutim, kako bi se prenio eventualni porezni kredit iz prethodnog razdoblja, potrebno je da je periodični obračun PDV-a za prethodno razdoblje već konačno ispisan (ili da je izvršen ručni unos u tablicu [**Uplate PDV-a**](/docs/finance-area/declarations/declarations/vat-payment), čime se postiže isti rezultat kao i blokiranjem PDV razdoblja u računovodstvu). U suprotnom se ispis i dalje može izvršiti, ali bez prijenosa poreznog kredita iz prethodnog mjeseca ili tromjesečja.

Potrebno je postaviti referentno razdoblje i godinu (razdoblje može biti mjesečno ili tromjesečno, ovisno o učestalosti periodičnog obračuna PDV-a definiranoj u [**računovodstvenim parametrima (knjiženja)**](/docs/configurations/parameters/finance/accounting-parameters));

iz padajućeg izbornika odabrati PDV registar u koji će se ispisati obračun:

Ispis se može izvršiti na kraju prodajnog registra ili u zasebnom zbirnom registru (preporučena opcija).

:::tip[Upravljanje godišnjim predujmom PDV-a]
Ako je odabrano posljednje razdoblje u godini, omogućit će se ispis aktiviranjem oznake **Izračun predujma PDV-a**. U tom će slučaju izvještaj obuhvatiti samo knjiženja do datuma 20/12/gggg.

Ovaj način izračuna predujma odnosi se na takozvanu **analitičku metodu**, koja je jedina od triju metoda predviđenih propisima podržana u sustavu.

Ako upotrebljavate oznaku Izračun predujma, preporučuje se da NE aktivirate i oznaku *Konačno*. Naime, osobito kod mjesečnih obveznika, bit će potrebno ispisati i cjeloviti obračun za mjesec prosinac.

Stoga oznaku Konačno (koja blokira izmjene podataka za razdoblje) treba aktivirati prilikom ispisa cjelovitog obračuna za prosinac.

Prilikom ispisa cjelovitog obračuna za prosinac moguće je i **ručno unijeti iznos uplaćenog predujma** kako bi se on odbio od eventualne obveze za prosinac.

Polje predviđeno za odbitak predujma jest redak VP20 – Uplaćeni predujam, dostupan u obrascu [**Periodična prijava PDV-a**](/docs/finance-area/declarations/declarations/periodical-vat-declaration).
:::

**Datum uplate / Način uplate:** Ova polja (datum koji se zatim prikazuje u tekstualnom nizu) omogućuju prikaz napomene o datumu i načinu uplate poreza na ispisu. Mogu se i izmijeniti kako bi se prikazala proizvoljna napomena.

**Prikaži zaglavlje:** Oznaka je prema zadanim postavkama aktivirana. Deaktivira se samo ako poduzeće još uvijek ispisuje na obrasce DDTti.

**Konačni ispis:** Aktiviranjem ove oznake ispis postaje konačan, čime se blokira odgovarajuće PDV razdoblje i ažuriraju brojači stranica registra u koji se ispisuje obračun. Osim toga, omogućuje se aktivacija donjeg odjeljka za automatska prijenosna knjiženja. Referentno razdoblje također se mijenja tako da odgovara razdoblju koje slijedi nakon posljednjeg konačno ispisanog razdoblja, a mogućnost odabira broja primjeraka za ispis bit će onemogućena.

Izvršavanje pretpregleda konačnog ispisa nije dovoljno za blokiranje razdoblja i ažuriranje brojača. Tek izvršavanjem fizičkog postupka ispisa blokira se razdoblje u računovodstvu i ažurira brojač stranica u tablici PDV registri. Pritom nije važno hoće li postupak ispisa biti uspješno dovršen ili ne; ispis se može izvršiti i u datoteku.

Konačni ispis omogućuje aktivaciju opcije **Knjiženje obračuna PDV-a** (salda za razdoblje). Aktiviranjem ove opcije aplikacija prikazuje popis konta koja će se upotrijebiti (preuzimaju se iz računovodstvenih parametara), a korisnik treba samo potvrditi računovodstveni predložak i referentne datume. Nakon izvršavanja postupka ispisa u računovodstvu će se dodati dva prijenosna knjiženja: za ulazni i izlazni PDV, na analitička konta obveze/potraživanja za PDV u okviru konta države za PDV.

![](/img/it-it/finance-area/ledger-records/fiscal-report/period-vat-settlement/image02.png)

- **Konto Protustavka kamata na tromjesečni obračun PDV-a:** Vidljiv je samo ako je poduzeće u općim računovodstvenim parametrima definirano kao tromjesečni obveznik. Upotrebljava se za knjiženje kamata na trošak.

- **Oznaka Upotrijebi analitička konta PDV-a:** Ako je ova opcija aktivirana, Fluentis neće upotrebljavati analitička konta ulaznog i izlaznog PDV-a iz sljedeća dva polja za objedinjeno knjiženje cjelokupnog ulaznog i izlaznog PDV-a na ta konta. Umjesto toga, rasporedit će iznose ulaznog i izlaznog PDV-a izravno prema [**novom polju Analitički konto PDV-a**](/docs/configurations/parameters/finance/accounting-parameters#griglia-dei-tipi-movimento-delle-causali-contabili) iz redaka PDV-a/poreza računovodstvenih knjiženja. Samo za retke u kojima je ovo novo polje prazno upotrebljavat će se zadana analitička konta iz dvaju polja obrasca.

## Poništavanje konačno ispisanog periodičnog obračuna PDV-a

<details>
<summary>**Kako mogu deblokirati konačno ispisani periodični obračun PDV-a?** Kliknite za proširenje.</summary>

1. U obrascu Administracija > PRIJAVE > **Uplate PDV-a**, u kojem su prikazana sva razdoblja za koja postoji konačno ispisani obračun, odaberite razdoblje (možete odabrati i više njih) koje želite deblokirati i kliknite gumb **Izbriši obračune PDV-a**.

2. Ako je prilikom konačnog obračuna bila aktivirana opcija za automatska prijenosna knjiženja, uobičajeno će se prikazati poruka koja potvrđuje njihovo automatsko brisanje. Također će se prikazati upozorenje da je potrebno ručno izbrisati zapis za odgovarajuće razdoblje u obrascu [**Periodična prijava PDV-a**](/docs/finance-area/declarations/declarations/periodical-vat-declaration), koji je automatski izrađen prilikom pokretanja konačnog obračuna.

3. Kao što je navedeno u prethodnoj točki, ručno izbrišite zapis za odgovarajuće razdoblje u obrascu **Periodična prijava PDV-a**. Napominjemo da se u ovoj tablici pohranjuju podaci za upravljanje ručnim poljima obračuna (prijenos poreznog kredita, prijeboj itd.).

4. Vratite brojač stranica i datum posljednjeg ispisa za PDV zapis u koji se ispisuju periodični obračuni (u bazi podataka FastStart to je obično registar s oznakom *RIE*). Otvorite tablicu [**PDV registri**](/docs/configurations/tables/finance/vat-books), pronađite zapis koji želite vratiti u prethodno stanje (npr. *RIE*) i ručno ispravite sljedeća polja za tekuću godinu u donjoj tablici s detaljima: **Posljednja ispisana stranica** i **Datum posljednjeg ispisa**.

5. Ako se periodični obračuni PDV-a ispisuju na kraju redovnog PDV zapisa (primjerice, prodajnog ili nabavnog), kao i u svim slučajevima kada je potrebno izmijeniti PDV kretanja za koja su, osim obračuna PDV-a, i zapisi već konačno ispisani, u tablici **PDV registri** kliknite gumb **Poništi konačne ispise** na vrpci izbornika.

   Prikazat će se skočni prozor u kojem je potrebno odabrati i potvrditi razdoblje koje želite deblokirati te PDV zapis koji želite deblokirati.

   Ako je potrebno deblokirati više razdoblja za određeni zapis, preporučuje se postupno deblokiranje svih razdoblja, uključujući eventualna međurazdoblja, počevši od najnovijeg prema najstarijem.

   Zatim ručno vratite prethodne vrijednosti sljedećih podataka: *posljednja ispisana stranica, datum posljednjeg ispisa i posljednji PDV protokol*.

</details>

:::important Vidi također
[**VIDEO UPUTE ZA FISKALNE ISPise**](/docs/video/finance/intro)
:::