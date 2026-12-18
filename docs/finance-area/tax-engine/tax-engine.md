---
title: Motore Fiscale TAX
sidebar_label: Motore fiscale TAX
sidebar_position: 11
---

## Introduzione

In Fluentis2025 è stata implementata una nuova gestione della tassazione nei documenti. 

L’obiettivo è: 
- poter applicare una lista di tasse alla stessa riga articolo/spese; 
- una generalizzazione delle logiche di calcolo e applicazione di queste tasse nei documenti, superando la logica della priorità di valorizzazione del Cliente/Fornitore e poi Articolo che era presente nelle precedenti versioni dell’applicativo.


Al momento della configurazione iniziale di ogni [**società**](/docs/configurations/tables/general-settings/company), all’interno della scheda delle impostazioni amministrative, sarà possibile **selezionare l’engine da utilizzare (VAT o TAX)** e la relativa localizzazione fiscale:

- Il motore fiscale **VAT** prevede la precedente configurazione Iva da sempre in uso in Fluentis, 
- la nuova configurazione **TAX** attiva invece la nuova gestione.

Una volta che è stato impostato il motore fiscale *TAX* si abiliterà la griglia **Tipo Tassazione partner** che permette di impostare le caratteristiche della società per ognuna delle tasse in utilizzo nella localizzazione, se necessario.

## Configurazione tabelle necessarie

### TIPO TASSAZIONE DOCUMENTI (in area amministrativa)

La tabella, non obbligatoria, consente di definire una lista di tipologie di tassazione da associare a tutti i vari tipi documento di Fluentis, sia dell’area acquisti che dell’area vendite.

Esempi: 

01 - Domestic

02 - Import / Export

### TIPO TASSAZIONE PARTNER (in area amministrativa)

La tabella, non obbligatoria ma consigliata, consente di definire quali sono le tipologie di tassazione dei partner (ovvero la controparte come ad esempio in USA lo stato oppure la municipalità, come noto infatti la Sales Tax prevede contemporaneamente tassazioni imposte da più controparti in contemporanea). A differenza della precedente, ogni tipologia va legata ad un tipo di tassa da applicare.

### TIPO TASSAZIONE ARTICOLO ACQUISTO (in area logistica)

In questa tabella possiamo definire una lista di tipi tassazione da richiamare all’interno degli articoli, per la gestione della tassazione nei documenti dell’area acquisti.

Esempi di categorie potrebbero essere Prodotti finiti, semilavorati e materie prime, soggette a tassazione differente, piuttosto che servizi ecc..

Nella **griglia sottostante** alla tipologia è possibile definire quali Tipi tasse sono legate alla tipologia stessa, potenzialmente legandole ad una nazione o a una giurisdizione particolare.

### TIPO TASSAZIONE ARTICOLO VENDITA (in area logistica)

Come il precedente, ma dedicato ad una tipologia da associare agli articoli per l’utilizzo in area vendite.

### ANAGRAFICA CLIENTI/FORNITORI

Nell’anagrafica clienti/fornitori non avremo più l’indicazione di una singola aliquota Iva, ma semplicemente la possibilità di associare una lista di Tipi tassazione partner.

Nella griglia è possibile selezionare più tipologie, se queste si legano a nazioni o giurisdizioni differenti (per casi di siti produttivi o comunque destinazioni merce differenti).
(I campi sono visibili solo se la società ha attiva la gestione Tax)

### ANAGRAFICA ARTICOLI

Nell’anagrafica articoli, scheda Amministrazione, possiamo associare ad ogni articolo il suo Tipo tassazione articolo acquisto e/o vendita.

(I campi sono visibili solo se la società ha attiva la gestione Tax)

### CAUSALI DI CONTABILITA’ GENERALE

E’ stata inserita, nel Tab *Dettagli registrazione*, una nuova sezione di abilitazione per la visibilità dei campi nel il **nuovo Tab Articoli**.

## TABELLA TASSE (in area amministrativa)

Questa è la tabella che presenta, per la localizzazione attiva, la lista delle tasse in gestione.

**Codice-Descrizione**: sono gli elementi che saranno visibili per la selezione in tutti i documenti

**Codice ufficiale**: obbligatorio, è il codice da utilizzare per l’invio di documenti digitalizzati (es. codice per lo Sdi o altro sistema di fatturazione elettronica)

**Nazione di stampa**: è la nazione di riferimento per la reportistica, cioè tipicamente la nazione stessa della società.

**Nazione MOSS**: è la nazione di riferimento per operazioni OSS/MOSS e le relative comunicazioni.

**Giurisdizione**: per associare la tassa ad una specifica giurisdizione di applicazione.

**Tipo di tassa**: ogni tassa fa capo ad una sua tipologia predefinita per la localizzazione fiscale attiva. Potremo avere Accise, Iva, Ritenute, Sales tax, Imposta monofase o altro. Per ogni tipo tassa viene predefinito l’ordine di applicazione, il tipo di calcolo (per riga o per documento), il tipo di arrotondamento da usare.

**Categoria fiscale**: è una semplice categorizzazione da associare alla tassa, predefinito per la localizzazione attiva

**Base di calcolo fiscale**: è la logica di calcolo della base imponibile della tassa, lista predefinita per la localizzazione attiva

**Escludi da causale automatica**: flag per escludere questa tassa da eventuali causali automatiche successive

**Imposta per causale automatica**: campo per definire quale tassa utilizzare nelle registrazioni automatiche create

**IVA**: nel caso in cui la tassa che si sta configurando sia un’iva, in questo campo è possibile associare l’aliquota iva preesistente e valorizzare in contabilità anche i vecchi oggetti/proprietà

**In vendita/All’acquisto**: in questi due campi definiamo se la tassa sarà utilizzata nell’area acquisti, vendite o in entrambe

**Importo fisso**: con questo flag si imposta che la tassa sarà un valore fisso e non una percentuale

**Modificabile**: con questo flag definiamo che la tassa proposta nei documenti sarà modificabile manualmente dall’utente

**Reverse charge**: serve per identificare, tipicamente per le tasse iva, quelle che sono legate alla gestione del Reverse charge appunto.

**Consenti tasse 0 in LG**: serve per valorizzare il sottoconto delle tasse anche quando la tassa ha valore zero.

**Dichiarazione fiscale**: per includere la tassa nelle dichiarazioni fiscali

**Non UE**: serve per identificare, tipicamente per le tasse iva, che il valore non va riportato nell’intrastat.

**Limite basato sulla validità** : impostando questo flag si disabiliteranno i due campi successivi **Base imponibile minima** e **Base imponibile massima** per abilitare una nuova scheda **Limiti tasse per periodo di validità**

**Base percentuale**: normalmente è impostato a 100%, serve per impostare che la tassa si applica su una quota percentuale della base imponibile (es. le ritenute d’acconto, 23% sul 50%)

**Base imponibile minima**: serve per indicare un importo minimo al di sotto del quale non scatta la tassazione. 

**Base imponibile massima**: serve per indicare un importo massimo della base imponibile.

**IVA sospensione**: indica che la tassa è un’iva soggetta a detraibilità/esigibilità dal momento del pagamento.

**Note**: eventuali note della tassa, da riportare nei report/file al bisogno.


Alla base della maschera sono presenti tre (o quattro) sottoschede.

Nella prima **Valori e validità** è possibile impostare la percentuale (o il valore fisso) della tassa, la percentuale di indetraibilità e poi il range di date validità di questa percentuale. È stato aggiunto anche un campo con una descrizione valida per questo periodo.

Nella seconda **Conti** è possibile indicare, per ogni tipo contabilizzazione iva/tasse, quali sottoconti utilizzare in acquisto/vendita (e iva sospesa acquisti/vendite).

Nella terza **Limiti tasse per periodo di validità**, attiva solo quando la tassa ha attivo il flag **Limite basato sulla validità** è possibile impostare il limite inferiore e superiore associandolo ad un range di date di validità, che chiaramente non può sovrapporsi. Inoltre, c’è l’opzione per impostare un tasso di conversione di questi limiti: il riferimento è, ad esempio, al limite definito in UVT (unit tax value) cioè ad un valore che corrisponde ad esempio a X Dollari, cifra modificata di anno in anno.

La quarta scheda **Specifiche per dichiarazione** è visibile solo se sono stati previsti dei collegamenti specifici a codici dichiarativi fiscali per la localizzazione dell’azienda (ad es. i vari quadri della dichiarazione iva annuale per la localizzazione IT).


## MATRICE APPLICAZIONE TASSE (in area amministrativa)

In questa form si definiscono le logiche di assegnazione in dettaglio delle varie tasse. 

**Codice-Descrizione**: sono gli elementi distintivi di ogni riga di configurazione;

**Ordine**: ordine logico di applicazione della regola;

**Tipo di tassa**: tipo di tassa di riferimento della regola;

**Applicato in vendita**: se il flag è settato allora la regola si applica nell’area vendite, altrimenti nell’area acquisti;

**Domestico**: se la regola si applica ai documenti dove la nazione del cedente e del cessionario corrispondono;

**UE**: se la regola si applica ai documenti dove la nazione del cedente e del cessionario sono differenti ma entrambe UE;

**Import/Export**: se la regola si applica ai documenti dove la nazione del cedente e del cessionario sono differenti ma una o entrambe fuori UE;

**Triangolare**: non in uso;

I campi successivi abilitano o meno quali criteri applicare alla matrice di assegnazione tassa: in sostanza, abiliteranno nella griglia in basso le relative colonne. 

In particolare le opzioni sono: 
- il *Tipo tassazione società* , 
- Il *Paese dell’acquirente*, 
- il *Paese del venditore*, 
- il *Tipo tassazione del partner*, 
- il *Tipo tassazione del documento*, 
- il *Tipo di tassazione di articolo acquisto*, 
- il *Tipo di tassazione di articolo vendita*, 
- le *Giurisdizioni*, 
- il *Tipo spedizione*, 
- la *Categoria fiscale della tassa*;

Ultimi due campi sono i **range di date validità della configurazione**: non è possibile codificare due regole valide nello stesso range di date (per la stessa tassa, acquisto o vendita, territorialità).

Nella **griglia in basso**, quindi, si impostano le righe di dettaglio della tasse da applicare ad ogni singola combinazione.

Esempio: 

Per documenti di tipo *Domestico* applicheremo il 6% di sales tax federale se il partner (la controparte) è di tipo *Imponibile*, mentre applicheremo il 0% nel caso in cui il partner sia di tipo *Esente*.

In conclusione dunque questa form permette di creare tutte le combinazioni possibili rispetto ai criteri precedentemente definiti nella altre tabelle.

## Gestione nei documenti di acquisto e vendita.

Con l'attivazione del motore fiscale con logica TAX, nei vari documenti di acquisto/vendita, per ogni riga articolo non abbiamo più la visibilità del classico campo iva nella riga articolo, ma è presente una griglia delle tasse che applicabili per la configurazione utilizzata.

## Gestione delle contabilizzazioni e scritture contabili.

Per fare in modo che le registrazioni contabili possano sfruttare in pieno le potenzialità delle nuove configurazioni, in particolare delle tabelle relative ai tipi tassazione articolo acquisto/vendita, per le società che utilizzano la configurazione *Tax* è stata prevista la nuova scheda **Articoli** nelle registrazioni contabili, che, tramite le configurazioni disponibili nella causale, può essere impostata come scheda di partenza della registrazione contabile.

L’obiettivo è quello di consentire all’utente di scegliere, per ogni tipo di documento che prevede una tassazione, in dettaglio quale tipologia di articolo si è acquistato o venduto, con le stesse caratteristiche e logiche che si usano nel ciclo attivo e passivo.

Una volta salvata la riga nel tab *Articoli*, Fluentis valorizzerà nel tab *Registrazione* una nuova griglia **Tasse** (visualizzata al posto di quella Iva classica) che presenterà la lista delle tasse elaborate per la registrazione.

Tramite le opportune configurazioni dei sottoconti presenti nello schema contabile della causale (legati alle logiche dei tipi importo connessi alle tasse), potremo valorizzare contabilmente in modo differenziato gli importi delle singole tasse rispetto agli importi di riga dell’articolo acquistato. 

Ad esempio, la base imponibile del calcolo dell’accisa arriva dalla quantità dell’articolo acquistato per un importo unitario fisso applicato, mentre la base imponibile dell’iva è data dall’importo netto acquistato (prezzo per quantità) più l’importo dell’accisa applicata in via prioritaria sull’acquisto.

## SPECIFICO PER LOCALIZZAZIONE U.S.A.

Visibile solo per la localizzazione USA, tra le tabelle dell’amministrazione, è stata inserita la **tabella Tipi nesso** (Nexus types).

In questa tabella si possono codificare le varie tipologie di nexus con le relative impostazioni logiche di attivazione. 

Viene definito un codice e descrizione della regola  (Esempio Physical nexus - nesso fisico, oppure Economical Nexus - nesso economico) e abbinato ad uno dei flag presenti che definisce la logica.

Le logiche disponibili sono:

- Presenza fisica
- Nesso economico
- Nesso di affiliazione
- Nesso di marketplace
 
Nella tabella **Società** è visibile un tab specifico di inserimento e attivazione dei nexus per le varie regioni (cioè stati) della federazione USA.

Quando la regione del cliente (o del fornitore) non è presente tra i nexus attivi alla data del documento in gestione, Fluentis applicherà alle righe documento l’aliquota di esenzione per nexus, individuandola da una specifica tassa con categoria tassa *esenzione nexus*.

Allo stesso modo si possono definire
-	una tassa di esenzione partner che viene utilizzata quando il partner ha una tipologia di esenzione valida alla data del documento
-	una tassa di esenzione per il tipo tassazione articolo, configurato per ogni regione (cioè stato della confederazione) Usa **

L’algoritmo di applicazione delle tasse, quindi, opera in questo modo: 

quando siamo in un documento *domestico* (cioè la vendita o l’acquisto è all’interno della stessa country -  USA - per gli altri tipi di documento si entra direttamente a verificare la matrice di configurazione tasse), Fluentis verifica in tabella società se esiste un nexus per la regione (stato) della destinazione merce (se assente o se si è negli acquisti, per la regione del partner); se non esiste un nexus, allora si usa la tabella di esenzione altrimenti si verifica l’eventuale esenzione del partner; se esiste esenzione si usa la tassa relativa, altrimenti si va a verificare il tipo tassazione articolo acquisto/vendita, se per la regione della destinazione (se assente o se si è negli acquisti, per la regione del partner) esiste un’esenzione articolo, per applicare la relativa tassa oppure andare a verificare la matrice di applicazione tasse.


** Nota: Ogni stato della confederazione USA può decidere in autonomia se tassare o meno determinate tipologie di articolo: i servizi di pulizia, ad esempio, sono esenti in Florida ma sono tassati in California e nello stato di New York.