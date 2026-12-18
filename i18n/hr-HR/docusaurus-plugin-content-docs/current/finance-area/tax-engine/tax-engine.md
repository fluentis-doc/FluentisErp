---
title: Porezni mehanizam TAX
sidebar_label: Porezni mehanizam TAX
sidebar_position: 11
---

## Uvod

U Fluentisu 2025 implementirano je novo upravljanje oporezivanjem u dokumentima.

Cilj je:
- omogućiti primjenu više poreza na isti redak artikla/troška;
- generalizirati logiku izračuna i primjene tih poreza u dokumentima, čime se napušta logika prioriteta određivanja vrijednosti prema kupcu/dobavljaču, a zatim artiklu, koja se primjenjivala u prethodnim verzijama aplikacije.

Prilikom početne konfiguracije svakog [**poduzeća**](/docs/configurations/tables/general-settings/company), na kartici administrativnih postavki moguće je **odabrati mehanizam koji će se koristiti (VAT ili TAX)** i odgovarajuću poreznu lokalizaciju:

- Porezni mehanizam **VAT** obuhvaća dosadašnju konfiguraciju PDV-a koja se oduvijek koristila u Fluentisu.
- Nova konfiguracija **TAX** aktivira novo upravljanje oporezivanjem.

Nakon postavljanja poreznog mehanizma *TAX* aktivirat će se tablica **Vrsta oporezivanja partnera**, koja omogućuje definiranje karakteristika poduzeća za svaki porez koji se koristi u odabranoj lokalizaciji, ako je to potrebno.

## Potrebna konfiguracija tablica

### VRSTA OPOREZIVANJA DOKUMENATA (u administrativnom području)

Ova tablica nije obavezna, a omogućuje definiranje popisa vrsta oporezivanja koje se mogu povezati sa svim vrstama dokumenata u Fluentisu, kako u području nabave tako i u području prodaje.

Primjeri:

01 - Domaće

02 - Uvoz / Izvoz

### VRSTA OPOREZIVANJA PARTNERA (u administrativnom području)

Ova tablica nije obavezna, ali se preporučuje. Omogućuje definiranje vrsta oporezivanja partnera (odnosno druge ugovorne strane, kao što su, primjerice, savezna država ili općina u SAD-u). Naime, poznato je da se Sales Tax može istodobno sastojati od poreza koje propisuje više različitih nadležnih tijela.

Za razliku od prethodne tablice, svaka vrsta oporezivanja mora biti povezana s vrstom poreza koji se primjenjuje.

### VRSTA OPOREZIVANJA NABAVNOG ARTIKLA (u logističkom području)

U ovoj tablici moguće je definirati popis vrsta oporezivanja koje će se povezivati s artiklima radi upravljanja oporezivanjem u dokumentima nabavnog područja.

Primjeri kategorija mogu biti gotovi proizvodi, poluproizvodi i sirovine, koji podliježu različitim porezima, kao i usluge itd.

U **tablici ispod** vrste oporezivanja moguće je definirati koje su vrste poreza povezane s tom vrstom, uz mogućnost povezivanja s određenom državom ili jurisdikcijom.

### VRSTA OPOREZIVANJA PRODAJNOG ARTIKLA (u logističkom području)

Isto kao prethodna tablica, ali namijenjena vrstama oporezivanja koje se povezuju s artiklima za korištenje u prodajnom području.

### ŠIFARNIK KUPACA/DOBAVLJAČA

U šifarniku kupaca/dobavljača više neće biti moguće navesti samo jednu stopu PDV-a, već će se moći povezati popis vrsta oporezivanja partnera.

U tablici je moguće odabrati više vrsta oporezivanja ako su povezane s različitim državama ili jurisdikcijama (primjerice, u slučaju više proizvodnih pogona ili različitih odredišta robe).

(Polja su vidljiva samo ako je za poduzeće aktivirano upravljanje porezima TAX.)

### ŠIFARNIK ARTIKALA

U šifarniku artikala, na kartici Administracija, svakom je artiklu moguće dodijeliti njegovu vrstu oporezivanja za nabavu i/ili prodaju.

(Polja su vidljiva samo ako je za poduzeće aktivirano upravljanje porezima TAX.)

### PREDLOŠCI GLAVNE KNJIGE

Na kartici *Detalji knjiženja* dodan je novi odjeljak za omogućavanje vidljivosti polja na **novoj kartici Artikli**.

## TABLICA POREZA (u administrativnom području)

Ova tablica prikazuje popis poreza kojima se upravlja za aktivnu lokalizaciju.

**Šifra-Opis**: elementi koji će biti dostupni za odabir u svim dokumentima.

**Službena šifra**: obavezno polje. Sadrži šifru koja se koristi za slanje digitaliziranih dokumenata (npr. šifra za SdI ili neki drugi sustav elektroničkog fakturiranja).

**Država ispisa**: referentna država za izvještavanje, što je obično država samog poduzeća.

**Država MOSS**: referentna država za transakcije OSS/MOSS i povezane prijave.

**Jurisdikcija**: omogućuje povezivanje poreza s određenom jurisdikcijom primjene.

**Vrsta poreza**: svaki porez pripada unaprijed definiranoj vrsti poreza za aktivnu poreznu lokalizaciju. Moguće su, primjerice, trošarine, PDV, porezi po odbitku, Sales Tax, jednofazni porez ili druge vrste poreza. Za svaku vrstu poreza unaprijed se definiraju redoslijed primjene, vrsta izračuna (po retku ili po dokumentu) i vrsta zaokruživanja.

**Porezna kategorija**: jednostavna kategorija koja se dodjeljuje porezu i unaprijed je definirana za aktivnu lokalizaciju.

**Porezna osnovica za izračun**: logika izračuna porezne osnovice. Popis je unaprijed definiran za aktivnu lokalizaciju.

**Isključi iz automatskog predloška**: oznaka kojom se ovaj porez isključuje iz eventualnih naknadnih automatskih predložaka.

**Porez za automatski predložak**: polje za definiranje poreza koji će se koristiti u automatski izrađenim knjiženjima.

**PDV**: ako je porez koji se konfigurira PDV, u ovom je polju moguće povezati postojeću stopu PDV-a i u računovodstvu popuniti i stare objekte/svojstva.

**U prodaji/pri nabavi**: u ova dva polja definiramo hoće li se porez koristiti u području nabave, prodaje ili u oba područja.

**Fiksni iznos**: ovom se oznakom određuje da je porez fiksni iznos, a ne postotak.

**Može se mijenjati**: ovom se oznakom određuje da korisnik može ručno mijenjati porez predložen u dokumentima.

**Prijenos porezne obveze (Reverse charge)**: služi za prepoznavanje poreza, najčešće PDV-a, koji su povezani s primjenom mehanizma prijenosa porezne obveze.

**Dopusti poreze s vrijednošću 0 u glavnoj knjizi**: omogućuje popunjavanje analitičkog konta poreza čak i kada je vrijednost poreza nula.

**Porezna prijava**: omogućuje uključivanje poreza u porezne prijave.

**Izvan EU-a**: služi za označavanje poreza, najčešće PDV-a, čija se vrijednost ne treba prikazivati u Intrastatu.

**Ograničenje prema razdoblju valjanosti**: aktiviranjem ove oznake onemogućuju se sljedeća dva polja, **Minimalna porezna osnovica** i **Maksimalna porezna osnovica**, a aktivira se nova kartica **Ograničenja poreza prema razdoblju valjanosti**.

**Postotak osnovice**: uobičajeno je postavljen na 100 %. Služi za određivanje postotnog udjela porezne osnovice na koji se porez primjenjuje (npr. porez po odbitku od 23 % na 50 % osnovice).

**Minimalna porezna osnovica**: služi za određivanje minimalnog iznosa ispod kojeg se porez ne obračunava.

**Maksimalna porezna osnovica**: služi za određivanje maksimalnog iznosa porezne osnovice.

**Odgođeni PDV**: označava da je riječ o PDV-u kod kojeg pravo na odbitak odnosno obveza obračuna nastaje u trenutku plaćanja.

**Napomene**: eventualne napomene o porezu koje je prema potrebi moguće prikazati u izvješćima/datotekama.

Na dnu obrasca nalaze se tri (ili četiri) podkartice.

Na prvoj kartici **Vrijednosti i valjanost** moguće je postaviti postotak (ili fiksni iznos) poreza, postotak neodbitnog poreza te raspon datuma valjanosti tog postotka. Dodano je i polje s opisom koji vrijedi za odabrano razdoblje.

Na drugoj kartici **Konta** moguće je za svaku vrstu knjiženja PDV-a/poreza odrediti koja će se analitička konta koristiti pri nabavi/prodaji (uključujući odgođeni PDV pri nabavi/prodaji).

Na trećoj kartici **Ograničenja poreza prema razdoblju valjanosti**, koja je aktivna samo kada je za porez uključena oznaka **Ograničenje prema razdoblju valjanosti**, moguće je postaviti donju i gornju granicu te ih povezati s rasponom datuma valjanosti. Ti se rasponi datuma ne smiju preklapati. Osim toga, dostupna je mogućnost postavljanja tečaja za preračun tih ograničenja. To se, primjerice, odnosi na ograničenje definirano u UVT-u (unit tax value), odnosno vrijednosti koja odgovara određenom iznosu u dolarima, a koja se mijenja iz godine u godinu.

Četvrta kartica **Specifikacije za prijavu** vidljiva je samo ako su za poreznu lokalizaciju poduzeća predviđena posebna povezivanja s kodovima poreznih prijava (npr. različita polja godišnje prijave PDV-a za talijansku lokalizaciju).

## MATRICA PRIMJENE POREZA (u administrativnom području)

U ovom se obrascu detaljno definiraju pravila dodjele pojedinih poreza.

**Šifra-Opis**: elementi koji razlikuju pojedine retke konfiguracije.

**Redoslijed**: logički redoslijed primjene pravila.

**Vrsta poreza**: vrsta poreza na koju se pravilo odnosi.

**Primjenjuje se u prodaji**: ako je oznaka aktivirana, pravilo se primjenjuje u prodajnom području, a u suprotnom u nabavnom području.

**Domaće**: označava primjenjuje li se pravilo na dokumente u kojima su država isporučitelja i država primatelja jednake.

**EU**: označava primjenjuje li se pravilo na dokumente u kojima se država isporučitelja i država primatelja razlikuju, ali su obje države članice EU-a.

**Uvoz/Izvoz**: označava primjenjuje li se pravilo na dokumente u kojima se država isporučitelja i država primatelja razlikuju, a jedna ili obje države nisu članice EU-a.

**Trokutasta transakcija**: nije u upotrebi.

Sljedeća polja omogućuju uključivanje ili isključivanje kriterija koji će se primjenjivati u matrici dodjele poreza. U osnovi, njihovim se aktiviranjem omogućuje prikaz odgovarajućih stupaca u donjoj tablici.

Dostupne su sljedeće opcije:

- *Vrsta oporezivanja poduzeća*
- *Država kupca*
- *Država prodavatelja*
- *Vrsta oporezivanja partnera*
- *Vrsta oporezivanja dokumenta*
- *Vrsta oporezivanja nabavnog artikla*
- *Vrsta oporezivanja prodajnog artikla*
- *Jurisdikcije*
- *Vrsta otpreme*
- *Porezna kategorija poreza*

Posljednja dva polja predstavljaju **raspon datuma valjanosti konfiguracije**. Nije moguće definirati dva pravila koja vrijede u istom rasponu datuma za isti porez, nabavu ili prodaju te teritorijalno područje.

U **donjoj tablici** definiraju se detaljni retci s porezima koji će se primjenjivati za svaku pojedinu kombinaciju.

Primjer:

Za dokumente vrste *Domaće* primijenit ćemo federalni Sales Tax od 6 % ako je partner (druga ugovorna strana) vrste *Oporezivi*, dok ćemo primijeniti stopu od 0 % ako je partner vrste *Oslobođeni*.

Zaključno, ovaj obrazac omogućuje definiranje svih mogućih kombinacija prema kriterijima koji su prethodno definirani u drugim tablicama.

## Upravljanje u nabavnim i prodajnim dokumentima

Aktiviranjem poreznog mehanizma s logikom TAX u različitim nabavnim/prodajnim dokumentima više se neće prikazivati klasično polje PDV-a u retku artikla. Umjesto njega prikazivat će se tablica poreza koji se primjenjuju prema korištenoj konfiguraciji.

## Upravljanje knjiženjima i računovodstvenim zapisima

Kako bi se u računovodstvenim knjiženjima u potpunosti iskoristile mogućnosti novih konfiguracija, a posebno tablica koje se odnose na vrste oporezivanja nabavnih/prodajnih artikala, za poduzeća koja koriste konfiguraciju *TAX* predviđena je nova kartica **Artikli** u računovodstvenim knjiženjima. Pomoću konfiguracija dostupnih u računovodstvenom predlošku moguće ju je postaviti kao početnu karticu računovodstvenog knjiženja.

Cilj je omogućiti korisniku da za svaku vrstu dokumenta koja uključuje oporezivanje detaljno odabere koju je vrstu artikla nabavio ili prodao, primjenjujući iste karakteristike i logiku kao u izlaznom i ulaznom poslovnom ciklusu.

Nakon spremanja retka na kartici *Artikli*, Fluentis će na kartici *Knjiženje* prikazati novu tablicu **Porezi** (umjesto uobičajene tablice PDV-a), u kojoj će biti prikazan popis poreza obračunatih za to knjiženje.

Odgovarajućom konfiguracijom analitičkih konta u računovodstvenoj shemi predloška (povezanih s logikom vrsta iznosa koje se odnose na poreze) moguće je računovodstveno odvojeno evidentirati iznose pojedinih poreza u odnosu na iznose retka nabavljenog artikla.

Primjerice, porezna osnovica za izračun trošarine proizlazi iz količine nabavljenog artikla, na koju se primjenjuje fiksni jedinični iznos. S druge strane, poreznu osnovicu za PDV čini neto vrijednost nabave (cijena pomnožena s količinom), uvećana za iznos trošarine koja se primjenjuje s prioritetom pri nabavi.

## POSEBNOSTI ZA LOKALIZACIJU SAD-a

Samo za lokalizaciju SAD-a, među administrativnim tablicama dodana je **tablica Vrste povezanosti (Nexus types)**.

U ovoj tablici moguće je definirati različite vrste povezanosti (*nexus*) i odgovarajuće logičke postavke za njihovu aktivaciju.

Definiraju se šifra i opis pravila (primjerice *Physical nexus* – fizička povezanost ili *Economic Nexus* – ekonomska povezanost) te se povezuju s jednom od dostupnih oznaka koja određuje logiku primjene.

Dostupne su sljedeće vrste povezanosti:

- Fizička prisutnost
- Ekonomska povezanost
- Povezanost na temelju pripadnosti
- Povezanost putem internetskog tržišta

U tablici **Poduzeća** dostupna je posebna kartica za unos i aktivaciju povezanosti (*nexus*) za različite regije (odnosno savezne države) SAD-a.

Kada regija kupca (ili dobavljača) nije obuhvaćena aktivnim povezanostima na datum dokumenta koji se obrađuje, Fluentis će na retke dokumenta primijeniti stopu oslobođenja od poreza zbog nepostojanja povezanosti (*nexus exemption*). Odgovarajuća stopa određuje se na temelju posebnog poreza čija je porezna kategorija *Oslobođenje zbog nepostojanja povezanosti*.

Na isti način moguće je definirati:

- porez za oslobođenje partnera, koji se koristi kada partner na datum dokumenta ima valjanu vrstu oslobođenja;
- porez za oslobođenje prema vrsti oporezivanja artikla, konfiguriran za svaku regiju (odnosno saveznu državu SAD-a).

Algoritam primjene poreza funkcionira na sljedeći način:

Kada se radi o dokumentu vrste *Domaće* (odnosno kada se prodaja ili nabava odvija unutar iste države – SAD-a; za ostale vrste dokumenata izravno se provjerava matrica konfiguracije poreza), Fluentis u tablici poduzeća provjerava postoji li povezanost (*nexus*) za regiju (saveznu državu) odredišta robe. Ako ona nije definirana ili ako je riječ o nabavi, provjerava se regija partnera.

Ako povezanost (*nexus*) ne postoji, primjenjuje se tablica oslobođenja. U suprotnom se provjerava eventualno oslobođenje partnera. Ako oslobođenje postoji, primjenjuje se odgovarajući porez. Ako ne postoji, provjerava se vrsta oporezivanja nabavnog/prodajnog artikla. Ako za regiju odredišta robe (ili, ako nije definirana odnosno ako je riječ o nabavi, za regiju partnera) postoji oslobođenje za artikl, primjenjuje se odgovarajući porez. U suprotnom se provjerava matrica primjene poreza.

**Napomena:** Svaka savezna država SAD-a može samostalno odlučiti hoće li oporezivati određene vrste artikala. Primjerice, usluge čišćenja oslobođene su poreza na Floridi, ali se oporezuju u Kaliforniji i državi New York.