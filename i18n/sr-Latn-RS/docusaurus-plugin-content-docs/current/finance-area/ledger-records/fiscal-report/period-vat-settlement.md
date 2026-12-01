---
title: Periodični obračun PDV-a (obrazac)
sidebar_position: 5
---

Ovim postupkom štampe izračunavaju se prethodni porez i obaveza za PDV za referentni period. Za ovaj izveštaj nije neophodno da su PDV registri za taj period već odštampani. Međutim, da bi se preneo eventualni poreski kredit iz prethodnog perioda, potrebno je da je periodični obračun PDV-a za prethodni period već konačno odštampan (ili da je izvršen ručni unos u tabelu [**Uplate PDV-a**](/docs/finance-area/declarations/declarations/vat-payment), čime se postiže isti rezultat kao i blokiranjem PDV perioda u računovodstvu). U suprotnom, štampa se i dalje može izvršiti, ali bez prenosa poreskog kredita iz prethodnog meseca ili tromesečja.

Potrebno je postaviti referentni period i godinu (period može biti mesečni ili tromesečni, u zavisnosti od učestalosti periodičnog obračuna PDV-a definisane u [**računovodstvenim parametrima (knjiženja)**](/docs/configurations/parameters/finance/accounting-parameters));

iz padajućeg menija odabrati PDV registar u koji će se odštampati obračun:

Štampa se može izvršiti na kraju prodajnog registra ili u zasebnom zbirnom registru (preporučena opcija).

:::tip[Upravljanje godišnjim avansom PDV-a]
Ako je odabran poslednji period u godini, štampa će biti omogućena aktiviranjem oznake **Obračun avansa PDV-a**. U tom slučaju izveštaj će obuhvatiti samo knjiženja do datuma 20/12/gggg.

Ovaj način obračuna avansa odnosi se na takozvanu **analitičku metodu**, koja je jedina od tri metode predviđene propisima podržana u sistemu.

Ako koristite oznaku Obračun avansa, preporučuje se da NE aktivirate i oznaku *Konačno*. Naime, naročito kod mesečnih obveznika, biće potrebno odštampati i kompletan obračun za mesec decembar.

Zato oznaku Konačno (koja blokira izmene podataka za period) treba aktivirati prilikom štampe kompletnog obračuna za decembar.

Prilikom štampe kompletnog obračuna za decembar moguće je i **ručno uneti iznos uplaćenog avansa** kako bi se on odbio od eventualne obaveze za decembar.

Polje predviđeno za odbitak avansa jeste red VP20 – Uplaćeni avans, dostupan u obrascu [**Periodična prijava PDV-a**](/docs/finance-area/declarations/declarations/periodical-vat-declaration).
:::

**Datum uplate / Način uplate:** Ova polja (datum koji se zatim prikazuje u tekstualnom nizu) omogućavaju prikaz napomene o datumu i načinu uplate poreza na štampi. Mogu se i izmeniti kako bi se prikazala proizvoljna napomena.

**Prikaži zaglavlje:** Oznaka je podrazumevano aktivirana. Deaktivira se samo ako preduzeće još uvek štampa na obrasce DDTti.

**Konačna štampa:** Aktiviranjem ove oznake štampa postaje konačna, čime se blokira odgovarajući PDV period i ažuriraju brojači stranica registra u koji se štampa obračun. Osim toga, omogućava se aktiviranje donjeg odeljka za automatska prenosna knjiženja. Referentni period se takođe menja tako da odgovara periodu koji sledi nakon poslednjeg konačno odštampanog perioda, a mogućnost izbora broja primeraka za štampu biće onemogućena.

Izvršavanje pregleda konačne štampe nije dovoljno za blokiranje perioda i ažuriranje brojača. Tek izvršavanjem fizičkog postupka štampe blokira se period u računovodstvu i ažurira brojač stranica u tabeli PDV registri. Pritom nije važno da li će postupak štampe biti uspešno završen ili ne; štampa se može izvršiti i u datoteku.

Konačna štampa omogućava aktiviranje opcije **Knjiženje obračuna PDV-a** (salda za period). Aktiviranjem ove opcije aplikacija prikazuje spisak konta koja će se koristiti (preuzimaju se iz računovodstvenih parametara), a korisnik treba samo da potvrdi računovodstveni šablon i referentne datume. Nakon izvršavanja postupka štampe u računovodstvu će biti dodata dva prenosna knjiženja: za ulazni i izlazni PDV, na analitička konta obaveze/potraživanja za PDV u okviru konta države za PDV.

![](/img/it-it/finance-area/ledger-records/fiscal-report/period-vat-settlement/image02.png)

- **Konto protivstavke kamata na tromesečni obračun PDV-a:** Vidljiv je samo ako je preduzeće u opštim računovodstvenim parametrima definisano kao tromesečni obveznik. Koristi se za knjiženje kamata na trošak.

- **Oznaka Koristi analitička konta PDV-a:** Ako je ova opcija aktivirana, Fluentis neće koristiti analitička konta ulaznog i izlaznog PDV-a iz sledeća dva polja za objedinjeno knjiženje celokupnog ulaznog i izlaznog PDV-a na ta konta. Umesto toga, rasporediće iznose ulaznog i izlaznog PDV-a direktno prema [**novom polju Analitički konto PDV-a**](/docs/configurations/parameters/finance/accounting-parameters#griglia-dei-tipi-movimento-delle-causali-contabili) iz redova PDV-a/poreza računovodstvenih knjiženja. Samo za redove u kojima je ovo novo polje prazno koristiće se podrazumevana analitička konta iz dva polja obrasca.

## Poništavanje konačno odštampanog periodičnog obračuna PDV-a

<details>
<summary>**Kako mogu da deblokiram konačno odštampan periodični obračun PDV-a?** Kliknite za proširenje.</summary>

1. U obrascu Administracija > PRIJAVE > **Uplate PDV-a**, u kojem su prikazani svi periodi za koje postoji konačno odštampan obračun, odaberite period (možete odabrati i više njih) koji želite da deblokirate i kliknite na dugme **Izbriši obračune PDV-a**.

2. Ako je prilikom konačnog obračuna bila aktivirana opcija za automatska prenosna knjiženja, uobičajeno će se prikazati poruka koja potvrđuje njihovo automatsko brisanje. Takođe će se prikazati upozorenje da je potrebno ručno izbrisati zapis za odgovarajući period u obrascu [**Periodična prijava PDV-a**](/docs/finance-area/declarations/declarations/periodical-vat-declaration), koji je automatski kreiran prilikom pokretanja konačnog obračuna.

3. Kao što je navedeno u prethodnoj tački, ručno izbrišite zapis za odgovarajući period u obrascu **Periodična prijava PDV-a**. Napominjemo da se u ovoj tabeli čuvaju podaci za upravljanje ručnim poljima obračuna (prenos poreskog kredita, prebijanje itd.).

4. Vratite brojač stranica i datum poslednje štampe za PDV zapis u koji se štampaju periodični obračuni (u bazi podataka FastStart to je obično registar sa oznakom *RIE*). Otvorite tabelu [**PDV registri**](/docs/configurations/tables/finance/vat-books), pronađite zapis koji želite da vratite u prethodno stanje (npr. *RIE*) i ručno ispravite sledeća polja za tekuću godinu u donjoj tabeli sa detaljima: **Poslednja odštampana stranica** i **Datum poslednje štampe**.

5. Ako se periodični obračuni PDV-a štampaju na kraju redovnog PDV registra (na primer, prodajnog ili nabavnog), kao i u svim slučajevima kada je potrebno izmeniti PDV kretanja za koja su, osim obračuna PDV-a, i zapisi već konačno odštampani, u tabeli **PDV registri** kliknite na dugme **Poništi konačne štampe** na traci menija.

   Prikazaće se iskačući prozor u kojem je potrebno odabrati i potvrditi period koji želite da deblokirate i PDV registar koji želite da deblokirate.

   Ako je potrebno deblokirati više perioda za određeni registar, preporučuje se postupno deblokiranje svih perioda, uključujući eventualne međuperiode, počevši od najnovijeg prema najstarijem.

   Zatim ručno vratite prethodne vrednosti sledećih podataka: *poslednja odštampana stranica, datum poslednje štampe i poslednji PDV protokol*.

</details>

:::important Vidi takođe
[**VIDEO UPUTSTVA ZA FISKALNE ŠTAMPE**](/docs/video/finance/intro)
:::