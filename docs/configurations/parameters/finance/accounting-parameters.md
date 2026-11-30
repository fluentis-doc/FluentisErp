---
title: Parametri contabilità
sidebar_position: 2
---

:::tip[FAst Start]
La tabella è interessata dalla procedura di [**Fast Start**](/docs/guide/fast-start)

Nel caso in cui si intenda configurare manualmente fare riferimento alla check list della pagina linkata
:::


La maschera dei Parametri di contabilità consente di definire i vari parametri di gestione **di ogni anno contabile** selezionato.

:::tip IMPORTANTE
Deve esistere un record contenente i vari parametri di dettaglio **per ogni anno contabile**. Pertanto **ogni nuovo anno** deve essere inizializzato creando un nuovo record di parametri tramite il tasto **Nuovo**.

Quando si crea il nuovo record di parametri il programma chiede se si desiderano creare anche gli [**altri contatori nuovo anno**](/docs/configurations/utility/new-year-counter-generation).
:::

#### Pulsanti specifici

> **Salva:** salvare le impostazioni relative all'anno

> **Inserimento conto:** per inserire nella griglia Lista conti Clienti / Fornitori L'impostazione autorizza la sostituzione automatica del conto generico in causale con il sottoconto intestatario del documento fiscale, così come va a bloccare o segnalare i conti incompatibili.

> **Cancella conto:** per cancellare i conti precedentemente inseriti.

> **Annulla stampe definitive:** per procedere all'annullamento delle stampe definitive del libro giornale. Una volta annullata la stampa definitiva, l'utente deve resettare il contatore relativo che corrisponde al campo ***Data ultima stampa libro giornale***, nella sezione ***Dati dell'anno***, composto da tre caselle che contengono data, ultima riga e ultima pagina di stampa definitiva.

> **Annulla libro ammortamenti:** per procedere all'annullamento delle stampe definitive del libro cespiti. Una volta annullata la stampa definitiva, l'utente deve resettare il contatore delle pagine relativo che corrisponde al campo ***Ultima pagina libro cespiti stampato*** nella sezione ***Dati dell'anno***.

> **Sposta su:** per spostare verso l'alto la riga selezionata all'interno della griglia "Proposta centri di costo / profitto" facendogli assumere una priorità maggiore. 

> **Sposta giù:** per spostare verso il basso la riga selezionata all'interno della griglia "Proposta centri di costo / profitto" facendogli assumere una priorità minore.

## **1. Generale**

### 1.1 Dati dell'anno

- **(Inizio/Fine) Esercizio:** Definisce il range di date registrazione dell'esercizio selezionato. Ogni registrazione contabile, per i controlli dei campi precedenti, viene inserita nell'esercizio d'appartenenza rispetto a queste date, che non devono sovrapporsi tra i vari esercizi.

- **(Inizio/Fine) Competenza in linea:** Campi facoltativi consigliati, definiscono il range di date competenza gestibile all'interno di registrazioni dell'esercizio selezionato.

- **(Inizio/Fine)  Periodo in linea:** Campi obbligatori, definiscono il range di date documento gestibile all'interno di registrazioni dell'esercizio selezionato.

- **Chiusura esercizio precedente:** Definisce la data di chiusura dell'esercizio precedente.

- **Data ultima stampa libro giornale:** Memorizza l'ultima data stampata in definitivo per l'esercizio corrente. All'apertura di un nuovo esercizio questa data deve corrispondere con la data di chiusura dell'esercizio precedente.

- **Saldo dare/avere:** Memorizza gli ultimi saldi dare/avere del libro giornale dell'esercizio selezionato stampati in definitivo. Alla creazione di un nuovo esercizio questi campi devono essere impostati a zero.

- **Data / Ultima riga / Ultima pagina libro giornale stampata:** Memorizza la data, l'ultima pagina e l'ultima riga del libro giornale dell'esercizio selezionato stampata in definitivo. Alla creazione di un nuovo esercizio questo campo deve essere impostato a zero.

- **Ultima pagina libro cespiti stampata:** Memorizza l'ultima pagina del libro cespiti dell'esercizio selezionato stampata in definitivo. Alla creazione di un nuovo esercizio questo campo deve essere impostato a zero.

- **Causale apertura e chiusura conti:** I due campi, non obbligatori, consentono di preimpostare le causali da utilizzare nelle procedure di chiusura/apertura conti.

- **Percentuale pro-rata:** Il campo consente di impostare il valore percentuale del pro-rata valido per l'esercizio selezionato. Nel caso in cui non sia un'opzione da utilizzare, lasciare il campo vuoto o impostato al 100%.

:::tip[Info]
La gestione del pro-rata può avvenire, in alternativa al presente campo unico per tutti i registri iva, anche in modo specifico per ogni registro iva, permettendo di supportare anche la gestione di più attività ai fini iva con diverse percentuali di pro-rata. Vedere [**Registri iva**](/docs/configurations/tables/finance/vat-books) e [**Tipo attività IVA**](/docs/configurations/tables/finance/vat-activity-type)
:::

- **Tipo contabilizzazione IVA:** Il campo consente di definire il tipo di contabilizzazione di default delle aliquote IVA sui vari sottoconti del piano dei conti.

- **Chiusura mensile:** Se attivo modifica il funzionamento della procedura *Chiusura automatica conti* al fine di poterla eseguire mensilmente come richiesto in alcune localizzazioni estere (particolarmente nell'Europa dell'est). **Settaggio sconsigliato per l'Italia**.

:::danger[Attenzione]
Questo flag deve essere impostato disattivato per la normale contabilità Italiana. Se attivato (ad esempio accidentalmente) oltre a notarsi alcune differenze nella maschera di esecuzione della chiusura dei conti, si riscontrerà l'impossibilità di calcolare e gestire i ratei e risconti nella form *Scritture di assestamento*
:::

- **Gestione provvigioni:** Attiva le funzionalità di gestione del calcolo provvigioni agenti dal modulo Amministrazione

- **Fattore di attualizzazione:** Indica il valore di incremento dei cespiti di anno in anno ai fini dell'ammortamento calcolato in modo specifico all'interno del modulo Controlling e gestito nei vari altri dettagli all'interno della tab *Ammortamento per controlling* presente nella scheda cespite, Il settaggio è richiamato anche nella form [*Categorie cespiti per il controlling*](/docs/configurations/tables/controlling/analytical-accounting/controlling-asset-categories).  
**ESEMPIO:** Inserendo un valore di 1.1 si avrà, ogni anno, un incremento del valore ammortizzabile del cespite del 10%, quindi un cespite del valore iniziale di 1000 avrà nell'anno x+1 un valore di 1.100 e nell'anno x+2 si aggiungerà un'ulteriore quota di incremento secondo la stessa logica.

- **Regime fiscale**: dato generale da compilare al fine di gestire qualunque automatismo e riferimento a questo dato relativo alla fiscalità e alla fatturazione elettronica.

- **Volume d’affari**: è utilizzato per il calcolo di alcuni indicatori relativi alla funzionalità di informativa di bilancio finalizzata alla prevenzione delle crisi di impresa.

- **Liquidazione IVA:** Imposta la periodicità delle liquidazioni iva periodiche. I flag sono tra loro alternativi, i due principali sono riferiti alla periodicità mensile o trimestrale in base al fatturato (fare riferimento alla normativa IVA) ed il terzo è riferito ai soggetti trimestrali "per natura" ai sensi del particolare regime dell’articolo 74 DPR 633/72.

- **Debito minimo per il versamento iva**: rappresenta il valore (soggetto a possibili variazioni in base alle norme IVA) al di sotto el quale il debito eventualmente risultante dalla liquidazione iva periodica non è dovuto. Questo campo ha impatto sulle stampe della liquidazione periodica e sull'elaborazione della comunicazione trimestrale (Li.Pe.)

- **Tipo rounding IVA:** Imposta arrotondamento IVA sempre per eccesso con la selezione 'Lire' o secondo la logica Euro.

- **Registri IVA:** Definisce se stampare i registri IVA per data registrazione o per data competenza IVA all'interno del periodo selezionato. Per chi non si avvale della possibilità di fatturazione differita entro il 15 del mese successivo il risultato non cambia.

- **Data competenza plafond uguale a:** Definisce se la data competenza plafond da assegnare ai movimenti IVA con aliquota collegata al plafond vada impostata in base alla data registrazione o alla data documento.

- **Numerazione:** Permette di abbinare ad ogni singolo anno selezionato un numeratore per le registrazioni contabili definitive e per quelle nello stato "provvisorio". Utile nel caso di cambi periodici di politica delle numerazioni al posto della definizione fissa del numeratore nella tabella [Numerazione Registrazioni contabili](/docs/configurations/tables/fluentis-numerations). Se la numerazione non viene impostata nella presente form, di default verrà comunque cercata nella tabella *Numerazione Registrazioni contabili*. Il settaggio del numeratore per le registrazioni definitive e provvisorie è presente anche all'interno di ogni singola causale contabile (al fine di differenziare le numerazioni per ogni tipologia di scrittura, così come voluto da alcune localizzazioni estere, tipicamente quella francese) ** [*nella testata della causale* ](/docs/configurations/tables/finance/ledger-records-templates/insert-ledger-records-templates) ** e se non viene impostato nella causale verrà letto di default quello impostato nella presente form di parametri generali. Se anche qui non è definito un numeratore verrà letto, come detto sopra, quello presente nella tabella generale.

- **Autofattura:** La sezione contiene i parametri per la creazione dell'autofattura dalle registrazioni contabili per la comunicazione dati sugli acquisti allo SDI. [**Cfr. Parametri specifici** ](/docs/finance-area/e-invoice/auto-invoice/parameters) 

- **Intrastat:** La sezione contiene alcuni campi relativi all'elaborazione ed esportazione dei modelli intrastat.

- Visualizza dettaglio natura transazione: con un recente aggiornamento normativo è stato introdotto un dettaglio relativo al campo della natura transazione che può essere reso visibile attivando il flag. (Si ricorda che il campo di dettaglio viene compilato da coloro che superano la soglia di Euro 20 milioni nelle cessioni di cui al modello intra 1 bis o acquisti di cui al modello intra 2 bis nel corso dell'anno.) Per i dettagli sulla codifica della nuova colonna B relativa al dettaglio natura transazione si faccia riferimento alle istruzioni ministeriali.

- Codice Identificativo utente abilitato: in questo campo è possibile specificare una codifica per il nome del file esportato contenente gli elenchi (riportata anche nel track record di testata) ai fini dell'invio dei tracciati con il canale Entratel

- Periodicità Intrastat Acquisti / Vendite: I combo box permettono di impostare la periodicità mensile o trimestrale, rispettivamente per acquisti e vendite, in base ai quali sarà richiesto, come da normativa, più o meno dettaglio nella compilazione dei dati. N.B. attualmente per gli acquisti la periodicità trimestrale è stata abolita.


- **Iva del Margine:** in questa sezione si inseriscono i parametri specifici per la gestione delle funzionalità relative al regime iva del margine.
Per i dettagli vedere [**qui**](/docs/finance-area/particular-cases/VAT_regime-del-maine)

### 1.2 Lista Conti Clienti / Fornitori

- **L' abbinamento** dei tipi conto clienti, fornitori, banche ed Agenti con i rispettivi conti (mastri senza il codice di sottoconto) da effettuare nella presente griglia, seppur non obbligatorio, **è** <u>**caldamente raccomandato**</u> al fine di consentire vari automatismi all'interno del gestionale.  
In particolare segnaliamo due casi:  
1. Dopo la creazione dell'anagrafica di contatto, quando si assegna il tipo conto ottenendo successivamente i dettagli dell'anagrafica, il parametro permette di creare il nuovo sottoconto contabile destinato al cliente o fornitore o agente o banca in questione, collocandolo sotto il corretto conto mastro. Senza tale abbinamento questa assegnazione andrebbe inserita manualmente.  
2. All'interno delle causali contabili, particolarmente quelle per la registrazione di fatture, lo schema della registrazione che riporta un particolare conto mastro, permette, attraverso l'abbinamento in oggetto, di controllare che si stia utilizzando il corretto conto di anagrafica nella registrazione (ad esempio un conto fornitore nella registrazione di acquisto al posto di un omonimo conto ma di tipo cliente, bloccando eventualmente l'inserimento a seconda del settaggio del relativo parametro di sicurezza nella causale)  
**ATTENZIONE:** L'impostazione autorizza la sostituzione automatica del conto generico in causale con il sottoconto intestatario del documento fiscale, pertanto la mancanza del settaggio non farà funzionare correttamente gli automatismi delle causali impedendo di fatto di contabilizzare in automatico le fatture.

### 1.3 Proposta centri di costo/profitto da: {#center-proposal}

La sezione definisce l'ordine logico di valorizzazione contabile dei centri di costo/profitto.

I criteri possibili contenuti nella sezione possono essere spostati con pulsanti *Sposta su*/ *Sposta giù*, presenti nella ribbon bar, al fine di gestire la priorità di lettura che avviene sempre dall'alto in basso, dunque il primo della lista sarà il primo letto, se non viene trovato il cdc si passa al secondo ecc...

**<u>NOTA:</u>** attualmente il criterio *Costo industriale* deve ritenersi obsoleto e pertanto la lettura di fatto avverrà prioritariamente dal piano dei conti o dall'anagrafica cliente.

## **2. Conti**

In questa tab si impostano nel dettaglio i conti del piano dei conti che saranno utilizzati nelle varie procedure automatiche di contabilizzazione eseguite dal gestionale.

### Gruppo Conti IVA

- **Sottoconto IVA acquisti**: consente di impostare il sottoconto da proporre nella rilevazione automatica del giro IVA al momento della stampa definitiva della liquidazione IVA periodica.  
- **Sottoconto IVA vendite**: consente di impostare il sottoconto da proporre nella rilevazione automatica del giro IVA al momento della stampa definitiva della liquidazione IVA periodica.  
- **Debiti v/erario**: consente di impostare il sottoconto da proporre nella rilevazione automatica del giro IVA al momento della stampa definitiva della liquidazione IVA periodica.  
- **Crediti v/erario**: consente di impostare il sottoconto di credito verso l'Erario da proporre nella rilevazione automatica del giro IVA al momento della stampa definitiva della liquidazione IVA periodica.
- **Costo IVA indetraibile pro-rata:** consente di impostare il conto di costo sul quale si vuole che venga contabilizzata automaticamente la quota parte di iva indetraibile, per effetto del pro-rata di indetraibilità IVA, in fase di liquidazione periodica.
- **Contropartita interessi trimestrali liquidazione iva:**  consente di automatizzare la contabilizzazione degli interessi passivi derivanti da liquidazione iva trimestrale inserendo il conto di contropartita (costo) desiderato.

### Gruppo Conti di chiusura

- **Stato patrimoniale iniziale**: consente di impostare il sottoconto da proporre per le operazioni di apertura automatica conti.  
- **Utile d'esercizio corrente**: consente di impostare il sottoconto da proporre per le operazioni di chiusura/apertura automatica conti.  
- **Perdita d'esercizio corrente**: consente di impostare il sottoconto da proporre per le operazioni di chiusura/apertura automatica conti.  
- **Utile d'esercizio precedente**: consente di impostare il sottoconto da proporre per le operazioni di chiusura/apertura automatica conti.  
- **Perdita d'esercizio precedente**: consente di impostare il sottoconto da proporre per le operazioni di chiusura/apertura automatica conti.  
- **Conto economico**: consente di impostare il sottoconto da proporre per le operazioni di chiusura automatica conti.  

### Gruppo Conti Straordinari

- **Minusvalenze**: consente di impostare il sottoconto da utilizzare nella rilevazione delle differenze economiche negative da cessione cespiti.  
- **Plusvalenze**: consente di impostare il sottoconto da utilizzare nella rilevazione delle differenze economiche positive  da cessione cespiti.  
- **Sopravvenienze attive**: consente di impostare il sottoconto da utilizzare nella rilevazione delle sopravvenienze attive (utilizzato anche nella gestione sconti e abbuoni).  
- **Sopravvenienze passive**: consente di impostare il sottoconto da utilizzare nella rilevazione delle sopravvenienze passive (utilizzato anche nella gestione sconti e abbuoni).  
- **Insussistenze attive**: consente di impostare il sottoconto da utilizzare nella rilevazione delle insussistenze attive.  
- **Insussistenze passive**: consente di impostare il sottoconto da utilizzare nella rilevazione delle insussistenze passive.  
  
### Altri campi per i conti

- **Conto corrispettivi**: consente di impostare il sottoconto del cliente fittizio di rilevazione patrimoniale dei corrispettivi.  
- **Contropartita corrispettivi**: attivo se il precedente conto corrispettivi è attivato, consente di impostare il sottoconto di contropartita economica dei corrispettivi da ventilare.  
- **Aliquota IVA corrispettivi**: attivo se il precedente conto corrispettivi è attivato, consente di impostare l'aliquota IVA di rilevazione dei corrispettivi da ventilare.  

- **Fatture da ricevere**: consente di impostare il sottoconto generico da utilizzare nella procedura di 'Contabilizzazione fatture da ricevere' presente nel modulo 'Fatture d'acquisto', oppure nella contabilizzazione delle fatture di acquisto di un [tipo](/docs/configurations/tables/purchase/purchase-invoices-type) che preveda la gestione della competenza.  
- **Fatture da emettere**: consente di impostare il sottoconto generico da utilizzare nella contabilizzazione delle fatture di vendita di un [tipo](/docs/configurations/tables/sales/invoices-type) che preveda la gestione della competenza.
**Note di accredito da ricevere**: consente di impostare il sottoconto generico da utilizzare nella procedura di 'Contabilizzazione fatture da ricevere' presente nel modulo 'Fatture d'acquisto', oppure nella contabilizzazione delle Note di accredito ricevute dal fornitore di un [tipo](/docs/configurations/tables/purchase/purchase-invoices-type) che preveda la gestione della competenza.  
- **Note di accredito da emettere**: consente di impostare il sottoconto generico da utilizzare nella contabilizzazione delle Note di accredito a clienti di un [tipo](/docs/configurations/tables/sales/invoices-type) che preveda la gestione della competenza.
- **Risconti attivi**: consente di impostare il sottoconto generico da utilizzare nella procedura delle rettifiche automatiche del modulo 'Chiusure infrannuali'.  
- **Ratei attivi**: consente di impostare il sottoconto generico da utilizzare nella procedura delle rettifiche automatiche del modulo 'Chiusure infrannuali'.  
- **Risconti passivi**: consente di impostare il sottoconto generico da utilizzare nella procedura delle rettifiche automatiche del modulo 'Chiusure infrannuali'.  
- **Ratei passivi**: consente di impostare il sottoconto generico da utilizzare nella procedura delle rettifiche automatiche del modulo 'Chiusure infrannuali'.  
- **Conto INAIL**: consente di impostare il sottoconto generico da utilizzare nella procedura di contabilizzazione del Modello F24.  
- **Conto INPS / Previdenza sociale**: consente di impostare il sottoconto generico da utilizzare nella procedura di contabilizzazione del Modello F24.  
- **Conto altre imposte**: consente di impostare il sottoconto generico da utilizzare nella procedura di contabilizzazione del Modello F24.  
- **SottoConto autofattura**: consente di impostare il sottoconto per la creazione dell'autofattura dalle registrazioni contabili per la comunicazione dati sugli acquisti allo SDI. [**Cfr. Parametri specifici** ](/docs/finance-area/e-invoice/auto-invoice/parameters).

## Griglia dei Tipi movimento delle causali contabili

Questa sezione (la griglia sulla destra) permette di associare dove per ogni **Tipo di movimento** (delle causali contabili) ed eventualmente **Tipo transazione iva** un sottoconto iva particolare.

L'abbinamento con il **Tipo movimento** consente, oltre ad un migliore e più preciso pilotaggio ei conti di attribuzione dell'iva, ad esempio, di differenziare il conto dell'iva a debito per i corrispettivi, rispetto alle fatture.

ATTENZIONE: tutte le causali che hanno lo stesso tipo movimento dovranno avere lo stesso sottoconto iva.

L'associazione con il *Tipo Transazione IVA*, ha come obiettivo gestire le casistiche dell’imposta monofase quali ad esempio nella localizzazione di S.Marino, dove c'è la necessità di poter valorizzare un sottoconto specifico per ogni tipo merce.

ATTENZIONE: I tipi transazione iva variano a seconda della localizzazione, dunque l'esempio di cui sopra vale per la localizzazione di San Marino, per l'Italia saranno visibili altre voci, e l'esempio potrebbe essere di contabilizzare l'iva sui servizi, oppure l'iva agricola, o ancora l'iva dei beni rientranti nel regime iva del *margine* (beni usati), su conti specifici.

<details>

  <summary>**Dettaglio della logica di attribuzione del conto IVA** Click to expand!</summary>

Negli oggetti FSPostingVat e FSPostingTax è stato aggiunto un campo **VatAccount**  che viene valorizzato secondo questa logica:
-	dal sottoconto iva/tasse associato alla singola aliquota secondo il *Tipo contabilizzazione iva* applicato alla registrazione (tipicamente il Tipo inserito nei **parametri di contabilità**)
-	se il precedente è null, allora leggendolo dalla **nuova impostazione del sottoconto iva legato al tipo movimento della causale utilizzata** nella registrazione e al **tipo transazione iva** 
-	se il precedente è null, allora leggendolo dalla nuova impostazione del sottoconto iva legato al tipo movimento della causale utilizzata nella registrazione con tipo transazione iva vuoto
-	se è ancora null, dal sottoconto iva acquisti/vendite standard inserito nei parametri di contabilità.

È stata cambiata leggermente anche la logica di valorizzazione delle righe di giornale che hanno tipo importo *Imposta detraibile e sottoconto iva*, per il quale ora si usa la seguente logica:
-	dal sottoconto iva/tasse associato alla singola aliquota secondo il *Tipo contabilizzazione iva* applicato alla registrazione (tipicamente il Tipo inserito nei parametri di contabilità)
-	se il precedente è null, allora leggendolo dalla nuova impostazione del sottoconto iva legato al tipo movimento della causale utilizzata nella registrazione e al tipo transazione iva 
-	se il precedente è null, allora leggendolo dalla nuova impostazione del sottoconto iva legato al tipo movimento della causale utilizzata nella registrazione con tipo transazione iva vuoto
-	se è ancora null si usa il sottoconto della riga della causale.

</details>

## **3. Blocco Periodi di competenza**

In questa tab è possibile gestire il blocco (e l'eventuale sblocco) dei periodi contabili (anche parzialmente) per prevenire le modifiche indesiderate dei dati. 

:::tip[**Pulsante Chiusura Periodo di competenza**]
Con il pulsante di *Chiusura periodo di competenza* si apre un popup con due campi di filtro per bloccare un certo range di date. Il filtro opera sulla data competenza posta **nella testata** della registrazione. 

E' presenta  l’opzione per bloccare anche le competenze economiche di riga.
:::

Confermando la selezione apparirà il range bloccato nella griglia. 

E' possibile procedere al *rollback* (pulsante **Ripristino Periodo chiuso**) per riaprire il periodo, oppure  creare un nuovo blocco (che potrà partire dal giorno dopo del blocco precedente).

:::note[Info]
Cosa succede quando viene bloccato un periodo: viene eseguito un *update* su tutte le registrazioni, memorizzando che è stata bloccata e da quale utente.
Non sarà possibile intervenire sulle registrazioni (né modifica né cancellazione o rollback) né inserire nuove registrazioni con data competenza di testata nel range bloccato.

Il flag di **blocco competenza economica**, opzionale, fa un qualcosa in più: blocca il salvataggio anche di eventuali registrazioni successive che abbiano, nelle righe del giornale, una data competenza **economica** che rientra in questo range chiuso. Questo per fare in modo che non possano apparire integrazioni o rettifiche di qualche tipo con una scrittura di assestamento.
:::

**Nell'immagine**: In verde la competenza **contabile** in testata registrazione sulla quale agisce il blocco in base lle date di filtro; in rosso la competenza **economica** che può essere bloccata opzionalmente.

![](/img/it-it/configurations/parameters/finance/accounting-parameters/comp_cont_eco.png)

## 4. Video tutorials Parametri

:::important Vedi Anche
[**VIDEO TUTORIALS SUI PARAMETRI**](/docs/video/finance/intro)
:::
