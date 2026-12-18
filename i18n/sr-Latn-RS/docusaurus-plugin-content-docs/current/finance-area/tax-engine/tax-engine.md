---
title: Poreski mehanizam TAX
sidebar_label: Poreski mehanizam TAX
sidebar_position: 11
---

## Uvod

U Fluentisu 2025 implementirano je novo upravljanje oporezivanjem u dokumentima.

Cilj je:
- omogućiti primenu više poreza na isti red artikla/troška;
- generalizovati logiku obračuna i primene tih poreza u dokumentima, čime se napušta logika prioriteta određivanja vrednosti prema kupcu/dobavljaču, a zatim artiklu, koja se primenjivala u prethodnim verzijama aplikacije.

Prilikom početne konfiguracije svakog [**preduzeća**](/docs/configurations/tables/general-settings/company), na kartici administrativnih podešavanja moguće je **odabrati mehanizam koji će se koristiti (VAT ili TAX)** i odgovarajuću poresku lokalizaciju:

- Poreski mehanizam **VAT** obuhvata dosadašnju konfiguraciju PDV-a koja se oduvek koristila u Fluentisu.
- Nova konfiguracija **TAX** aktivira novo upravljanje oporezivanjem.

Nakon podešavanja poreskog mehanizma *TAX* aktiviraće se tabela **Tip oporezivanja partnera**, koja omogućava definisanje karakteristika preduzeća za svaki porez koji se koristi u odabranoj lokalizaciji, ako je to potrebno.

## Potrebna konfiguracija tabela

### TIP OPOREZIVANJA DOKUMENATA (u administrativnom području)

Ova tabela nije obavezna, a omogućava definisanje liste tipova oporezivanja koji se mogu povezati sa svim tipovima dokumenata u Fluentisu, kako u oblasti nabavke tako i u oblasti prodaje.

Primeri:

01 - Domaće

02 - Uvoz / Izvoz

### TIP OPOREZIVANJA PARTNERA (u administrativnom području)

Ova tabela nije obavezna, ali se preporučuje. Omogućava definisanje tipova oporezivanja partnera (odnosno druge ugovorne strane, kao što su, na primer, savezna država ili opština u SAD-u). Naime, poznato je da se Sales Tax može istovremeno sastojati od poreza koje propisuje više različitih nadležnih organa.

Za razliku od prethodne tabele, svaki tip oporezivanja mora biti povezan sa tipom poreza koji se primenjuje.

### TIP OPOREZIVANJA NABAVNOG ARTIKLA (u logističkom području)

U ovoj tabeli moguće je definisati listu tipova oporezivanja koji će se povezivati sa artiklima radi upravljanja oporezivanjem u dokumentima iz oblasti nabavke.

Primeri kategorija mogu biti gotovi proizvodi, poluproizvodi i sirovine, koji podležu različitim porezima, kao i usluge itd.

U **tabeli ispod** tipova oporezivanja moguće je definisati koji su tipovi poreza povezani sa tim tipom, uz mogućnost povezivanja sa određenom državom ili jurisdikcijom.

### TIP OPOREZIVANJA PRODAJNOG ARTIKLA (u logističkom području)

Isto kao prethodna tabela, ali namenjena tipovima oporezivanja koji se povezuju sa artiklima za korišćenje u oblasti prodaje.

### ŠIFARNIK KUPACA/DOBAVLJAČA

U šifarniku kupaca/dobavljača više neće biti moguće navesti samo jednu stopu PDV-a, već će se moći povezati lista tipova oporezivanja partnera.

U tabeli je moguće odabrati više tipova oporezivanja ako su povezani sa različitim državama ili jurisdikcijama (na primer, u slučaju više proizvodnih pogona ili različitih odredišta robe).

(Polja su vidljiva samo ako je za preduzeće aktivirano upravljanje porezima TAX.)

### ŠIFARNIK ARTIKALA

U šifarniku artikala, na kartici Administracija, svakom artiklu moguće je dodeliti njegov tip oporezivanja za nabavku i/ili prodaju.

(Polja su vidljiva samo ako je za preduzeće aktivirano upravljanje porezima TAX.)

### ŠABLONI GLAVNE KNJIGE

Na kartici *Detalji knjiženja* dodat je novi odeljak za omogućavanje vidljivosti polja na **novoj kartici Artikli**.

## TABELA POREZA (u administrativnom području)

Ova tabela prikazuje listu poreza kojima se upravlja za aktivnu lokalizaciju.

**Šifra-Opis**: elementi koji će biti dostupni za odabir u svim dokumentima.

**Zvanična šifra**: obavezno polje. Sadrži šifru koja se koristi za slanje digitalizovanih dokumenata (npr. šifra za SdI ili neki drugi sistem elektronskog fakturisanja).

**Država štampe**: referentna država za izveštavanje, što je obično država samog preduzeća.

**Država MOSS**: referentna država za transakcije OSS/MOSS i povezane prijave.

**Jurisdikcija**: omogućava povezivanje poreza sa određenom jurisdikcijom primene.

**Tip poreza**: svaki porez pripada unapred definisanom tipu poreza za aktivnu poresku lokalizaciju. Moguće su, na primer, akcize, PDV, porezi po odbitku, Sales Tax, jednofazni porez ili drugi tipovi poreza. Za svaki tip poreza unapred se definišu redosled primene, tip obračuna (po redu ili po dokumentu) i tip zaokruživanja.

**Poreska kategorija**: jednostavna kategorija koja se dodeljuje porezu i unapred je definisana za aktivnu lokalizaciju.

**Poreska osnovica za obračun**: logika obračuna poreske osnovice. Lista je unapred definisana za aktivnu lokalizaciju.

**Isključi iz automatskog šablona**: oznaka kojom se ovaj porez isključuje iz eventualnih naknadnih automatskih šablona.

**Porez za automatski šablon**: polje za definisanje poreza koji će se koristiti u automatski kreiranim knjiženjima.

**PDV**: ako je porez koji se konfiguriše PDV, u ovom polju moguće je povezati postojeću stopu PDV-a i u računovodstvu popuniti i stare objekte/svojstva.

**U prodaji/pri nabavci**: u ova dva polja definišemo da li će se porez koristiti u oblasti nabavke, prodaje ili u obe oblasti.

**Fiksni iznos**: ovom oznakom određuje se da je porez fiksni iznos, a ne procenat.

**Može se menjati**: ovom oznakom određuje se da korisnik može ručno menjati porez predložen u dokumentima.

**Prenos poreske obaveze (Reverse charge)**: služi za prepoznavanje poreza, najčešće PDV-a, koji su povezani sa primenom mehanizma prenosa poreske obaveze.

**Dozvoli poreze sa vrednošću 0 u glavnoj knjizi**: omogućava popunjavanje analitičkog konta poreza čak i kada je vrednost poreza nula.

**Poreska prijava**: omogućava uključivanje poreza u poreske prijave.

**Van EU-a**: služi za označavanje poreza, najčešće PDV-a, čija vrednost ne treba da se prikazuje u Intrastatu.

**Ograničenje prema periodu važenja**: aktiviranjem ove oznake onemogućuju se sledeća dva polja, **Minimalna poreska osnovica** i **Maksimalna poreska osnovica**, a aktivira se nova kartica **Ograničenja poreza prema periodu važenja**.

**Procenat osnovice**: uobičajeno je postavljen na 100 %. Služi za određivanje procentualnog udela poreske osnovice na koji se porez primenjuje (npr. porez po odbitku od 23 % na 50 % osnovice).

**Minimalna poreska osnovica**: služi za određivanje minimalnog iznosa ispod kojeg se porez ne obračunava.

**Maksimalna poreska osnovica**: služi za određivanje maksimalnog iznosa poreske osnovice.

**Odloženi PDV**: označava da je reč o PDV-u kod kojeg pravo na odbitak, odnosno obaveza obračuna, nastaje u trenutku plaćanja.

**Napomene**: eventualne napomene o porezu koje je prema potrebi moguće prikazati u izveštajima/datotekama.

Na dnu obrasca nalaze se tri (ili četiri) podkartice.

Na prvoj kartici **Vrednosti i važenje** moguće je postaviti procenat (ili fiksni iznos) poreza, procenat neodbitnog poreza i raspon datuma važenja tog procenta. Dodato je i polje sa opisom koji važi za odabrani period.

Na drugoj kartici **Konta** moguće je za svaki tip knjiženja PDV-a/poreza odrediti koja će se analitička konta koristiti pri nabavci/prodaji (uključujući odloženi PDV pri nabavci/prodaji).

Na trećoj kartici **Ograničenja poreza prema periodu važenja**, koja je aktivna samo kada je za porez uključena oznaka **Ograničenje prema periodu važenja**, moguće je postaviti donju i gornju granicu i povezati ih sa rasponom datuma važenja. Ti rasponi datuma ne smeju se preklapati. Osim toga, dostupna je mogućnost postavljanja kursa za preračun tih ograničenja. To se, na primer, odnosi na ograničenje definisano u UVT-u (unit tax value), odnosno vrednosti koja odgovara određenom iznosu u dolarima, a koja se menja iz godine u godinu.

Četvrta kartica **Specifikacije za prijavu** vidljiva je samo ako su za poresku lokalizaciju preduzeća predviđena posebna povezivanja sa šiframa poreskih prijava (npr. različita polja godišnje prijave PDV-a za italijansku lokalizaciju).

## MATRICA PRIMENE POREZA (u administrativnom području)

U ovom obrascu detaljno se definišu pravila dodeljivanja pojedinih poreza.

**Šifra-Opis**: elementi koji razlikuju pojedine redove konfiguracije.

**Redosled**: logički redosled primene pravila.

**Tip poreza**: tip poreza na koji se pravilo odnosi.

**Primenjuje se u prodaji**: ako je oznaka aktivirana, pravilo se primenjuje u oblasti prodaje, a u suprotnom u oblasti nabavke.

**Domaće**: označava da li se pravilo primenjuje na dokumente u kojima su država isporučioca i država primaoca jednake.

**EU**: označava da li se pravilo primenjuje na dokumente u kojima se država isporučioca i država primaoca razlikuju, ali su obe države članice EU-a.

**Uvoz/Izvoz**: označava da li se pravilo primenjuje na dokumente u kojima se država isporučioca i država primaoca razlikuju, a jedna ili obe države nisu članice EU-a.

**Trougaona transakcija**: nije u upotrebi.

Sledeća polja omogućavaju uključivanje ili isključivanje kriterijuma koji će se primenjivati u matrici dodeljivanja poreza. U osnovi, njihovim aktiviranjem omogućava se prikaz odgovarajućih kolona u donjoj tabeli.

Dostupne su sledeće opcije:

- *Tip oporezivanja preduzeća*
- *Država kupca*
- *Država prodavca*
- *Tip oporezivanja partnera*
- *Tip oporezivanja dokumenta*
- *Tip oporezivanja nabavnog artikla*
- *Tip oporezivanja prodajnog artikla*
- *Jurisdikcije*
- *Tip otpreme*
- *Poreska kategorija poreza*

Poslednja dva polja predstavljaju **raspon datuma važenja konfiguracije**. Nije moguće definisati dva pravila koja važe u istom rasponu datuma za isti porez, nabavku ili prodaju i teritorijalno područje.

U **donjoj tabeli** definišu se detaljni redovi sa porezima koji će se primenjivati za svaku pojedinačnu kombinaciju.

Primer:

Za dokumente tipa *Domaće* primenićemo federalni Sales Tax od 6 % ako je partner (druga ugovorna strana) tipa *Oporezivi*, dok ćemo primeniti stopu od 0 % ako je partner tipa *Oslobođeni*.

Zaključno, ovaj obrazac omogućava definisanje svih mogućih kombinacija prema kriterijumima koji su prethodno definisani u drugim tabelama.

## Upravljanje nabavnim i prodajnim dokumentima

Aktiviranjem poreskog mehanizma sa logikom TAX u različitim nabavnim/prodajnim dokumentima više se neće prikazivati klasično polje PDV-a u redu artikla. Umesto njega prikazivaće se tabela poreza koji se primenjuju prema korišćenoj konfiguraciji.

## Upravljanje knjiženjima i računovodstvenim zapisima

Kako bi se u računovodstvenim knjiženjima u potpunosti iskoristile mogućnosti novih konfiguracija, a posebno tabela koje se odnose na tipove oporezivanja nabavnih/prodajnih artikala, za preduzeća koja koriste konfiguraciju *TAX* predviđena je nova kartica **Artikli** u računovodstvenim knjiženjima. Pomoću konfiguracija dostupnih u računovodstvenom šablonu moguće ju je postaviti kao početnu karticu računovodstvenog knjiženja.

Cilj je omogućiti korisniku da za svaki tip dokumenta koji uključuje oporezivanje detaljno odabere koji je tip artikla nabavio ili prodao, primenjujući iste karakteristike i logiku kao u izlaznom i ulaznom poslovnom ciklusu.

Nakon čuvanja reda na kartici *Artikli*, Fluentis će na kartici *Knjiženje* prikazati novu tabelu **Porezi** (umesto uobičajene tabele PDV-a), u kojoj će biti prikazana lista poreza obračunatih za to knjiženje.

Odgovarajućom konfiguracijom analitičkih konta u računovodstvenoj šemi šablona (povezanih sa logikom tipova iznosa koji se odnose na poreze) moguće je računovodstveno odvojeno evidentirati iznose pojedinih poreza u odnosu na iznose reda nabavljenog artikla.

Na primer, poreska osnovica za obračun akcize proizlazi iz količine nabavljenog artikla, na koju se primenjuje fiksni jedinični iznos. S druge strane, poresku osnovicu za PDV čini neto vrednost nabavke (cena pomnožena količinom), uvećana za iznos akcize koja se primenjuje sa prioritetom pri nabavci.

## POSEBNOSTI ZA LOKALIZACIJU SAD-a

Samo za lokalizaciju SAD-a, među administrativnim tabelama dodata je **tabela Tipovi povezanosti (Nexus types)**.

U ovoj tabeli moguće je definisati različite tipove povezanosti (*nexus*) i odgovarajuća logička podešavanja za njihovu aktivaciju.

Definišu se šifra i opis pravila (na primer *Physical nexus* – fizička povezanost ili *Economic Nexus* – ekonomska povezanost), a zatim se povezuju sa jednom od dostupnih oznaka koja određuje logiku primene.

Dostupni su sledeći tipovi povezanosti:

- Fizičko prisustvo
- Ekonomska povezanost
- Povezanost na osnovu pripadnosti
- Povezanost putem internet tržišta

U tabeli **Preduzeća** dostupna je posebna kartica za unos i aktivaciju povezanosti (*nexus*) za različite regione (odnosno savezne države) SAD-a.

Kada region kupca (ili dobavljača) nije obuhvaćen aktivnim povezivanjima na datum dokumenta koji se obrađuje, Fluentis će na redove dokumenta primeniti stopu oslobođenja od poreza zbog nepostojanja povezanosti (*nexus exemption*). Odgovarajuća stopa određuje se na osnovu posebnog poreza čija je poreska kategorija *Oslobođenje zbog nepostojanja povezanosti*.

Na isti način moguće je definisati:

- porez za oslobođenje partnera, koji se koristi kada partner na datum dokumenta ima važeći tip oslobođenja;
- porez za oslobođenje prema tipu oporezivanja artikla, konfigurisan za svaki region (odnosno saveznu državu SAD-a).

Algoritam primene poreza funkcioniše na sledeći način:

Kada je reč o dokumentu tipa *Domaće* (odnosno kada se prodaja ili nabavka odvija unutar iste države – SAD-a; za ostale tipove dokumenata direktno se proverava matrica konfiguracije poreza), Fluentis u tabeli preduzeća proverava da li postoji povezanost (*nexus*) za region (saveznu državu) odredišta robe. Ako ona nije definisana ili ako je reč o nabavci, proverava se region partnera.

Ako povezanost (*nexus*) ne postoji, primenjuje se tabela oslobođenja. U suprotnom se proverava eventualno oslobođenje partnera. Ako oslobođenje postoji, primenjuje se odgovarajući porez. Ako ne postoji, proverava se tip oporezivanja nabavnog/prodajnog artikla. Ako za region odredišta robe (ili, ako nije definisan odnosno ako je reč o nabavci, za region partnera) postoji oslobođenje za artikal, primenjuje se odgovarajući porez. U suprotnom se proverava matrica primene poreza.

**Napomena:** Svaka savezna država SAD-a može samostalno odlučiti da li će oporezivati određene tipove artikala. Na primer, usluge čišćenja oslobođene su poreza na Floridi, ali se oporezuju u Kaliforniji i državi Njujork.