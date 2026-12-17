---
title: Utovar artikla
sidebar_position: 1
---

:::important Čemu služi
Funkcija **Utovar artikla** omogućava precizno evidentiranje prijema artikala u skladište. Ovim postupkom operateri mogu skenirati barkod artikla i skladišne lokacije, uneti količinu za prijem te, u slučaju artikala koji se vode po lotovima, navesti i odgovarajući lot. Nakon potvrde operacije automatski se kreira skladišno knjiženje, čime se obezbeđuje efikasno upravljanje zalihama i potpuna sledljivost.
:::

Ova procedura koristi se za kreiranje skladišnog knjiženja prijema artikla na određenu skladišnu lokaciju.

U polju **Barkod** operater treba da očita barkod artikla, a zatim barkod skladišne lokacije na koju želi da zaprimi artikl.

Nakon toga potrebno je uneti količinu za knjiženje, a nakon potvrde automatski će se kreirati odgovarajuće skladišno knjiženje.

Ako se artikl vodi po lotovima, prikazaće se dodatno polje za unos lota koji se zaprima.

Takođe je moguće odštampati etiketu artikla pomoću dugmeta **Štampa** ili prikazati pregled štampe direktno na terminalu pomoću dugmeta **Pregled**.

Dugme **Obriši sve** omogućava brisanje svih unetih podataka iz obrasca.

:::note Napomena
*Šifra artikla* i *Lot* moraju postojati u šifarnicima sistema Fluentis.
:::

**Parametri ulaza/izlaza robe** koje je potrebno definisati u tabeli [Parametri ulaza/izlaza robe po korisniku](/docs/configurations/parameters/general-parameters/deliverynotes-grouping).

| Područje | Modul | Obrazac |
| :-- | :-- | :-- |
| WM | Fluentis.FluentisErp.Mvvm.WM.Views | LoadItem |

:::note Napomena
Ako je u parametrima [Skladište ulaza/izlaza po korisniku](/docs/configurations/parameters/general-parameters/deliverynotes-grouping) korisniku dodeljeno samo jedno skladište (šablon), ono će biti predloženo kao podrazumevano, ali će ga biti moguće promeniti i odabrati drugo. Ako mu je dodeljeno više skladišta, nijedno neće biti predloženo, a korisnik će moći da odabere samo jedno od konfigurisanih skladišta. Ako u parametrima korisniku nije dodeljeno nijedno skladište (šablon), neće biti predložena nikakva vrednost i biće moguće odabrati bilo koju od dostupnih vrednosti (za šablone samo one za ulaz bez protivstavke).
:::

Za sve informacije o načinu kodiranja barkodova koji se očitavaju u polju **Barkod**, pogledajte dokumentaciju za [Tokenizer barkodova](/docs/configurations/tables/general-settings/barcode-tokenizer).