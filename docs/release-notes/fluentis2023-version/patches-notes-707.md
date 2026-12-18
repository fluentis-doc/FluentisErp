---
title: Patch Notes v707
sidebar_label: 🔧 Patch Notes v707
sidebar_position: 1
keywords:
  - Civico
---

### Patch 707.1-0093 - 17/12/2026

> -	FI - Corretta anomalia gestione flag "Operazioni incrementali" ed "Escludi" nella procedura di Ammortamento cespiti (#TT05319/26)   
> -	FI - revisione controllo data ricezione SDI per formato data (#TT05383/26)  
> -	MES - Registrazioni dichiarazioni di produzione: corretta anomalia che non faceva registrare una dichiarazione di produzione in presenza di quantità da consumare e da produrre espresse in un’unità di misura che prevede zero decimali (#TT04825/26)  
> -	PR - Modificata la procedura di contabilizzazione degli incassi anticipi per evitare errori nel controllo del *Rif. doc. partita (8)* quando il campo “Dettaglio movimento” della causale contabile non è valorizzato (#TT05313/26)  
> -	SD - Esplosione distinta base in ordine cliente: Ottimizzata formula di numerazione in caso di esplosione del primo livello di distinta (#TT05391/26)  
> -	SD - Testata DDT: estesa visibilità di codice destinazione in testata DDT con la possibilità di modifica direttamente dal menù a tendina.Modifications inside object forms SalesDeliveryNote can have impact on profiles (#TT05302/26)  

### Patch 707.1-0092 - 11/12/2026

> -	CRM - in fase di conversione contatto CRM a cliente, vengono importati nella nuova anagrafica sia l’Agente principale che le altre voci inserite nella tab Agenti (#TT05134/26)
> -	FI - Contabilizzazione Fatture di acquisto: ottimizzazione codice per incremento performance nella procedura di contabilizzazione (#TT05237/26)
> -	FI - corretto problema che non rendeva operativo il parametro generale di blocco della contabilizzazione fatture di acquisto sdi in data precedente alla data di ricezione sdi. Corretto, inoltre, bug in fase di selezione anagrafica per la contabilizzazione se il tipo conto selezionato è diverso da quello nella causale contabile, ripristinato messaggio utente (#TT02319/26)
> -	PM - procedura creazione interventi da interventi pianificati, corretto caso per cui in assenza di configurazione Tipo intervento da utilizzare, veniva mostrata un’eccezione al posto di messaggio bloccante chiaro (#TT05091/26)
> -	PR - Corretto Cash Flow ordini clienti in Split Payment. Il calcolo considera ora il solo imponibile, senza includere l’imposta (#TT04761/26)
> -	SCM - L’allocazione delle fatture fornitore su fatture/bolle di consegna si fa esclusivamente sui documenti con data dopo ultima chiusura conti contabilizzata (#TT05257/26)
> -	SD - Numerazione ddt di conto lavoro, ddt di vendita, corretto errore di numerazione nel caso in cui Progressione data numero sia attivo (#TT05130/26)
> -	WM - Analisi disponibilità: Corretta lettura Giacenza operativa che ignorava quantità di lotti aperti movimentati con lotti chiusi (#TT05041/26)

### Patch 707.1-0091 - 27/11/2026

> -	FI - webapi di import/export partite, per l’importazione è stata aggiunta la logica di ricercare la partita da aggiornare ricercando i soli riferimenti del documento (società, divisione, tipo documento, numero documento, data documento, scadenza).  
> -	MES - MES Solution: nell’elenco delle “Fasi in lavorazione” e nell’elenco delle “Dichiarazioni precedenti” è stata aggiunta la colonna del riferimento del “Lotto articolo” prenotabile nell’Ordine di produzione associato (#TT04973/26)  
> -	MS - Generazione calendario capacità produttive: corretta l’anomalia che non considerava la Priorità per il calcolo disponibilità calendario tra Numero macchine e Numero operai (#TT05000/26)  
> -	Risolvere problema di valorizzazione bolle d'acquisto in fatture d’acquisto con lotti: il caso dei documenti di storno (#TT04968/26)  
> -	SCM - Risolvere problema di valorizzazione bolle d'acquisto in fatture d’acquisto con lotti: il caso dei documenti di storno (#TT04968/26)   
> -	SD - Numerazione ddt di conto lavoro, ddt di vendita, corretto errore di numerazione nel caso in cui Progressione data numero sia attivo (#TT05130/26)  
> -	SD - Parametri in Valorizzazione DDT di vendita: ottimizzata apertura e modifica flag. Modifications inside Valorization DDT form can have impact on profiles (#TT04801/26)
> -	Solved problem for missing Blockly resource media

### Patch 707.1-0090 - 16/11/2026

:::danger Adeguamento normativo IVA 2027
Questa release include le attività preparatorie per l'entrata in vigore del nuovo Testo Unico IVA dal 01/01/2027. Verranno generati automaticamente i nuovi codici IVA interessati dalle variazioni dei riferimenti normativi. I codici resteranno disattivati fino alla loro effettiva adozione. Fino al 31/12/2026 è necessario continuare a utilizzare i codici IVA attualmente in vigore.
:::

> - FI - **Rilasciata lista di nuovi codici iva, da attivare tramite gestione data fine validità. I nuovi codici sono conformi alla riforma del Testo Unico IVA 2027**.
> -	FI - Bloccata l’esecuzione del rollbck della contabilizzazione accredito, distinta di presentazione ed effetti se la fattura corrispondente è già inclusa in una liquidazione provvigioni agente (#TT04610/26)
> -	FI, PR - la data chiusura partita ora è impostata sulla base dell’ultima data registrazione dei pagamenti che hanno chiuso la partita, tranne che per le partite legate al giro del portafoglio effetti dove la data chiusura è impostata uguale alla data scadenza (#TT04623/26)
> -	MS - Schedulazione a capacità finita: corretta l’anomalia per cui il valore zero della “% di minimo livello occupazionale” veniva erroneamente interpretato come 100%. Questo comportamento determinava l’avvio della fase successiva di lavorazione, per il Centro di lavoro interessato, soltanto a partire dal primo giorno disponibile successivo, senza sfruttare la disponibilità di tempo residua nella giornata in cui si concludeva la fase precedente (#TT04637/26)
> -	SCS - Listini di conto lavoro: Ottimizzata procedura di aggiornamento listini fornitore per fase (#TT04697/26)
> -	SD - Evasione ordini clienti: ottimizzato schema di visualizzazione griglia evasione (#TT04838/26)
> -	SH - rilascio nuove aliquote iva con riferimenti normativi al DLgs 10 / 2026. La lista ha data fine validità 31/12/2000 per non essere subito visibile nei documenti, sarà quindi da attivare nel 2027 bloccando contestualmente le vecchie codifiche.
> -	WM - Analisi Disponibilità: Esclusi lotti chiusi in Giacenza Operativa della griglia e nel calcolo giacenza della scheda di dettaglio (#TT04393/26)


### Patch 707.1-0089 - 06/11/2026

> -	CO - Registrazioni extracontabili di chiusura: miglioramento della gestione dei filtri nella griglia dei risultati della ricerca delle registrazioni extracontabili (#TT04576/26)
> -	PR - Corretta la gestione dell'IVA Reverse Charge nel Cash Flow degli ordini di conto lavoro, evitando l'inclusione dell’IVA nelle scadenze (#TT02377/26)
> -	SCM - listini fornitori, ripristinato il meccanismo di proposta del codice articolo fornitore a partire dal codice articolo impostato nei listini fornitori, ottimizzazione inserimento dati in articoli fornitore (#TT02883/26).
> -	SD - Anteprima stampa ordini clienti: ottimizzata apertura documentale da elenco ordini clienti
> -	SD - Creazione fatture elettroniche, inserito blocco alla creazione quando l'aliquota iva non è valida alla data fattura (#TT004356/26)
> -	SD - Fattura di vendita con flag scaricata attiva, la griglia di analitica ora è modificabile quando il movimento di magazzino collegato (via ddt/picking o fattura stessa) non ha una causale con flag di gestione CdC impostato (#TT00045/26)
> -	SD - SalesOrder Filter - Allow multiple use of Execution property (#TT004409/26)
> -	WM - UM alternative in UDC: ottimizzato calcolo dei decimali su unità di misura alternativa nella gestione UDC (#TT04611/26).

### Patch 707.1-0088 - 29/10/2026

> -	CO - Errore cancellazione centri aziendali: Sistemato errore che bloccava il programma quando veniva cancellato un centro aziendale utilizzato. Aggiunto messaggio di errore per avvertire l’utente che il centro aziendale è stato utilizzato (#TT04134/26)
> -	CO - nella procedura di Contabilizzazione rimanenze all’interno delle chiusure infrannuali sono stati aggiunti i parametri di ripresa da anagrafico articolo, storicizzazione inventario, da Storicizzazione. Modifications inside form accounting for inventories can have impact on profiles (#TT04214/26)
> -	CO - Risolto un problema durante la creazione del bilancio infrannuale che causava la visualizzazione del messaggio di errore "L'operazione è stata annullata dall'utente" (#TT04479/26)
> -	CRM - Offerte: Nell’help articoli abilitati i tab listini e documenti. Modifications inside SalesOffer object form and Item help can have impact on profiles (#TT03623/26)
> -	FI - contabilizzazione accrediti, revisione rollback con pulsante ‘rollback registrazione’ (#TT04068/26)
> -	FI - contabilizzazione assestamenti con singola registrazione impostata, revisione gestione link tra movimenti analitica e giornale. (TT02507/26)
> -	FI - Corretti i parametri di contabilizzazione relativi ai pagamenti dei compensi (#TT04081/26)
> -	FI - il salvataggio compensi professionisti con flag di calcolo manuale non aggiorna più erroneamente l’importo della ritenuta appena modificata (#TT04123/26)
> -	FI - Importazione da DocFinance, revisione gestione riferimento al numero documento nel caso di apertura di una nuova partita (#TT04247/26)
> -	FI - Importazione registrazioni da DocFinance, la data scadenza inserita nel pagamento importato ora corrisponde alla data scadenza della partita di riferimento (#TT04071/26)
> -	FI - Migliorata la gestione dei tassi di cambio nella generazione automatica della partita di anticipo dagli ordini clienti, con corretto funzionamento dell'incasso e della fattura di acconto generati successivamente. (TT01656/26)
> -	FI - nella LIPE, quando si imposta il codice fiscale intermediario ora Fluentis avvisa se si è dimenticato di impostare la data impegno (#TT04153/26)
> -	FI - revisione Visualizzazione bilancio (F2023) /Visualizzazione bilancio di verifica (F2025) per conti sintetici mancanti e totalizzazioni di gruppo. Modifications inside Visualizzazione bilancio form can have impact on profiles (#TT04535/26)
> -	FI - Ricerca compensi: corretta la gestione del filtro “Data pagamento” nella ricerca dei compensi. Modifications inside professional filter form can have impact on profiles. (TT03733/26).
> -	FI - Stampa schede cespiti: corretta la stampa in presenza del filtro “Ubicazione” (TT04471/26).
> -	MES - Dichiarazioni di produzione - tabulatore Scarti: attivata la gestione della dichiarazione multipla di Scarti con diverso magazzino e causale di destinazione (#TT03897/26)
> -	MES - Manufacturing Execution System: Corretta anomalia che non permetteva, in dichiarazione di produzione, la selezione multipla di lotti e serial number all’interno del tab materiali (#TT03999/26 )
> -	MS - Dichiarazioni di produzione: corretta l’anomalia che non permetteva il consumo di materiali gestiti a Numeri seriali a fronte di Giacenza disponibile (#TT03997/26)
> -	MS - Rilascio ordini pianificati: per Ordini pianificati gestiti con Siti di produzione, venivano considerati e proposti magazzini indicati nei parametri degli ordini di produzione anziché quelli indicati nei Parametri per Sito produttivo (#TT04436/26).
> -	PR - importazione movimenti conto corrente da xml Sepa, gestione del tag ValDt mancante (#TT04491/26)
> -	SCM - Quando un DDT movimentato a magazzino viene valorizzato o evaso in una Fattura di Acquisto con cambio valuta diverso, il cambio del DDT e il relativo importo della registrazione di magazzino vengono aggiornati di conseguenza (#TT04371/26).
> -	SCM - Valorizzazione DDT di acquisto e di rientro: estesa possibilità di inserimento dei riferimenti a numero e data fattura (#TT04205/26).
> -	SCM - Calcolo CONAI: ottimizzato calcolo nella procedura di valorizzazione DDT di Acquisto (#TT04208/26).
> -	SCM - Ottimizzazione chiamata WebApi PurchaseInvoice, la data di scadenza nei riepiloghi mantiene il valore fornito in importazione (#TT04076/26)
> -	SCS - Campi giacenza e disponibilità in evasione materiale su DDT: i dati presenti sono riferiti al magazzino da cui i materiali verranno scaricati. Tendenzialmente, il magazzino interno (#TT03693/26).
> -	SD - Fatture di vendita: Nel diagramma di evasione viene riportato anche il riferimento all’oggetto Intervento se la fattura nasce da una valorizzazione interventi (#TT02524/25)
> -	SD - Stampa ordine cliente: ottimizzato calcolo calcolato Totale merce (#TT04449/26)
> -	SD - Stampa situazione acconti: revisione della proposta dei totali in presenza di valori negativi. (Rif. Ticket 4253)
> -	SH - Chart of Accounts fix when FSLedgerAccount object is extended (#TT03996/26)
> -	SH - incrementato a 100 caratteri il campo Descrizione nella tabella Aliquote/ Modalità IVA. ( TT04528/26)
> -	SH - Menu, bloccando (pin) il tab aperto nel menu laterale, l'ordine dei tab rimane invariato (#TT04452/25)
> -	SH - Profili, i filtri presenti nel tab extradata nelle finestre di ricerca vengono correttamente azzerati quando si passa da un profilo all'altro (#TT02223/26)
> -	WM - Distinta Base: Apertura da Menu contestuale con versione di default della distinta Pharma (#TT00931/26)
> -	WM - Warehouse Movement and picking: aggiunta possibilità di storicizzare a costo medio/ultimo da anagrafica articoli (#TT04014/26)
> -	WM - Ottimizzata la procedura di calcolo della disponibilità dei materiali utilizzati in numerose distinte base (#TT04532/26)


### Patch 707.1-0087 - 29/09/2026

> -	CO - revisione calcolo comparazione riclassificazioni su dati del controlling con modelli che hanno nodi di tipo ‘somma dei figli’ con formula null (#TT03629/26)
> -	FI - Comunicazione liquidazione periodica IVA: revisione della proposta trimestre in caso di IVA trimestrale (#TT04188/26).
> -	FI - corretto bug che generava un errore caricando un cespite completamente ammortizzato. Rimossa obbligatorietà del tipo deducibilità (#TT04019/26)
> -	FI - corretto bug nel calcolo utilizzo fidi che non rappresentava correttamente le partite nate da registrazioni contabili provvisorie successivamente convertite in registrazioni definitive (#TT03522/26)
> -	FI - creazione registrazioni da file Sdi, revisione gestione segni per note di credito che nel file Sdi sono negative (#TT03678/26)
> -	FI - Gestione Mutui: correzione del riporto della data nella procedura “Calcola piano di ammortamento” ( #TT03990/26)
> -	FI - Giroconto partite: Revisionata la procedura di giroconto partite per gestire correttamente i casi in cui viene inserita direttamente la data di scadenza nella partita, anziché la soluzione di pagamento (#TT03729/26)
> -	FI - Registrazioni Contabili: revisione della procedura di compensazione delle partite all’interno della registrazione contabile ( #TT03839/26).
> -	FI - Risolto un errore nella gestione F24 che impediva la contabilizzazione quando il tipo di ritenuta non aveva associato il corretto conto Erario e andava a reperirlo da un'altra società (#TT03955/26)
> -	FI - Risolto un problema nella creazione automatica del riepilogo Intrastat Vendite che causava un errore dopo la selezione di una fattura di vendita (#TT04004/26)
> -	FI - Stampa lettere di sollecito - Risolta l’anomalia di arrotondamento sui valori monetari (#TT00361/25)
> -	MS - Generazione commesse di produzione: è possibile generare nuove Commesse di produzione di Articoli archiviati, inseriti forzatamente o antecedentemente all’archiviazione, in Ordini cliente (#TT03792/26)
> -	MS - M.R.P.: corretta anomalia che generava ordini pianificati non necessari sulla base di disponibilità sufficienti a coprirne il fabbisogno (#TT03908/26)
> -	MS - WebAPI importo ordini pianificati - corretto bug che non importava correttamente il tipo approvvigionamento dell’ordine (#TT04128/26)
> -	PM - calcolo SAL di progetto - codici PRCC006/ PRCC008/ SLSP006/ SLSP007 relativi alle spese o sconti finali nelle fatture di acquisto e vendita. Corretto caso per cui i valori venivano moltiplicati per ogni riga fattura invece di essere ripartiti in base al valore economico della riga fattura/wbs (#TT03943/26)
> -	SD - Stampa bilancino di fatturazione: revisione del report con visualizzazione delle spese di incasso associate alle scadenze delle fatture. (3671/26)
> -	WF - in caso di attività obbligatorie nello stato del workflow, l’avanzamento di stato viene bloccato se non sono completate tutte le attività previste (#TT03615/26)
> -	WM - Spedizioni: Valorizzazione destinatario e destinazione da Ordini Cliente (#TT04186/25)
> -	WMS - Ricevimento Merce: Gestita l’unità alternativa in creazione bolla (#TT01926/26)

### Patch 707.1-0086 - 18/09/2026

> - PR - Anticipi e Incassi: revisione della gestione dello stato degli anticipi nelle distinte (TT03560/26, TT04590/25)
> - PR - corretto il calcolo delle scadenze nel cashflow per purchase demand, purchase order, sales order, subcontractor order, subcontractor return quando le condizioni di pagamento prevedono più righe con percentuale (TT03739/26)
> - PR - Corretto problema in fase di creazione automatica cashflow per gli purchase demand, purchase order, sales order, subcontractor order, subcontractor return se l'ordine non conteneva alcuna condizione di pagamento (TT03738/26)
> - SD - Dettaglio righe ordini clienti: aggiunta possibilità di estrarre colonne riguardanti “Fatturato vendite” da Object navigator.
> - SD - Revisione performance in contabilizzazione fatture di vendita (#TT02507/26)  
> - SD - Tassi di cambio: nella creazione documentale tramite procedura, il sistema erediterà il tasso di cambio disponibile più recente rispetto alla data del documento (#TT03520/26)
> - SD - Revisione della procedura di acquisizione delle scadenze fatture (#TT03548/26)  
> - SH - Consider verticalizations for context menu object forms (TT00931/26)

### Patch 707.1-0085 - 31/08/2026

> -	FI - Ammortamento cespiti: revisione della logica di proposta dei dati nel filtro “Materiale/Immateriale” della form di ammortamento cespiti. Modifications inside form Ammortamento cespiti can have impact on profiles (#TT03341/26).
> -	FI - Corretta anomalia che si verificava durante il rollback della contabilizzazione di un insoluto precedentemente sollecitato: la registrazione veniva rimossa dalla form, ma risultava ancora presente in Registrazioni, così come il sollecito associato (#TT03444/26)
> -	FI - Corretto bug nella contabilizzazione fatture di vendita, che generava un falso avviso di squadratura tra partite e saldo contabile, quando contenevano partite di anticipo già incassate (fattura di acconto con partite da mantenere chiuse) e nella fattura era contenuta più di una partita di anticipo (#TT03396/26)
> -	FI - Creazione automatica Intrastat: revisione della procedura di creazione Intrastat da fatture (#TT03355/26)
> -	FI - Gestione partite d’anticipo, sono stati aggiunti command e l’algoritmo per l’esecuzione del rollback della creazione fattura. La ribbon della form ‘AdvanceMaturityManagementSalesAdvanceTab’ va customizzata per aggiungere il pulsante relativo (#TT02916/26)
> -	FI - Load 0 value SCM Invoice in Intrastat, rewrite logic from SP (#TT05318/24)
> -	FI - ottimizzazione ammortamento cespiti e procedura di rollback (#TT03362/26)
> -	FI - Risolto un bug nella procedura "generazione solleciti" che assegnava lo stesso numero ai solleciti (#TT03519/26)
> -	FI - Risolto un bug nelle fatture di acquisto che non riportava nel riepilogo scadenze la "Posizione partita" impostata sulla relativa scadenza di partita (#TT03411/26)
> -	FI - Corretta anomalia anteprima stampa Lettere di sollecito (#TT03432/26)
> -	MS - M.R.P.: corretta la logica di calcolo della proposta di creazione dell’Ordine pianificato di copertura del fabbisogno, che non considerava correttamente la giacenza e la domanda dei documenti (#TT03574/26)
> -	SCM - Corretta visualizzazione delle righe di chiusura tabelle in Documenti Acquisto in entrata (#TT02657/26)
> -	SCS - Corretta anomalia importazione Web Api ImportSubcontractorReturns ( #TT03441/26)
> -	WM - Impostato filtro automatico su form Implosione component se aperta tramite context panel. Filtra per l’articolo selezionato (#TT03435/26)
> -	WM - Web API GetItemsStock: Ripristinato funzionamento del filtro per descrizione (#TT03056/26)


### Patch 707.1-0084 - 06/08/2026

> -	ARM - Handle null SQL query parameters (#TT03191/26)
> -	Cambiamento sito download per cambio RO
> -	MS - M.R.P.: corretta la logica di calcolo che non considerava l’impiego dei materiali in una fase di lavoro specifica creando un doppio impegno di tali materiali se tale fase aveva una data inizio diversa da quella dell’ordine pianificato (#TT03502/26)
> -	PM - parametri progetto - alla prima apertura avviene il setting automaticamente dei valori. Corretto il caso per cui in tabella venivano inseriti alcuni record duplicati (#TT03297/26)
> -	SCM - Correzione della scadenza della fattura nella procedura di valorizzazione delle bolle di consegna acquisti.(#TT03445/26)
> -	SCM\SD: PriceManagementPurchaseDiscountCategory and PriceManagementSalesDiscountCategory -increase Code dimension. Modifications inside forms Discount category association and Policies Discount Definition can have impact on profiles (#TT01270/26)
> -	SD - Scarico mazzino: Implementata scarico DDT di lotti e serial number a posteriori rispetto all'emissione Fattura di vendita (#TT03462/26).
> -	SD - evasione progetti nelle offerte, corretto ordinamento righe progetto nell’help di evasione in modo che rispetti l’ordine delle wbs (#TT03318/26)
> -	SH - Automatic refresh of dashboards/pivots (TT04763/24)
> -	WM - Analisi disponibilità: Corretta visualizzazione “Data fine prevista” per ordini di produzione in scheda dettaglio (#TT00627/26)

### Patch 707.1-0083 - 31/07/2026

> -	Bizlink - Documenti di acquisto in entrata da SDI:  aggiunto un nuovo comando che consente di visualizzare l'anteprima di stampa di più documenti in un unico file. Per utilizzare il comando è necessario configurare un menu Ribbon personalizzato (PrintPreviewAttachmentCommand from SdiDocumentFilterViewModel from Fluentis.FluentisErp.Mvvm.SH.ViewModels). Migliorata la leggibilità delle stampe dirette tramite l'aggiornamento delle dimensioni dei caratteri (#TT3283/26) 
> -	Add Class Context to configuration category manager for script editor
> -	Add configuration for Office365 two factor autentication
> -	CO - nella procedura Valorizzazione acquisti e vendite dentro le Chiusure infrannuali, modifica della gestione analitica per la dimensione progetti (#TT03218/26)
> -	FI - Amministrazione Ricerca Conto per descrizione (#TT03281/26)
> -	FI - Compensi: revisione della gestione del campo "Descrizione Movimento" all'interno dei compensi (#TT03004/26).
> -	FI - corretto bug nella stampa Verifica dichiarazione i intento con dettagli relativamente ai compensi percipienti: Non venivano valorizzate correttamente le colonne Fatturato e Registrato, sommando i valori (#TT02312/26)
> -	FI - correzione ai codici riferiti al campo Riga dichiarazione fiscale, nella sezione Specifiche per Dichiarazione, della tabella Aliquote e modalità iva. In precedenza i codici erano errati e non permettevano la corretta esecuzione della stampa di riferimento (#TT02906/26)
> -	FI - nelle righe di dettaglio dei compensi la modifica delle date competenza ora va ad aggiornare la riga collegata dell’analitica (#TT03150/26)
> -	FI - Registrazioni contabili: revisione della logica di proposta automatica del campo "Materiale/Immateriale" durante la contabilizzazione automatica delle fatture di acquisto cespiti. Modifications inside posting fixed asset tab can have impact on profiles (#TT03017/26).
> -	FI - Risolto bug nei campi di filtro Da Data Pagamento A Data pagamento, nella form del report Ritenuta d'acconto, i quali non filtravano correttamente i dati (#TT02731/26)
> -	FI - Tabella 'Fornitori di servizi di pagamento', modifica codici standard di Stripe
> -	FI - webapi su oggetto FSPosting, tolto vincolo di compilazione della proprietà FSPosting.Account (#TT02929/26)
> -	MES - All’interno dei tab lotti dei materiali dell’ordine di produzione, nel caso venga inserito un primo lotto e si indichi una quantità parziale, nel momento in cui si inserisce il secondo lotto viene proposta la quantità residua e non più quella totale. Inoltre, se in fase di dichiarazione di produzione viene dichiarato un parziale, è possibile nell’ordine di produzione ridurre la quantità del lotto del materiale fino a pareggiare la quantità consumata in dichiarazione (#TT03016/26)
> -	MES - Corretto bug nell’import webapi delle dichiarazioni di produzione inerente al serial number del materiale impiegato (#TT02465/26)
> -	MES - Corretto bug nell’import webapi delle dichiarazioni di produzione nel caso venissero importate più dichiarazioni contemporaneamente (#TT03263/26)
> -	MES - Tramite il pulsante generazione lotti degli ordini di produzione, è possibile creare nuovi lotti modificando la quantità del lotto di origine anche nel caso in cui per questo OP siano già state create delle dichiarazioni di produzione, a patto però che la quantità del lotto di origine non diventi inferiore alla quantità già prodotta (#TT03092/26)
> -	MS - AFCS. Quando dei materiali erano assegnati ad una fase di lavoro chiusa, i relativi fabbisogni erano importati ugualmente, il che poteva portare ad avere nella importazione un segnale di warning di articolo non bilanciato (#TT03236/26)
> -	MS - Corretto il calcolo del Ricavo previsto in costificazione, nel caso in cui venisse aggiunta una nuova riga all’ordine cliente e alla commessa stessa (#TT03044/26)
> -	MS - Master Schedule: Risolta anomalia di mancato messaggio di generazione commesse da nuova riga ordine cliente (#TT03321/26)
> -	MS - Ordini pianificati: risoluzione anomalia di disallineamento tra sottofasi presenti nei materiali e nelle fasi durante l’inserimento dell’ordine; i valori presenti erano Null per i materiali e 0 per le fasi (#TT02011/26)
> -	OP - Ordini di produzione: eliminando un ordine di produzione vengono eliminati anche i riferimenti ai dati storici del degli ordini pianificati creati durante il loro rilascio (#TT03257/26)
> -	PM - risolto caso per cui nei parametri progetti non venivano salvate le impostazioni del campo "Costo predefinito materiali progetto" (#TT03292/26)
> -	PR - revisione creazione file Riba e bonifici, sostituzione “left or right quotation mark” con ' (quotation mark) e - (En dash) con - (minus) (#TT02815/26)
> -	QY - Controllo articoli - Importa articoli da controllare: per i tipi documento Dichiarazioni di produzione e Fasi ordine di produzione, nella griglia dei risultati sono state aggiunte le colonne di Macchina e Gruppo manodopera (#TT03195/26)
> - SCS - Corretto registrazione di magazzino errata per Rientro di C/L con quantità lotti parziale (#TT02559/26).
> -	SCS - Ordini conto Lavoro: La ripresa dei prezzi dai listini di conto lavoro avviene considerando i prezzi in unità di misura alternativa e la priorità di ricerca standard di prezzi e sconti (#TT1847/26)
> -	SD - Fix Create AgentSettlement-special case for CreditNote (#TT02018/26)
> -	SD - Griglia pagamenti dentro liquidazione agenti, in caso di pagamento avvenuto o scadenza maturata, la griglia non è più editabile nei valori e mostra correttamente la quota parte maturata nella liquidazione in us.Modifications inside Agent settlemente form can have impact on profiles (#TT04671/24)
> -	SD - Listini di Vendita: Corretta configurazione campo SDSPLIED_ExtraDataValue in ExtraData presenti su articolo (#TT03220/26)
> -	SD - Modificato il comportamento della stampa Provvigioni maturate che non gestiva correttamente alcune casistiche di scadenze derivanti da fatture e note di accredito raggruppate negli effetti attivi e modifica della logica per la maturazione della provvigione sulle partite pagate; se inserite in un effetto attivo la maturazione segue la data scadenza effetto (#TT02018/26)
> -	SD: Offerte con struttura gerarchica - corretto calcolo totali nei livelli intermedi nel caso di applicazione di sconti nel riepilogo (#TT03244/26)
> -	SD: Proporre la data di trasporto con la data odierna durante la creazione della Nota di Credito di Vendita tramite il pulsante Nota di Credito TT03251/26
> -	SH - Corretta anomalia nel salvataggio del flag "Fatturazione elettronica" in anagrafica contatti (#TT03344/26)
> -	SH - Risolto bug per generare un namaspace valido per gli script.
> -	WM - Analisi disponibilità: corretto errore di timeout in caricamento dettagli per articoli aventi distinte con numerosi componenti fittizi (#TT03051/26)
> -	WM - Correzione della logica di filtraggio per codice articolo nel report Inventario Quantita Valorizzato in presenza del check Lotti (#TT03401/26)
> -	WMS - Spunta Picking: Disabilitata doppia pressione su tasto conferma (#TT02234/26)

### Patch 707.1-0082 - 22/07/2026

> -	Bizlink - Import Excel Movimenti Contabili: corretto il tracciato di import Excel per il riporto delle date di competenza economica (#TT03076/26).  
> - Add configuration for Office365 two factor autentication 
> -	MES - All’interno dei tab lotti dei materiali dell’ordine di produzione, nel caso venga inserito un primo lotto e si indichi una quantità parziale, nel momento in cui si inserisce il secondo lotto viene proposta la quantità residua e non più quella totale. Inoltre, se in fase di dichiarazione di produzione viene dichiarato un parziale, è possibile nell’ordine di produzione ridurre la quantità del lotto del materiale fino a pareggiare la quantità consumata in dichiarazione (#TT03016/26)
> -	MES - Corretto bug nell’import webapi delle dichiarazioni di produzione nel caso venissero importate più dichiarazioni contemporaneamente (#TT03263/26)
> -	MES - Tramite il pulsante generazione lotti degli ordini di produzione, è possibile creare nuovi lotti modificando la quantità del lotto di origine anche nel caso in cui per questo OP siano già state create delle dichiarazioni di produzione, a patto però che la quantità del lotto di origine non diventi inferiore alla quantità già prodotta (#TT03092/26)
> -	MS - Ordini pianificati: risoluzione anomalia di disallineamento tra sottofasi presenti nei materiali e nelle fasi durante l’inserimento dell’ordine; i valori presenti erano Null per i materiali e 0 per le fasi (#TT02011/26)
> -	PR - revisione creazione file Riba e bonifici, sostituzione “left or right quotation mark” con ' (quotation mark) e - (En dash) con - (minus) (#TT02815/26)
> -	SD - Griglia pagamenti dentro liquidazione agenti, in caso di pagamento avvenuto o scadenza maturata, la griglia non è più editabile nei valori e mostra correttamente la quota parte maturata nella liquidazione in us.Modifications inside Agent settlemente form can have impact on profiles (#TT04671/24)
> -	SD - Modificato il comportamento della stampa Provvigioni maturate che non gestiva correttamente alcune casistiche di scadenze derivanti da fatture e note di accredito raggruppate negli effetti attivi e modifica della logica per la maturazione della provvigione sulle partite pagate; se inserite in un effetto attivo la maturazione segue la data scadenza effetto (#TT02018/26)
> -	SD - Proporre la data di trasporto con la data odierna durante la creazione della Nota di Credito di Vendita tramite il pulsante Nota di Credito (#TT03251/26)
> -	SD - Rollback Creazione Fatture da DDT: Risolta un'anomalia che impediva l'esecuzione del rollback della procedura di Creazione Fatture da DDT in presenza di sconti di pagamento configurati con il flag “Sconto finale” attivo (#TT3271/26)
> -	WEBAPI - Importazione DDT/Fatture Acquisto con Serial Number: Corretta l’importazione dei Serial Number con codice predefinito (#TT2589/26)


### Patch 707.1-0081 - 16/07/2026

> -	CO - aggiunto messaggio di conferma esecuzione scritture per cost driver. Esecuzione da procedura Elaborazione periodi, Elaborazione Chiusura infrannuale (#TT02740/26)
> -	CO - creazione nuova chiusura infrannuale, revisione gestione dei sottoconti non utilizzati in controlling (#TT03146/26)
> -	FI - Comunicazione liquidazioni periodiche IVA: adeguamento della procedura di elaborazione del calcolo trimestre (#TT03137/26, TT03120/26)
> -	FI - fix giroconto partite - null reference - aliniamento con SP fluentis2015 (#TT03018/26)
> -	FI - il salvataggio delle registrazioni di contabilità generale verificano ora che tutti i conti inseriti siano della società della registrazione contabile (#TT03012/26)
> -	FI - Libro Inventari: revisione della procedura di inserimento dei dati di testata (#TT02929/26)
> -	FI - modificata contabilizzazione automatica fatture di acquisto . Allineamento dei campi totale in valuta, iva indetraibile nel caso in cui l’iva venga modificata manualmente dal riepilogo della fattura di acquisto (#TT03027/26)
> -	FI - Partial unaccounting invoice due to Maturity Reservation (#TT02798/26)
> -	FI - Registrazioni Contabili: revisione proposta del menù rapido nella ricerca registrazioni con gestione della riga di dettaglio espansa (#TT02813/26)
> -	FI - revisione contabilizzazione fatture di vendita con ritenute al lordo, per righe registrazione (#TT03097/26)
> -	FI - revisione stampa liquidazione agenti, revisione campo della provvigione maturata (#TT02338/25)
> -	FI - ulteriore revisione/ottimizzazione della procedura di ‘Acquisizione da registrazioni’ nell’intrastat (#TT02699/26)
> -	MES - Corretto bug nell’import webapi delle dichiarazioni di produzione inerente al serial number del materiale impiegato (#TT02465/26)
> -	MES - Manufacturing Execution System: risolta anomalia che non allineava il calcolo costi con il movimento di produzione quando il centro di costo di riferimento aveva un’unità di misura indicata ma senza fattore di conversione (#TT02837/26)
> -	MES - Ordini di produzione - Verticalizzazione Pharma - E’ stata corretta l’anomalia che non permetteva la memorizzazione di un profilo (#TT00943/26)
> -	MES - Produzione: corretta anomalia nel filtro della Stampa del Foglio di Lavoro, dove il filtro per Macchina non veniva applicato correttamente (#TT02936/26)
> -	PR - acquisizione effetti dalle fatture, gestione progress bar e ottimizzazione (#TT02852/26)
> -	PR - acquisizione effetti dalle partite, revisione assegnazione divisione attiva (#TT02530/26)
> -	PR - contabilizzazione accrediti del modulo portafoglio effetti, impostazione decimali in griglia per campi monetari (#TT02990/26)
> -	SD - Fatture di vendita: aggiornamento logica calcolo colli, che viene calcolato sulla base dei dati presenti in anagrafica articolo (confezionamento, tipo UDC, articoli per collo / colli per articolo) e viene sempre arrotondato per eccesso all'unità intera superiore. Il valore viene invece azzerato se il tipo di fatturazione non è immediata (#TT01041/26, #TT02987/26)
> -	SD - Ottimizzazione procedura importazione offerte Excel tramite BizLink per sconti di riga e sconti finali (#TT02577/26).
> -	WM - Calendario Spedizioni: Corretta destinazione in riquadro rimuovendo informazioni duplicate e provincia errata (#TT02254/26)
> -	WM - Picking: Rivisti e corretti i controlli in cancellazione Spunta (#TT02742/26)
> -	WM - Prototipi - Corretto il calcolo del Totale costo ricaricato. L’applicazione del “Ricarico”, in “Percentuale”, ora viene applicato o sul “Costo industriale” oppure sul “Costo industriale + costi diretti” sulla base di quanto indicato nei “Parametri prototipi” alla voce “Calcolo Totale costo ricaricato con ricarico su” (#TT02850/26)


### Patch 707.1-0080 - 03/07/2026

> -	FI - Export DocFinance: Allineamento della procedura di esportazione, rispetto alla patch 707.078, nel caso in cui il flag di creazione automatica chas flow sia attivo (#TT2911/26)
> -	MS - Pianificazione Generale: risolto bug che causava un errore nell’utilizzo del filtro in griglia nella colonna “Codice Articolo” (#TT02876/26)
> -	SCM - Risolta anomalia in fase di apertura tramite il RibbonReportDesigner nel report PurchaseOrderHoldingValue (#TT00634/26)
> -	SD - Creazione fattura di acquisto da XML: ottimizzati controlli su unità di misura (#TT03224/25)
> -	SD - File sdi XML: corretta formattazione dell'indirizzo nel file xml da inviare allo sdi (#TT01857/26)
> -	SD - Rilasciata lettura automatica della dichiarazione di intento con riporto del riferimento identificativo nella sezione delle spese finali dei documenti di vendita (#TT01229/26)
> -	SH - modificato nome file acquisito da scanner. Aggiunto timestamp al nome per poterlo rendere univoco (#TT01922/26)
> -	SH - workflow con condizioni di accettazione impostate - nel caso di avanzamento di stato massivo per più documenti in contemporanea, la procedura è stata modificata affinchè vengano bloccati con messaggio di errore solo i documenti non validi, mentre gli altri verranno avanzati di stato regolarmente (#TT02593/26)

### Patch 707.1-0079 - 29/06/2026

> -	FI - creazione intrastat da registrazioni, revisione per visualizzazione pop up di 'Elaborazione...' in corso, ottimizzazione, esecuzione arrrotondamento all'unità della massa netta tramite pulsante di raggruppamento anche quando non c'è nulla da raggruppare (#TT02749/26, #TT02699/26)
> -	FI - Gestione Intrastat: revisione della logica di proposta dei documenti nella procedura di creazione automatica da fatture (#TT00245/26)
> -	FI - Gestione Intrastat: revisione proposta campo Provincia di origine nel modello. Modifications inside posting intrastat tab can have impact on profiles (#TT02689/26)
> -	FI - Corretta visualizzazione Stampa Analisi Centri di costo. Modifications inside Stampa Analisi Centri di costo form can have impact on profiles (#TT02702/26)
> -	MES - Generazione commesse di produzione: corretta anomalia che generava dei prototipi commesse di produzione diversi rispetto a quelli richiesti dal tab ordini clienti (#TT02682/26)
> -	MS - M.R.P. - Ora, se si attiva o disattiva il parametro “Controllo fabbisogni con generazione ordini pianificati” viene memorizzato e, alla successiva riapertura della form, il parametro rimane impostato all’esecuzione precedente (#TT02664/26)
> -	PR - aggiunto controllo sulla causale selezionata per le procedure di contabilizzazione insoluto e contabilizzazione insoluto su cessione, che sia stato attivato il flag Provvigioni, se è attiva la gestione delle Commissioni (nei parametri di contabilità) (#TT01741/26)
> -	PR - Anomalia acquisizione effetti attivi - procedura apparentemente conclusa ma schermata in attesa (#TT02530/26)
> -	PR - Stampa lista insoluti: Revisionati i riferimenti relativi a numero documento, data documento e agente nella stampa degli insoluti (#TT2057/26)
> -	SCM - Duplicazione fatture di acquisto: corretta la gestione del riporto della data di competenza nella fattura duplicata (#TT2459/26).
> -	SCM - Ottimizzazione procedure di rollback carico e scarico documenti con articoli gestiti a lotti e serial number (#TT00744/26).
> -	SCM - Reso per riparazione: ottimizzazione gestione reso per riparazione di un articolo con Serial Number (#TT02651/26).
> -	SCS - Rientri di conto lavoro: Modificando il costo dell’articolo di un rientro già caricato l’aggiornamento viene effettuato anche nel costo del movimento di magazzino (#TT2182/26)
> -	SD - Creazione Fattura da DDT: ottimizzato blocco emissione documento quando è presente data fine validità in anagrafica cliente (#TT01856/26).
> -	SD - Offerta cliente con struttura gerarchica - nella tab materiali gestita la conversione del costo materiale in valuta dell’offerta (#TT02681/26)
> -	SD - offerte gerarchiche tab materiali - corretta casistica di gestione valuta diversa tra offerta cliente ed ordine fornitore/fattura fornitore da cui sono presi i costi dei materiali (#TT02791/26)
> -	SDI - Documenti di Acquisto in entrata: Quando lo stato del file SDI viene modificato in “Non assegnato” (per scollegare la fattura di acquisto): I riferimenti alla fattura di acquisto e i dati del fornitore nei documenti di acquisto in entrata vengono automaticamente ripristinati ai valori precedenti al ricevimento del file SDI (#TT260/26)
> -	SH - Bug fix deleting subcollections with custom extension in sales (#TT00969/26)
> -	SH - workflow log - risolto caso per cui una attività di workflow completata tramite task utente, non mostrava più la descrizione (#TT01373/26)

### Patch 707.1-0078 - 15/06/2026

> -	FI - Aggiunta visibilità dei parametri di filtro nella stampa Amministrazione > Percipienti > Calcolo Provvigioni (#TT02180/26)
> -	FI - revisione assegnazione numero cespiti nella procedura di suddivisione cespiti dentro la registrazione contabile (#TT02419/26)
> -	FI - revisione calcolo importi per registrazione automatica giro iva da stampa liquidazione iva definitiva (#TT02548/26)
> -	PR - Gestione della liquidità, revisione inserimento righe disponibilità bancarie da cash flow e da ricerca registrazioni (#TT01923/26 - #TT02211/25 - #TT03176/25)
> -	SD - Fatture di vendita, risolta l'errata applicazione degli sconti finali nella procedura di creazione da DDT per gli articoli con parametro 'Nessuna condizione commerciale' attivo (#TT02260/26)
> -	SH - Risolto un problema di blocco della riga nella griglia di inserimento che si verificava al doppio clic sui campi ComboBox relativi a oggetti referenziati, in assenza di filter widget o filter result.


### Patch 707.1-0077 - 12/06/2026

> -	FI - aggiunta visibilità dei parametri di filtro nella stampa Amministrazione > Percipienti > Calcolo Provvigioni. Modifications inside the form calculate commission report can have impact on profiles.  (#TT02180/26)
> -	FI - Import bank account (#TT02271/26)
> -	FI - revisione contabilizzazione nota di credito acquisti con segni misti e date competenza differenti (#TT02545/26)
> -	MES - Costificazione Ordini di produzione: corretta anomalia che non considerava le variazioni di Macchina e/o Gruppo manodopera nelle Dichiarazioni di produzione rispetto a quelli predefiniti nella Fase di lavoro (#TT02400/26).
> -	PR - Extend the PR_FileTypes column PRFTY_Extension to 4 chars  (#TT02586/26)
> -	SCM - Bolle di Acquisto Rollback Carico Lotti e Serial Number:
>> -	Risolto il rollback dei movimenti di carico da bolla di acquisto, l’indisponibilità era causata dal fatto che i movimenti dei ddt valorizzati in fattura non venivano conteggiati correttamente.  (#TT744/26)
> -	SD - Corretta visualizzazione categoria merceologia in procedura “Duplica e manutenzione listini di vendita” (#TT02219/26)
> -	SD - Corretto ricalcolo colli-pesi su righe ordine cliente al variare della quantità alternativa (#TT00803/26)
> -	WM - Piani di Carico: Calcolo disponibilità ad oggi se data consegna nel passato in creazione piano (#TT02464/26)
> -	WM - Piani di Carico: Corretto calcolo disponibilità in presenza di varianti articolo in creazione piano. Modifications for LoadPlan form can have impact on profiles (#TT01960/26)


### Patch 707.1-0076 - 05/06/2026

> -	ARM - Escluse le collezioni dalla configurazione dell'Audit Trail (#TT05348/25)
> -	FI - Creazione registrazione contabile con analitica: revisione della gestione del campo "Descrizione centri di costo", ora impostato come sola lettura. **Attenzione! Questa modifica può impattare sui profili** (#TT01625/26)
> -	FI - revisione gestione pulsante creazione file Intrastat da ricerca intra1 (#TT02355/26)
> -	FI - revisione gestione segni in causali automatiche con prima registrazione negativa (#TT02176/26)
> -	FI - revisione proposta sottoconti in griglia centri di costo (#TT02420/26)
> -	FI - stampa Riepilogo movimenti contabili con contropartite, revisione repository method (#TT02356/26)
> -	MS - Capacità Centri di lavoro: corretta l’anomalia sulla proposta del periodo visualizzato, diversa dal filtro impostato, allo spostamento di una fase tra due centri di lavoro (#TT02289/26)
> -	PM - Aggiornato report Dettaglio interventi - introdotto totale imponibile e migliorata gestione label colonne.
> -	PR - riconciliazione CC, revisione import file di testo Cbi per gestione conti bancari diversi (#TT02332/26)
> -	SCM - Corretta stampa diretta in registro sdi documenti acquisto in entrata (#TT02149/26)
> -	SCM - Creazione Automatica Ordini - Ordini clienti: campo “Tipo fatturato acquisto” popolato in base ad anagrafica articolo (#TTTT02364/26)
> -	SCM - Creazione automatica ordini fornitori - Ordini clienti: generazione di ordine fornitore con flag abilitato “Esplosione livello da struttura distinta” per articoli senza Distinta Base (#TT2439-26)
> -	SCM - Coretta valorizzazione parziale di commessa a seguito di ordine fornitore con procedura “evasione da progetto” (#TT01632/26)
> -	SD - Creazione Ordini Fornitori da Ordini clienti: se l’articolo non ha il fornitore preferenziale viene bloccata la creazione dell’ordine fornitore e visualizzato il messaggio (#TT2207/26, 2439/26)
> -	SH - allineati campi `SHCNTC_Description e SHCH_Description` per evitare errori in fase di storicizzazione di una anagrafica. Rif. TT02151/26
> -	WM - Registrazioni di Magazzino: Inibita modifica/inserimento per date non successive ultima chiusura (#TT02429/26)

### Patch 707.1-0075 - 26/05/2026

> -	CO - nella gestione assestamenti, per le integrazioni e quando il costo/ricavo è completamente dell’esercizio di calcolo, ora si usa il sottoconto fatture da ricevere/emettere se la registrazione di origine ha il sottoconto di testata compilato (come per le fatture), altrimenti si usano i conti dei ratei (#TT01938/26)
> -	CO - revisione driver di progetto nell’elaborazione del consuntivo di progetto (#TT01593/26)
> -	FI - Aggiunto il flag Includi scadenze non sollecitate nella form di generazione solleciti che, in caso di filtro per data sollecito non poteva restituire le partite mai sollecitate. **Attenzione! Questa modifica può impattare sui profili** (#TT01954/26)
> -	FI - Corretta anomalia nella cancellazione dei clienti dalla lista esclusi da solleciti automatici (#TT01837/26)
> -	Import paghe da zucchetti: revisione gestione data di riferimento e riferimento cdc (#TT05241/25)
> -	Risolvere il problema su algoritmo di creazione NIR da bolla di acquisto quando si usa un lotto di scarico per documenti di reso (#TT02240/26)
> -	Risolvere problemi relativi alla creazione del NIR con lotti (#TT02240/26)
> -	SD - Creazione Ordini Fornitori da Ordini clienti: se l’articolo non ha il fornitore preferenziale viene bloccata la creazione dell’ordine fornitore e visualizzato il messaggio (#TT2207/26)
> -	WM - Prototipi: corretta anomalia all’inserimento di un nuovo componente, con successiva importazione della distinta base del medesimo componente. Il nuovo componente veniva eliminato e i materiali, presenti nella nuova distinta base, li importata al livello 1 del padre (#TT02122/26)

### Patch 707.1-0074 - 15/05/2026

> -	FI - errore apertura partite (#TT02171/26)
> -	FI - migliorato controllo di quadratura per dimensione tra movimenti contabile e centri di costo (#TT01297/26)
> -	FI - nella form di ricerca ‘Commissioni’ è stato inserito un nuovo flag di filtro ‘Da liquidare’, impostandolo si abilita la data di riferimento che sarà utilizzata per visualizzare le righe in maturazione. **Attenzione! Questa modifica può impattare sui profili** (#TT01385/26)
> -	FI - revisione gestione inizio date competenza per le riaperture degli assestamenti, per il caso di rettifiche con data inizio successiva all’inizio esercizio successivo (#TT02150/26)
> -	MS - M.R.P.: corretta anomalia per articoli che sono componenti di altri articoli fittizi (#TT02170/26)
> -	MS - Pianificazione generale: corretta anomalia generata alla generazione di Ordini pianificati di produzione con l’utilizzo di materiali alternativi indicati in Distinta base (#TT01855/26)
> -	SD - Gestione Data Competenza: In fase di evasione ordini, la data di competenza viene automaticamente ricalcolata sulla base della data del documento generato (DDT o fattura)(#TT1950/26)

### Patch 707.1-0073 - 08/05/2026

> -	FI - Generazione solleciti: revisione della proposta relativa ai pulsanti di rollback (#TT01836/26)
> -	FI - migliorato messaggio di warning che non riconosceva correttamente i segni nell’associazione tra file sdi ricevuti e registrazioni contabili in caso di note di accredito ed Autofatture (#TT01425/26)
> -	MS - M.R.P.: il calcolo del livello minimo degli articoli ora viene calcolato non più sulla versione di default ma su tutte le versioni utilizzate. Precedentemente alla modifica, gli articoli utilizzati come componenti in distinta base con una versione diversa da quella di default, non venivano considerati correttamente dall’elaborazione (#TT01809/26)
> -	MS - Pianificazione generale: è stata resa disponibile la possibilità di aggiungere, dall’object navigator, dei filtri di ricerca aggiuntivi (#TT01774/26)
> -	PR - nella riconciliazione conti correnti, quando la riga riconciliata è legata ad una registrazione contabile creata da un’altra procedura allora l’operazione di scollegamento non esegue più la cancellazione della registrazione; se la registrazione è manuale, invece, viene restituito un messaggio di richiesta conferma della cancellazione (#TT01495/26)
> -	SD - Creazione da ddt: risolto assenza modalità di pagamento nelle valorizzazioni di più documenti implicando clienti con parametri raggruppamento in anagrafica (#TT01955/26)
> -	SD - Offerta, ordine, ddt, fattura di vendita, consegna conto lavoro: corretto errore cancellazione articolo con prezzo per unità di misura alternativa in riga esistente (#TT02105/26)
> -	SH - Creazione anagrafica da documenti di acquisto in entrata: revisione delle procedure per la generazione dell’anagrafica a partire dai documenti di acquisto in entrata (#TT00774/26)
> -	SH - Corretto bug nella cancellazione delle sottocollezioni con estensione custom (#TT00969/26)
> -	WebAPI acquisti - risolere problemi di aggiornamento valori su righe articoli (#TT02091/26)
> -	WM - Stampa Inventario a quantità: Risolta errata ubicazione in stampa (#TT01891/26)
> -	WMS Xamarin - Ricevimento merce: Visualizzazione quantità decimali in creazione DDT (#TT01871/26)


### Patch 707.1-0072 - 29/04/2026

> -	CO - Elaborazione costi di Progetto/commessa nella form di Ripresa dati da produzione del Controlling, risolto errore su campo UnitNetPrice (#TT01736/26)
> -	FI - Corretto errore nella stampa Calcolo provvigioni modulo amministrazione che non visualizzava correttamente i dati Ticket (#TT01701/26)
> -	FI - create new parameters `Gen-GlobalSettings_ManageSafT` and `GlobalSettings_ItemMUWeightsForIntrastat`(#TT01888/26)
> -	FI - form di ammortamento cespiti, revisione ricerca cespiti per esclusione righe già totalmente ammortizzate in anni precedenti ma con righe aggiuntive già ammortizzate nell’anno ricercato (#TT01465/26)
> -	FI - Migliorato controllo di quadratura tra i centri di costo e il movimento contabile nei casi in cui nel piano dei conti non è presente un abbinamento conto-centro (#TT01297/26)
> -	MES - Foglio di lavoro: corretta l’anomalia sulla ricerca del filtro relativo agli Ordini cliente (#TT05177/25)
> -	MS - Corretto bug nel calendario della capacità centri di lavoro che non considerava correttamente i valori nel caso in cui fosse inserito 0 come numero macchine o operai (#TT01042/26)
> -	MS - Pianificazione generale - Corretta anomalia che non rigenerava gli Ordini pianificati in ritardo rispetto alla data odierna se richiesto il “Controllo documenti in ritardo con ATP” (#TT01769/26)
> -	MS - Rilascio ordini pianificati - Al rilascio di un Ordine pianificato di produzione con fase esterna, viene verificata la presenza, nei Parametri di Conto lavoro, delle Causali necessarie per la movimentazione. In loro assenza viene visualizzato un messaggio di errore e l’Ordine pianificato non viene rilasciato (#TT01583/26)
> -	MS - Stampe - Ordini di produzione: revisionato il calcolo del costo; ora il tempo di sospensione non viene considerato nel calcolo del costo (#TT01692/26)
> -	QY - Controllo articoli - Importazione articoli da controllare: corretta anomalia sulla ricerca e associazione dei Piani di controllo, anche obsoleti, sulla base della data del documento importato (#TT01883/26)
> -	SCS - Rientro Conto Lavoro: Per le righe di tipo Nota non viene richiesto nessun altro dato oltre alla descrizione (#TT00800/26)
> -	SD - Corretta la gestione di un caso particolare nel calcolo delle provvigioni agente in presenza di righe di storno (Reversal)(#TT01258/21)
> -	SD - Corretta l’importazione della bolla di consegna cliente collegata all’ordine di vendita con proposta dei lotti (#TT01783/26)
> -	SD - Fattura di Vendita - Modifica Progetto (#TT02031/25) Il progetto è modificabile se:
>> - la fattura non è ancora Controllata per lo SDI
>> - non è Contabilizzata con una causale che gestisce la contabilizzazione per progetto
>> - non rappresenta i dati di contratto da riportare nel fiel XML della fatturazione elettronica tramite il relativo parametro globale
> -	SDI - Documenti di acquisto in entrata. È stato modificato il comportamento di stampa dei documenti di acquisto provenienti da SDI (#TT03482/25)
>> - Utilizzando il comando “Stampa” (ribbon Stampa i documenti selezionati) su una selezione multipla di documenti, la stampa viene inviata direttamente alla stampante associata al report delle fatture di acquisto, senza passare dall’anteprima di stampa. In questo caso vengono applicate le proprietà di stampa configurate sulla stampante, come ad esempio la stampa fronte/retro.  
>> - Per visualizzare un documento in anteprima di stampa, è necessario aprire il documento tramite Visualizza Documento e utilizzare il comando Stampa presente nel registro SDI, che consente il passaggio tramite l’anteprima di stampa di Windows.  
> -	SH- `BusinessDocumentItem-UnitNetPrice` logic change (#TT05051/25)
> -	WM - Anagrafica articolo: Salvataggio nota in creazione articolo (#TT01035/26)
> -	WM - Ottimizzazione import WebApi di registrazione di magazzino (#TT01820/26)
> -	WM - Piani di Carico: Aggiunta data merce pronta articolo in dettaglio piano di carico. **Attenzione! Questa modifica può impattare sui profili** (#TT01902/26)
> -	WN - Disponibilità lotti: Corretta data movimento lotto in fatturazione di vendita che creava problemi dopo chiusura di magazzino (#TT01543/26)

### Patch 707.1-0071 - 17/04/2026

> -	Creata stampa standard per la form Visualizzazione Bilancio con centri di costo.
> -	FI - calcolo scritture di assestamento, revisione gestione arrotondamenti righe Cdc (#TT01506/26)
> -	FI - Modificata contabilizzazione rata mutuo. Le date di competenza economica sui conti di costo e sui centri di costo vengono impostate pari alla data registrazione anche in presenza del parametro di inserimento “Nessuno per tipo conto servizi” (#TT00569/26)
> -	FI - Creata stampa standard per la form Visualizzazione Bilancio con centri di costo (#TT01380/26)
> -	MES - Dichiarazioni di produzione: se l’Ubicazione proposta per il versamento del Semilavorato WIP viene annullata nella Fase di un Ordine di produzione, durante la Dichiarazione di produzione viene proposta l’Ubicazione associata alla Causale di carico (se presente) altrimenti rimane vuota (#TT01629/26)
> -	MS - M.R.P: corretta l’anomalia che, in presenza di un articolo gestito con dei valori di approvvigionamento e la richiesta di esecuzione MRP considerando anche il passato, proponeva dei reintegri nel passato (#TT01167/26, #TT01545/26)
> -	MS - Pianificazione generale: corretta l’anomalia che, in presenza di un componente comune a due o più righe commessa e se richiesta la pianificazione con raggruppamento per Articolo da produrre, all’Ordine pianificato generato venivano calcolate date di previsto inizio e fine al più tardi (#TT00987/26)
> -	SD - Corretta la verifica del numero di colli per articolo nell’ordine di vendita (#TT01597/26)
> -	SD - WebApi SalesDeliveryNote, SalesInvoice, Picking - evasione da ordine - non permetere evadere righe evase o forzatamente evase (#TT01744/26)
> - SCS - Corretto aggiornamento costo in movimento rientro di C/L letto da anagrafica articolo (#TT01357/26)

### Patch 707.1-0070 - 10/04/2026

> -	CO - elaborazione periodi, revisione mensilizzazione dati iniziale (#TT01502/26)
> -	FI - Corretta la gestione delle date di fine validità per gli agenti quando vengono inseriti nelle partite aperte dei clienti (#TT01388/26)
> -	FI - form di stampa Bilancio d’esercizio, impostazione di default del flag ‘Visualizza importi segno negativo’ e della causale esclusa ripresa dai parametri di contabilità, causale di chiusura conti. **Attenzione! Questa modifica può impattare sui profili** (#TT01400/26)
> -	FI - il salvataggio della registrazione contabile restituisce un avviso se manca il progetto per i centri di costo della dimensione con 'IsProjectEnabled' true (#TT01641/26)
> -	FI - la riapertura degli assestamenti ora imposta le date competenza economica delle integrazione con stesso range di date delle righe di giornale (#TT01497/26)
> -	FI - La stampa CU dati previdenziali viene riportata correttamente (#TT01180/26)
> -	FI - modificata la stampa della certificazione unica ritenute d'acconto. Il campo sesso riportava di default F anche quando il campo nell'anagrafica percipiente era NULL (#TT01315/26)
> -	FI - revisione gestione tendina di selezione dei centri di costo per dimensioni con flag ‘Progetti’ attiva (#TT00030/26)
> -	FI - revisione impostazione progetto nelle righe di analitica delle registrazioni contabili quando la dimensione prevede il flag ‘Abilita progetti’ (#TT01096/26)
> -	MES - Dichiarazioni di produzione - Corretta l’anomalia che non proponeva Magazzino e Causale di scarto in presenza di un Materiale con una percentuale di scarto predefinita (#TT01246/26)
> -	MS - Commesse di produzione - Corretta l’anomalia, durante la costificazione, che non considerava correttamente il costo preventivo delle lavorazioni su Centri di lavoro a tempo fisso moltiplicando il tempo fisso per la quantità da produrre (#TT05668/25)
> -	MS - Corretto bug nel filtro del report degli ordini di produzione che non filtrava correttamente per l’anno indicato nel filtro (#TT01498/26)
> -	PM - Inserimento righe fatturazione nel tab Fatturazione di un progetto - corretta proposta dell’anno in modo che corrisponda all’anno corrente e non all’anno del progetto (#TT01300/26)
> -	SCM - Corretta valorizzazione dei DDT di acquisto e rientro conto lavoro: è ora possibile valorizzare insieme più righe di DDT di natura diversa (#TT01216/26)
> -	SD - Corretto il funzionamento del filtro di ricerca “confermato” e “non confermato” in Ordini Clienti (#TT01464/26)
> -	SD - Pesi e Volume in tab trasporto: Corretta visualizzazione UM di misura dei pesi e del volume che in alcuni casi non era visbile anche se correttamente calcolata (#TT#TT01521/26 #TT01530/26)
> -	SD/SCM - Duplica documenti di acquisto/vendita, sviluppata esclusione delle righe di analitica legate a centri di costo non validi alla data (#TT01524/26 - #TT01353/26)
> -	SD - conversione offerta di vendita in ordine - se mancante l'articolo da usare per le righe ordine derivate da risorse offerta, la conversione viene bloccata (#TT01220/26)
> -	WM - Picking - Revisione layout dati di dettaglio in griglia di ricerca. **Attenzione! Questa modifica può impattare sui profili** (#TT01463/26)
> -	WM - Prototipi - Corretta l’anomalia che non calcolava correttamente il Costo lavorazione dei componenti di Conto lavoro, in assenza di un listino associato (#TT01526/26)
> -	WM - Stampa packing list: raggruppamento anche per articolo (#TT01567/26)
> -	SH - reso visibile il flag Visualizza Cambio indiretto nella tabella società. **Attenzione! Questa modifica può impattare sui profili** (#TT01157/26)

### Patch 707.1-0069 - 26/03/2026

> -	FI - aggiunto un controllo sull’avvenuta esportazione del tracciato telematico per la comunicazione trimestrale liquidazioni iva che blocca la form dalla modifica dei dati già esportati. **Attenzione! Questa modifica può impattare sui profili** (#TT00972/26)  
> -	FI - Corretta esportazione del tracciato telematico certificazioni uniche delle ritenute d’acconto che non incrementava correttamente la numerazione delle righe dopo la centesima posizione (#TT01198/26)  
> -	FI - corretto errore nella stampa Situazione contabile sottoconti che non gestiva correttamente l’opzione Visualizza Valori di apertura (#TT01256/26)  
> -	FI - la contabilizzazione scritture di assestamento non assegna più le date competenza economica per le righe di rettifica (#TT00789/26)  
> -	FI - revisione contabilizzazione fattura con gestione partite d’acconto, in caso di spese bollo (o altre) aggiuntive ora viene creata una partita separata per l’importo relativo (#TT00891/26)
> -	FI - revisione gestione tipo importo ‘Imponibile sottoconto’ per caso note di credito con segni misti (#TT00769/26)  
> -	FI- Solving Customization issue regarding FsCostCenter with the extension table procedure (#TT01051/26)
> -	MES - Corretto bug nell’import webapi delle dichiarazioni di produzione riguardo al tag QuantityProduced (#TT01226/26)  
> -	MES - MES Solution - Gestione del blocco proposta fase in soluzione tramite le "Causali di sospensione". Alla sospensione di un'attività, indicando una "Causale di sospensione" con l'indicazione di "Blocco proposta fase in M.E.S.", alla successiva proposta delle fasi in lavorazione per il Centro di lavoro, la fase sospesa non verrà visualizzata. Per poter proseguire nella lavorazione della fase sospesa è necessario selezionarla, tramite il pulsante "Seleziona nuove fasi", ed effettuare una dichiarazione di ripresa (#TT05365/25)  
> -	PR - corretto calcolo del cashflow per il flusso relativo agli ordini di conto lavoro. In presenza di calcolo del prezzo utilizzando la quantità alternativa non calcolava correttamente il valore dell’imponibile continuando a leggere la quantità e unità di misura principale. Ora utilizza direttamente la proprietà NetAmount (#TT00873/26)  
> -	PR - Modificato algoritmo di importazione file cbi per i movimenti bancari per considerare tutti i possibili caratteri di controllo LF e CRLF (#TT01009/26)  
> -	SCM - Importazione Prezzi Fornitore: Corretta la ricerca in filtro per i valori della classe e codice articolo (#TT1114/26)
> -	SCM - Costi di magazzino:  
>> -	Una modifica del valore dell’articolo nella fattura di acquisto (sconti, cambio valuta, divisa, prezzo, ecc.) aggiorna sempre: il documento precedente collegato, la registrazione di magazzino (e la registrazione contabile) anche se non direttamente collegata al documento in cui avviene la modifica del valore (#TT01127/26, #TT00868/26 and #TT01096/25 )  
>> -	Una modifica della quantità nella fattura di acquisto non aggiorna mai le quantità nel documento precedente collegato; la variazione della quantità ha effetto sul magazzino solo se la modifica viene effettuata direttamente nel documento che ha generato il movimento di magazzino.  
> -	SD - La data trasporto del DDT viene valorizzata con data e ora di creazione, non ereditata dall’ordine cliente (#TT01187/26)  
> -	SD - Numerazione ddt di conto lavoro, ddt di vendita, corretto errore di numerazione nel caso in cui Progressione data numero sia attivo (#TT00598/26)  
> -	SD - WebAPI importa bolla di consegna e fattura di vendita - consente quantità superiori a quella dell'articolo dell'ordine di vendita correlato (#TT01384/26)  
> -	SD- Corretta la visualizzazione dei decimali nella quantità alternativa nel tab Riepilogo. **Attenzione! Questa modifica può impattare sui profili** (#TT01238/26)  
> -	SD - Conversione offerta in ordine e progetto, gestita propagazione IBAN impostato nella tab pagamenti dell’offerta, anche nella tab pagamenti del progetto (#TT01141/26)  
> -	SH - Anagrafica cliente - Tab Listini: impedito di poter specificare nella stessa riga sia un listino generale che un listino per cliente (#TT1264/26)   
> -	WEBAPI Import: Risolto l'errore in importazione di un file XML/Json contenente solo proprietà referenze (#TT1197/26)  
> -	WM - GetItemsStock: Aggiunte request property per unità di misura alternativa (#TT00959/26)  
> -	WM - WebApi PickingWarehousePosting: Impostato messaggio Success in caso di completamento senza errori (#TT01179/26)

### Patch 707.1-0068 - 12/03/2026

> - ARM - Corretto il problema di creazione degli indici di tabella.   
> - CO - Rivista l’elaborazione dei periodi, esclusione delle righe con date competenza nulle (#TT00971/26) 
> - CO - Implementato un messaggio di avviso quando si tenta di cancellare un nodo in un modello di riclassificazione che risulta referenziato in altre parti del modello (#T00842/26)  
> - FI - Generazione file F24: rivista la gestione dei campi importo con decimali quando è utilizzato il separatore con virgola (#TT01973/25)  
> - FI - Risolto un problema di visibilità nel report di stampa della CU 2026 relativamente ai campi della sezione “Dati Previdenziali”. Le modifiche nella form “Certificazione ritenute telematica” possono avere impatto sui profili (#TT00960/26)  
> - FI - Nella testata dell’Intrastat acquisti sono stati inseriti due flag per l’abilitazione delle sezioni beni o servizi. La creazione tramite procedure automatiche restituisce un messaggio di conferma relativo all’esclusione delle righe delle sezioni non abilitate; la creazione del file intra esclude le righe presenti in sezioni beni o servizi non attive. Le modifiche nella form Intrastat possono avere impatto sui profili (#TT00823/26)  
> - MES - Corretto bug nella registrazione delle dichiarazioni di produzione che non riportava correttamente nel movimento la quantità alternativa (se utilizzata) inserita nel materiale consumato (#TT01018/26)  
> - PM - Valorizzazione interventi: nella riga descrittiva in fattura relativa all’intervento viene ora riportata anche la descrizione del tipo intervento, oltre al codice (#TT00775/26)  
> - PR - Modifica nella creazione del file SDD (#TT05663/25)  
> - PR - Risolto errore nella ricerca dei pagamenti fornitori da contabilizzare quando l’oggetto FSSupplierPaymentDetail è personalizzato (#TT00483/26)  
> - RN - Corretto un problema nella fattura di acquisto (#Tipo nota di credito): quando veniva impostata una spesa finale di tipo bollo e nelle righe erano presenti prezzi o quantità negative, il messaggio di richiesta di inversione del segno della spesa finale non gestiva correttamente il rifiuto dell’utente (#TT00726/26)  
> - SD - Evasione ordini in DDT e Fatture: i centri di costo e ricavo non vengono più riportati sulle righe di tipo “nota” quando è attivo il flag “Ricalcola centri di costo/ricavo” (#TT00801/26)  
> - SD - Creazione ordine fornitore da ordine cliente: sulle righe articolo dell’ordine fornitore vengono ora riportati il magazzino e la causale previsti per il tipo ordine creato (#TT00889/26)  
> - SD - Offerte multilivello: gestito messaggio bloccante in fase di conversione in ordine quando manca il codice IVA nei materiali (#TT01031/26)   
> - SD - WebApi SalesInvoice e POS: corretto l’aggiornamento, evitando la modifica della data con quella corrente (#TT01107/26)  
> - SD - Corretto lo storno della fatturazione in presenza di articoli con prezzo negativo. In fase di generazione della nota di credito l’importo viene ora riportato con segno positivo, garantendo la corretta valorizzazione dell’imponibile totale (#TT01045/26)  
> - SD - Scarico magazzino da rendita: ottimizzata la chiamata dell’algoritmo UpdateBatchRegister (#TT01149/26)  
> - SH - Risolto il problema nel report retrieval, che ora considera anche il campo “itemnature” quando aperto in Report Designer (#TT00903/26)  
> - SH - Contatti - Indirizzi alternativi: riportata la ragione sociale a 80 caratteri (#TT01039/26)  
> - WM - Analisi Disponibilità con dettaglio distinta base: corretta la mancata valorizzazione delle colonne quando la versione di distinta nei componenti era vuota (#TT00602/26)  
> - WM - Abilitato il cambio della classe articolo tramite WebAPI (#TT05186/25)  
> - WM - Liste di prelievo UDC: aggiunto il nuovo report “Packing list” (#TT01567/26)
> - WM - Distinta Base: corretto l’errato aggiornamento dell’unità di misura nei componenti con UM predefinita.  (#TT00363/26)
> - WM - Valorizzazione di Magazzino: ora è possibile cancellare movimenti di magazzino che hanno una referenza negli errori di chiusura (#TT00888/26)  
> - WM - Piani di Carico: rivista la gestione delle unità di misura in creazione lista UDC (#TT05221/25)  
> - WM - Piani di Carico: ripristinata l’evasione ordini cliente in “Rilascio” con la cancellazione del picking (#TT01008/26)  
> - ImportPurchasePriceLists - Inserito il nome corretto nella route “ImportPurchasePriceLists” (#TT01123/26)  

### Patch 707.1-0067 - 26/02/2026

> - FI - Revisionata la gestione della contabilizzazione e del rollback delle scritture di assestamento (#TT00808/26)  
> - MES - Corretto bug nell’importazione tramite WebAPI delle dichiarazioni di produzione, nelle quali, nel caso in cui il lotto del materiale importato fosse inesistente, veniva proposto un lotto con la logicaFIFO anche se il tipo prelievo dell’articolo era manuale. Ora, se il tipo prelievo dell’articolo è manuale e nei parametri degli ordini di produzione è attivo il flag “Gestione automatica dei lotti e SN”, in caso di lotto inesistente viene creata la riga materiale senza associare un lotto (#TT00711/26)  
> - MES - Corretto bug nel calcolo del costo dell’articolo prodotto tramite la dichiarazione di produzione quando nel ciclo erano presenti fasi esterne prima dell’ultima fase interna (#TT00748/26)  
> - MES - Corretto bug nel calcolo del costo dei materiali degli ordini di produzione, che non considerava correttamente le chiusure di magazzino (#TT00452/26)  
> - SD - Ottimizzata l’importazione tramite WebAPI dei listini di vendita corposi. Aggiunta la possibilità di effettuare l’update degli articoli per inserirli nel listino (#TT04887/24, #TT05479/25)  
> - SD - Se l’utente porta in stato “controllato” e poi “non esaminato” una fattura di vendita creata da DDT, sarà possibile effettuare il rollback dell’operazione per cancellare la fattura (#TT05405/25)  
> - SD - Importo ordine di vendita WebAPI: quando avviene l'esecuzione forzatamente, da aggiornare anche ForceExecutedQuantity su articoli di ordine cliente (#TT00825/26)  
> - SD - Dettaglio righe ordini clienti: corretta la visualizzazione del codice e della descrizione articolo cliente nella griglia dei risultati (#TT00297/26)  
> - WM - Prototipi - Corrette le anomalie che non calcolavano correttamente la componente del Costo macchina e quella degli Altri costi (#TT00716/26)  
> - WM - Corretta la valorizzazione di “Livello”, “Priorità” e “Articolo Padre” nell’analisi disponibilità con dettaglio distinta base (#TT00602/26)  
> - WM - Corretto bug che generava giacenze negative dopo la modifica della registrazione di un movimento di magazzino (#TT00644/26)

### Patch 707.1-0066 - 20/02/2026

> -	FI - change D300 - fiscal RO changes add new fields (#TT00820/26)
> -	MES - Corretto bug nel report Foglio di Lavoro nel quale venivano visualizzati dei valori con il formato inglese (#TT00688/26)
> -	MS - Corretto bug sul calcolo del tempo di occupazione delle fasi di lavorazione (#TT05544/25)
> -	PR - revisione contabilizzazione da riconciliazione bancaria, se si effettuano chiusure partite ora la riga banca importata da file non viene più ricalcolata (#TT05304/25)
> -	SCM - Registrazione DDT di Acquisto: Risolto errore che si verificava durante il caricamento di un DDT, in presenza del parametro Tralasciare l’articolo senza magazzino e causale (#TT00768/26)
> -	SD - Creazione Fattura da DDT: Se per il cliente risultano Fatture di Acconto non ancora chiuse, la procedura di valorizzazione segnala all’utente la presenza di acconti aperti (#TT05473/25)
> -	SD - Evasione DDT e Fatture da ricerca Ordini cliente: Abilitata la proposta automatica dei lotti anche per l’evasione da ricerca ordini, quando il flag Proposta lotti è attivo e la tipologia di prelievo del lotto non è manuale (#TT05623/25)
> -	SD - Fatture di Vendita: In fase di emissione di una nota di credito mediante la procedura di Storno fatturazione viene ora valorizzato il campo Base liquidazione agenti (#TT00632/26)
> -	SD - Inserita la possibilità di selezionare più articoli nell'Help articoli. **Attenzione! Questa modifica può impattare sui profili** (#TT02312/24)
> -	SD - Inserita la possibilità, nell'importazione WebAPI di picking, DDT e fatture, di evadere le righe ordine inserendo la proprietà OrderItem che trasferisce tutte le proprietà dell'articolo (#TT04674/25)
> -	SD - Nell'importazione Web API delle fatture di vendita, vengono correttamente inserite le scadenze anche nel caso in cui si inseriscano nel file (#TT00736/26)
> -	SD - Ordini Cliente: Abilitata la possibilità di aggiungere CIG e CUP alla griglia di ricerca degli ordini di vendita (#TT00659/26)
> -	WM - Prototipi - Corretta l’anomalia che, durante la creazione di un nuovo prototipo, non veniva ricalcolato correttamente la componente di costo del materiale (#TT00666/26)
> -	WM - Registrazioni di Magazzino - Abilitata quantità movimento se UM alternativa specificata (#TT00802/26)

### Patch 707.1-0065 - 13/02/2026

> -	FI - Contabilizzazione Compensi ed Enasarco: revisione delle procedure di contabilizzazione dei compensi e dei contributi Enasarco, con revisione delle relative procedure di rollback (#TT00330/26)
> -	FI - creazione file F24, revisione record 50.01 (#TT01973/25)
> -	FI - PaymentImport fix - delete FSMaturityPaymentReservation (#TT00631/26)
> -	FI/PR/CRM - WebApi evict (#TT03911/25)
> -	Framework - Risolta l’anomalia che, aprendo un documento, causava uno sfarfallio iniziale nell’evidenziazione dei campi obbligatori (quelli evidenziati in rosso) (#TT00553/26)
> -	Impostazione Xslt di visualizzazione Liquidazione iva periodica (#TT00520/26)
> -	MS - Capacità Centri di lavoro - Risolta l’anomalia nelle Fasi con Centri di lavoro a tempo fisso: lo spostamento tra le date generava un’eccezione e impediva il corretto ricalcolo del tempo (#TT00599/26)
> -	MS - Corretto bug in costificazione che non calcolava correttamente il costo per le fasi a tempo fisso (#TT05668/25)
> -	MS - MES - Ora se la numerazione dei documenti commesse di produzione, ordini pianificati, ordini di produzione e di conto lavoro sono con periodo Annuale, la numerazione proposta dipenderà dall'anno della data del documento appena inserito (#TT00040/26)
> -	MS e MES - Materiali proposti al Completamento dati ordine
> -	PM - risolto caso di segnalazione nella ricerca interventi in presenza di customizzazioni (#TT00466/26)
> -	revisione calcolo scaglioni Firr (#TT00516/26)
> -	Risolto errore durante la ricerca di documenti su tab precedenti di NIR quando esiste custom per oggetto PurchaseDeliveryNote o PurchaseInvoice(#TT00653/26)
> -	SD - Creazione Fatture da DDT: Nel caso di valorizzazione di più DDT con spese di tipo percentuale, le spese vengono riportate in Fattura come spese a valore, con importo pari a quello indicato nel DDT (#TT00560/26)
> -	WM - Aggiunta proprietà “Qtà Impegno” in analisi disponibilità con dettaglio distinta base (#TT05061/25) **Attenzione! Questa modifica può impattare sui profili**
> -	WM - MS - MES: Allineato il comportamento dell’utilizzo dell’unità di misura alternativa all’interno di tutte le form delle aree logistica, pianificazione e produzione, nel caso in cui fosse attivato il flag Tassativo (#TT05379/25)
> -	WM - Stampa inventario - Corretto filtri tipo e categoria fiscale non funzionanti in valorizzazione LIFO (#TT00404/26)
> -	WM - Valorizzazione magazzino - Limitato il controllo giacenza su articoli fittizi alla data chiusura (#TT00541/26)
> -	WMS - Articoli fittizi possono non possono essere inventariati (#TT05113/25)
> -	È stata revisionata la modalità di proposta dei materiali nel completamento dati ordine degli Ordini pianificati e degli Ordini di produzione. Al momento della richiesta di completamento, viene visualizzata una finestra in cui è possibile scegliere quale data considerare per la verifica della data di validità del componente della distinta base.
> -	Le opzioni disponibili sono: Data prevista inizio (proposta predefinita) e Data odierna (#TT02644/25)

### Patch 707.1-0064 - 05/02/2026

> -	FI - Intrastat - in caso di importo 0 il raggruppamento mantiene il campo del segno impostato a 1 (#TT00417/26)
> -	FI - Partite: Modificata la gestione di FSMaturity in custom (#TT00180/26)
> -	FI - Revisione chiusura partite in registrazioni contabili, lock random su update nei solleciti (#TT01305/25)
> -	MS - Corretto bug nella procedura MRP che non generava correttamente gli ordini pianificati nel caso in cui fosse attivo il flag Considera passato (#TT05561/25)
> -	PM - Progetti - contatore Giorni eseguiti, corretto il calcolo per un caso in cui non venivano considerati nei conteggi gli interventi che hanno una dichiarazione attività collegata (#TT00441/26)
> -	SCM - Contabilizzazione fatture di acquisto: revisione della procedura di rollback della contabilizzazione in presenza di partite già pagate (#TT00381/26)
> -	SCM - Nell'importazione WebAPI, viene considerato il codice lotto fornitore inserito negli articoli e non viene sovrascritto con quello di anagrafica lotto (#TT04840/25)
> -	SCM - Risolta anomalia che in alcuni casi non visualizzava la causale o l’ubicazione inserita sulla prima riga articolo di un DDT di Acquisto (#TT00188/26)
> -	SCM - Risolto errore relativo all’impossibilità di importare tramite WebAPI la proprietà CountryId (#TT04957/25)
> -	SCM - Valorizzazione DDT di Acquisto: Corretto errore nella valorizzazione di un DDT contenente articoli gestiti con serial number (#TT00530/26)
> -	SD - Fatture di Vendita: Risolta anomalia che attivava il pulsante Salva nelle fatture Consegnate, quando era attivo il flag Valori modificati manualmente nel tab Trasporto (#TT04757/25)
> -	SD - Ordini clienti: Risolto errore che talvolta si verificava al salvataggio di un ordine generato mediante Evasione da Progetto (#TT00455/26)
> -	SD - Corretto errore nella stampa delle provvigioni maturate, modulo vendite, che presentava la provvigione come non maturata, anche se la partita era chiusa, nel caso in cui il pagamento veniva registrato assieme al pagamento di un insoluto (#Ticket 353/26)
> -	SD - SalesOrder-Expand first level logic modification(#TT00368/26)
> -	WM - Valorizzazione di magazzino - Controllo giacenze negative lotti anche se magazzino ammette giacenze negative (#TT00344/26)

### Patch 707.1-0063 - 02/02/2026

> -	Cambia formato Data Valuta e Data Valuta NIR, rimuovere la parte ORA (#TT00290/26)
> -	CO - implement progress bar in scritture di rettifica (#TT04382/25)
> -	CO - Ottimizzazione elaborazione periodi (#TT00435/26)
> -	FI - CU2026, revisione tendina di regime escluso (RF19) **Attenzione! Questa modifica può impattare sui profili** (#TT00248/26)
> -	FI - Links changement in Purchase invoices accounting procedure. Small improvements in supplier invoice accounting (#TT00280/26 )
> -	FI - Registrazioni Contabili, Movimenti Contabili: Revisione salvataggio dei profili (#TT00052/26)
> -	FI - time out in query executed during import from DocFinance (#TT00192/26 / TT03926/25)
> -	FI - Webapi sull’oggetto FSPosting, revisione dell’importazione per gestire gli automatismi di chiusura partite delle registrazioni di pagamento/incassso (#TT05518/25)
> -	MES - Corretto bug nell'import Webapi delle dichiarazioni di produzione (#TT00459/26)
> -	MES - Ordine di produzione - Corretta l’anomalia per cui, eseguendo una nuova form di filtro, dopo la selezione di un oggetto Tile con valori maggiori di zero e la pressione del
> -	MRP - correggere il caso di calcolo per i documenti con data degli ordini di vendita futura
> -	MS - Corretto bug in pianificazione generale che nel caso in cui fosse attivato il flag "Esecuzione MRP dopo pianificazione" veniva rimosso il flag "Pianificati" nei parametri della procedura MRP (#TT00168/26)
> -	MS - Corretto bug in pianificazione generale nel caso in cui venissero pianificate nuovamente commesse in stato esecutivo o lanciato (#TT00046/26)
> -	MS - Corretto bug nella procedura MRP che in alcuni casi non creava correttamente gli ordini pianificati per i figli degli articoli fittizi (#TT04427/25)
> -	MS - Corretto errore che nella procedura di Generazione commesse di produzione che dal tab sottoscorta non riporta tutti gli articoli da inserire in commessa (#TT02716/25)
> -	MS - Corretto errore che nella procedura di Generazione commesse di produzione che dal tab sottoscorta per il quale la form andava in crash nel caso in cui fossero presenti molte righe da caricare (#TT00861/25)
> -	MS - Ottimizzata e migliorata la parte grafica della form Capacità centri di lavoro (#TT05531/25)
> -	PR - L'importazione file nella riconciliazione bancaria non popola i campi. **Attenzione! Questa modifica può impattare sui profili** (#TT05582/25)
> -	Rilascio stampa CU2026
> -	Risolto bug nello script editor per generare il codice per aprire una form
> -	SCM - Corretto l'aggiornamento degli importi nella registrazione di magazzino generata dal carico di un DDT, in caso di cancellazione di una riga spese dai riepiloghi del documento (#TT00408/26)
> -	SD - Generazione file XML della fatturazione elettronica: è possibile creare un file custom per le righe fattura personalizzando l'algoritmo CheckSalesInvoiceItemForElectronicExportLinesDetail (#TT5255/25)
> -	SD - Nella creazione del file Sdi IT, valorizzazione tag `<NumeroCivico>` del cedente/prestatore e cessionario/committente (#TT05470/25)
> -	SD - Offerte di vendita gerarchiche: Introdotta la possibilità di inserire materiali con tipo riga Articolo non codificato digitando direttamente la descrizione articolo (#TT00296/26)
> -	SD - Ottimizzazione webapi ordine cliente(#TT04576/25)
> -	SD - Revisione calcolo automatico liquidazione agenti quando sono presenti fatture di vendita con divise differenti. **Attenzione! Questa modifica può impattare sui profili** (#TT05266/25)
> -	SD - Risolta un’anomalia durante lo scarico di documenti contenenti articoli gestiti a lotti e numeri seriali, inseriti con quantità negative (#TT05672/25)
> -	SD - Shippings - Calendario Spedizioni - Corretto errori in creazione spedizioni da calendario (#TT00391/26)
> -	SH - Configurazione Documenti Elettronici: Corretto anomalia nel salvataggio delle configurazioni per società (#TT197/26)
> -	SH - Prototipi - La dimensione del campo note di fase è stata uniformata a quella delle note di fase del ciclo di lavoro in quanto, all’importazione di quest’ultime nelle fasi del prototipo, veniva generato un errore di dato troncato se la nota di fase del ciclo di lavoro eccedeva di 512 caratteri (#TT00166/26)
> -	WMS - Xamarin - Corretta perdita di login in (dis)connessione device bluetooth (#TT04829/25)
> -	relativo tasto di Ricerca, non veniva visualizzato alcun dato. Era necessario eseguire una seconda Ricerca per visualizzare correttamente le informazioni (#TT00345/26)

### Patch 707.1-0062 - 16/01/2026

> -	CO - nelle scritture di integrazione delle Chiusure infrannuali ora Fluentis restituisce un messaggio se la registrazione da creare non ha righe a causa del valore 0 dell’integrazione da eseguire (#TT04864/25)
> -	FI - la contabilizzazione ora valorizza l’analitica della registrazione solo per i sottoconti economici o per i patrimoniali che hanno la gestione centri aziendali attiva (#TT00169/26)
> -	MES - Importo WebApi segnalazioni di produzione - nuova opzione "RegisterSignalAfterInsert" - registra automaticamente dopo l'inserimento (se la registrazione da errori, viene eseguito un rollback anche per l'inserimento di segnalazione) (#TT00095/26)
> -	MS - Fasi standard - La colonna del Tempo fisso non è più modificabile in quanto è relativa al Centro di Lavoro e non alla Fase standard (#TT00104/26)
> -	PM - Corretto funzionamento codici per l'elaborazione "Stato avanzamento lavori": CNTP001 - CNTP002. Ora le scritture contabili relative ad acquisti e vendite collegate a progetto, sono incluse correttamente nel SAL (#TT03598/25)
> -	PM - WEBAPI importazione interventi - gestita caso in cui righe servizi non codificate con progetto associato non venivano importate (#TT05501/25)
> -	PM - WEBAPI interventi - gestita importazione interventi senza ore di pausa (#TT05108/25)
> -	PR - Lock Manager: corretto errore in fase di inserimento riga all’interno del blocco cliente (#TT00027/26)
> -	PR - Stampa dilazione media incassi: revisione proposta della data scadenza nel report (#TT05491/25)
> -	SCS - Se nei parametri di Conto lavoro è attivo il flag Controlla disponibilità, durante l’evasione di un ordine in DDT di conto lavoro viene verificata la disponibilità del materiale presso il magazzino del terzista. Se la disponibilità è uguale o superiore alla quantità residua del materiale, la quantità da evadere proposta sarà zero. Se la disponibilità è inferiore, la quantità da evadere proposta sarà calcolata come differenza tra la quantità residua e la disponibilità nel magazzino del terzista (#TT01615/25)
> -	SD - Creazione Fattura di Vendita da Gestione anticipi: La fattura generata dalla gestione anticipi non riporta gli sconti predefiniti per cliente o tipo pagamento (#TT04844/25)
> -	SD - Correzione del calcolo della percentuale dell’agente sugli articoli del documento di vendita dopo la modifica dello sconto finale (#TT04058/25)
> -	WM - Brogliaccio di Magazzino: Corretto calcolo giacenza iniziale con rimanenze nel periodo di stampa (#TT00142/26)
> -	WM - Brogliaccio di magazzino: Corretto errore “summaryTemplate missing” (#TT00170/26)
> -	WM - Spedizioni - Corretta errata evasione ordini clienti creando picking con tipo senza evasione (#TT05607/25)
> -	WM - Stampa inventario a quantità - spostato totale di magazzino nel footer per problema di caricamento del dato con molte righe (#TT00008/26)

### Patch 707.1-0061 - 09/01/2026

> -	FI - Stampa di controllo cespiti, revisione per calcolo del tipo operazione iva indetraibile (#TT05537/25)
> -	FI- Compensazione veloce: inserito messaggio di avviso quando si compensano partite riferite ad un anno non presente all’interno dei parametri di contabilità (#TT05459/25)
> -	MS - Corretto bug che non riportava le note dei materiali presenti in distinta base negli ordini pianificati generati (#TT05675/25)
> -	SH - Risolto bug per aggiungere moduli custom allo script delle importazioni Excel (#TT05655/25)
> -	SCM - Corretta anomalia che non riportava le righe di tipo note in fase di evasione di una Commessa di acquisto in Ordine fornitore (#TT05403/25)
> -	SCM - Evasione Commessa di acquisto in Ordine fornitore: le informazioni contenute nel tab analitica degli articoli vengono ora proposte sulla base delle priorità inserite nei parametri ordini di acquisto (#TT05615/25)
> -	SCM - Importazione da prezzi fornitore: Se nel file di importazione Prezzi fornitore da Excel è stato indicato uno sconto, questo potrà essere riportato nel Listino fornitore generato dall’importazione prezzi fornitore, utilizzando la tipologia di sconto indicata nei parametri della procedura (#TT05273/25)
> -	SCM - Risolta anomalia nell’apertura di un ordine fornitore che talvolta non visualizzava il riferimento alla commessa di produzione su alcune righe articolo, in presenza di un profilo personalizzato (#TT05524/25)
> -	SD - Ottimizzazione importazione ordini di vendita WebApi (#TT04576/25)
> -	SD - Stampa DDT di Vendita: Corretta la visualizzazione dell’unità di misura nella stampa nel caso di prezzo articolo riferito all’unità di misura alternativa (#TT05230/25)

### Patch 707.1-0060 - 22/12/2025

> -	FI - creazione compensi da file Sdi, revisione per gestione quantità di riga del file Xml (#TT04742/25)
> -	FI - revisione contabilizzazione documenti per valorizzazione dimensione progetti, in caso di utilizzo di un centro di progetto diverso da quello di default Fluentis non inserisce più un doppione con quello di default (#TT05570/25)
> -	FI - revisione contabilizzazione fatture di acquisto con incrementi multipli sullo stesso cespite (#TT05558/25)
> -	MS - Corretto bug in pianificazione generale legato all’utilizzo di articoli fittizi in distinta base (#TT04427/25)
> -	MS - Corretto bug in Schedulazione a capacità finita che raggruppava in alcuni casi gli ordini pianificati creati anche se non richiesto (#TT05238/25)
> -	MS - Corretto bug nel report della costificazione commesse che non calcolava correttamente il costo totale se non fosse stata inserita la dichiarazione di chiusura dell'ultima fase (#TT04907/25)
> -	MS - Corretto bug nella procedura MRP inerente allla creazione di ordini pianificati raggruppati per gli articoli figli (#TT04735/25 )
> -	SCM - Creazione Fattura di Acquisto da Documenti di acquisto in entrata: per gli articoli privi di unità di misura nel file XML, la fattura viene generata utilizzando l’unità di misura selezionata nella procedura di creazione (#TT05445/25)
> -	SCM - Fatture di Acquisto: disattivando il flag Rivalsa IVA sulle righe di tipo omaggio l’imposta relativa non viene più inclusa nel totale del documento (#TT01160/25)
> -	SCM - Risolto errore che in alcuni casi impediva la cancellazione dei DDT di Acquisto per i quali era stato effettuato un tentativo di valorizzazione (#TT05568/25)
> -	SD - Conversione Offerta di Vendita in Ordine: se il cliente intestatario dell’offerta è stato bloccato nel Lock Manager la creazione dell’ordine viene bloccata (#TT05495/25)
> -	SD - Conversione Offerta in Ordine Cliente: Nel riferimento all’offerta presente sulle righe articolo dell’ordine viene ora riportata la data dell’offerta anziché la data di creazione (#TT05527/25)
> -	SD - Nelle Offerte gerarchiche, la modifica dell’articolo nella sezione Materiali aggiorna ora automaticamente anche la relativa descrizione (#TT05534/25)
> -	WMS - Inventario - Corretta lettura barcode per conto (#TT05102/25)

### Patch 707.1-0059 - 12/12/2025

> -	Aggiunta del flag StartTls sul connettore Mail del servizio BizLink.
> -	Bizlink - Import Excel Listini Fornitori: il listino viene generato sulla società/divisione indicata nei parametri di importazione (#TT05054/25)
> -	Bizlink - Import Excel Ordini Clienti: ora è possibile importare ordini selezionando Tipi e Soluzioni di pagamento non associati ad una nazione (#TT05272/25)
> -	CO - Elaborazione periodi - ottimizzazione (#TT05417/25)
> -	FI - Creazione registrazioni contabili: risolto problema in fase di inserimento registrazioni in prima nota (#TT05213/25)
> -	MS - Aggiunto l’id nella risposta della webapi ReleaseResourcesRequirementsOrders (#TT04918/25)
> -	MS - Nel report della costificazione commesse è stato aggiunto il riepilogo per articolo anche nel caso in cui la commessa sia multiprodotto (#TT05218/25)
> -	PR - Corretto errore nel calcolo del Fatturato 12 mesi precedenti e visualizzazione clienti nella procedura Esposizione clienti. Modulo Rischio clienti(#TT04644/25)
> -	PR - nei parametri dei pagamenti fornitori è stato inserito un nuovo parametro, non obbligatorio, per impostare i 3 caratteri da utilizzare di default per il metodo di pagamento (label “modalità versamento”) Tale valore viene riportato in testata della distinta di pagamento e viene utilizzata per il tag PmtMtd. Se il campo in testata è vuoto, si usano come in precedenza TRF per i bonifici su iban IT e TRA per i bonifici con iban non IT. **Attenzione! Questa modifica può impattare sui profili** (#TT04309/25)
> -	QY - Certificati di analisi - Corretta l'anomalia della mancata importazione del riferimento del Lotto dai controlli effettuati (#TT05415/25)
> -	Revisione gestione cambiamento Cdc nei documenti per le righe della dimensione progetti già valorizzate (#TT05477/25)
> -	SCM - Importazione da prezzi fornitore: Abilitata la possibilità di applicare un filtro sulle colonne Classe e Codice Articolo (#TT04060/25)
> -	SCM - Correzioni dell'allocazione delle fatture d'acquisto (#TT05268/25)
> -	SD - Il cambio del centro di costo ora va a riassegnare il sottoconto verificando il tipo contabilizzazione articolo (#TT05483/25)
> -	SD - Calendario spedizioni - corretto funzionamento "Passa allo stato successivo" da tasto destro ed ordinamento stati all'interno della videata della spedizione (#TT05360/25)
> -	WM - Aggiunto parametro ShowItemsArchived (default: false) all'API WM/ItemsAvailability/getItemsAvailability (#TT05322/25)

### Patch 707.1-0058 - 04/12/2025

> -	CO - Coretto bug nella procedura di Calcolo costo inerente al calcolo con l’area gestionale (#TT04832/25)
> -	FI - Creazione registrazione contabile da documenti acquisto in entrata: revisione modifica e salvataggio della data competenza in registrazione contabile. **Attenzione! Questa modifica può impattare sui profili** (#TT03307/25)
> -	FI - Stampa estratto conto: Revisione della stampa dell’estratto conto, ora vengono riportati anche i dettagli di conto e sottoconto dell’anagrafica (#TT05044/25)
> -	La modifica del progetto della riga articolo fa ricalcolare il centro della dimensione progetti nel tab di analitica (#TT4994/25)
> -	MES - Corretto bug nel completamento dati ordine negli ordini di produzione (#TT04902/25)
> -	MES - Corretto bug nelle registrazioni delle dichiarazioni di produzione nel calcolo della disponibilità del lotto nel caso questo avesse una data superiore a quella della registrazione stessa (#TT04517/25)
> -	MES - Corretto bug nell'importazione delle dichiarazioni di produzione tramite WebApi nel caso in cui venisse importata anche la variante (#TT05277/25)
> -	MES - Corretto il calcolo della quantità impegnata nel caso venisse inserita una quantità negativa in un componente dell'ordine di produzione (#TT04892/25)
> -	MES - Dichiarazioni di produzione - Nelle dichiarazioni di fasi non movimentabili Il magazzino di versamento delle quantità prodotte e scartate non viene più proposto e non è obbligatorio (#TT05292/25)
> -	MES - Nelle dichiarazioni di produzione, l’ubicazione di versamento viene presa dall’ubicazione dalla fase dell'ordine di produzione e non dalla fase standard (#TT05094/25)
> -	MES - Non è più possibile cancellare i materiali negli ordini di produzione in stato evaso (#TT04893/25)
> -	QY - Tipi prova - Risolta anomalia che visualizzava, nella colonna Categoria tipo prova, le categorie di tutte le società (#TT05260/25)
> -	SCM - Documenti di Acquisto in Entrata: Corretto errore nella procedura di Creazione Fattura di Acquisto da documento Sdi (#TT05275/25)
> -	SD - Shipping Planner - il passaggio allo stato successivo non funzionava (#TT05360/25)
> -	WM - Aggiunto il Lotto Fornitore in inserimento registrazioni con Web Api (#TT04962/25)
> -	WM - Corretta valorizzazione della UM alternativa in generazione DDT e Fattura da picking (#TT04628/25)
> -	WM - Corretto errore in creazione DDT da lista di prelievo UDC in mancanza di UM peso con flag di riferimento attivo (#TT04650/25)
> -	WM - Implementata la possibilità di personalizzare tramite script la possibilità di scrivere anche nella seconda descrizione dell’articolo nel caso in cui si utilizzi il codificatore presente nella classe (#TT05362/25)
> - SCM - Quando nell’anagrafica cliente è configurata una spesa percentuale con il flag “Valore spesa minima” attivo, nel documento viene applicato l’importo minimo qualora le spese calcolate risultino inferiori. In caso contrario, la spesa viene determinata come percentuale sull’imponibile (#TT05073/25) 

### Patch 707.1-0057 - 28/11/2025

> -	FI - Corretto comportamento del flag Contabilizzato nel compenso percipiente, editabile se non contabilizzato con la procedura automatica e bloccato nel caso contrario. **Attenzione! Questa modifica può impattare sui profili** (#TT05242/25)
> -	FI - Creazione registrazione contabile cespiti: risolto problema nella registrazione dei cespiti utilizzando la funzionalità “Suddividi cespite” (#TT04778/25)
> -	FI - nei compensi, proposta dei centri di costo legati al costo della contribuzione inps, che vengono ora contabilizzati nella contabilizzazione pagamenti che rileva il costo (#TT04459/25)
> -	FI - per la localizzazione IT, nelle griglie che mostrano i saldi dei sottoconti ora si visualizza la data fine validità di ogni sottoconto. La contabilizzazione ora testa inizialmente se ci sono sottoconti con data fine validità antecedente alla data di riapertura conti e in caso blocca la contabilizzazione. **Attenzione! Questa modifica può impattare sui profili** (#TT04124/25)
> -	MES - Corretto bug negli ordini di produzione, che in alcuni casi il ricalcolo dei costi dell'ordine di produzione rimaneva bloccato (#TT04042/25)
> -	MS - Corretto bug in schedulazione a capacità finita che non rimuoveva le commesse elaborate dal tab commesse e rielaborandole creava ordini pianificati doppi (#TT04779/25)
> -	MS - Implementato nella capacità centri di lavoro un controllo che impedisce di spostare le fasi in giorni non compresi nel range di date filtrate (#TT05140/25)
> -	SCM - Risolta un’anomalia che impediva il corretto aggiornamento del progetto indicato in testata del documento sulle righe di tipo spese e note (#TT05017/25)
> -	SD - Nei casi in cui la propagazione degli Extra Data tra documenti non è applicabile, l’Extra Data inserito nel documento di origine viene riportato nel documento generato solo se lo
> -	SD - Risolta anomalia nella procedura di Creazione Fatture da DDT, che in alcuni casi impediva la valorizzazione del DDT a causa di un errato rilevamento del superamento dell’importo previsto per la dichiarazione di intento (#TT04809/25)
> -	SD - Risolvere il problema di import web api per ordini cliente - proposta di numero riga(#TT05244/25)
> -	SD - SCM - Per i tipi documento che prevedono l’utilizzo di prezzi comprensivi di IVA, il totale viene determinato partendo dagli importi ivati. Successivamente l’imposta viene scorporata per ottenere il valore dell’imponibile (#TT02056/25)
> -	SH - Corretto bug nei prototipi che non permetteva di inserire le voci di costo in un prototipo appena creato senza prima uscire e rientrare (#TT05114/25)
> -	SH - Risolta anomalia che impediva di salvare all'interno di un profilo la rimozione di alcune colonne dalle griglie dei documenti (#TT04837/25)
> -	WM - Analisi Disponibilità: corretto errata disponibilità in griglia quando lanciata da menu contestuale (#TT04843/25)
> -	WM - Picking: Corretto errata proposta lotto in righe spunta (#TT05129/25)
> -	WMS - Conferma Picking: Corretta quantità disponibile errata del lotto in sovra evasione picking con spunta (#TT04821/25)
> -	Extra Data - stesso Extra Data è configurato anche sull’oggetto di destinazione. Ad esempio, nel flusso Ordine cliente - Picking - DDT, l’Extra Data viene trasferito al DDT solo se risulta configurato anche sull’oggetto DDT di Vendita (#TT04095/25)

### Patch 707.1-0056 - 21/11/2025

> -	SH - Disponibilità - migliorati tempi di esecuzione (#TT04568/25) 
> -	FI - risolto errore di mancata registrazione del pagamento automatico nella contabilizzazione della fattura fornitore (#TT02936/25) 
> -	FI - Calcolo provvigioni: risolto problema nella visualizzazione degli agenti nella maschera di calcolo provvigioni con tipo documento considerato per l’imponibile provvigionale su pagamento totale. **Attenzione! Questa modifica può impattare sui profili** (#TT04896/25)
> -	FI - contabilizzazione fatture di acquisto intra e creazione intra2 da acquisti, se presente si imposta la nazione di origine merce dalla nazione della riga articolo in fattura (#TT04862/25) 
> -	FI - Creazione registrazione contabile cespiti: risolto problema nella registrazione dei cespiti utilizzando la funzionalità “Suddividi cespite” (#TT04778/25) 
> -	FI - Risolto il caso relativo alla gestione del tasso di cambio diretto nei documenti e corretta l’eccezione causata da una divisione per zero (#TT04986/25) 
> -	MS - Ora nel tab sotto scorta in the Generazione commesse di produzione gli articoli archiviati non sono più considerati (#TT05135/25) 
> -	PM - corretto funzionamento profili all'interno dei SAL di progetto (#TT05045/25) 
> -	PR - Corretto il comportamento degli help di ricerca manuale degli ordini clienti e fornitori nel cashflow per errori nel filtraggio dei dati (#TT04002/25) 
> -	SH - Risoluzione errore che impediva l’importazione Web API del ‘Tipo codice lotto’ degli articoli (#TT04840/25) 
> -	SCM - Corretto, dopo il rollback, l’eliminazione dell’estensione nel documento (#TT04933/25) 
> -	SD - Associazione Tipi Listini di Vendita: premendo Nuovo si aprirà la form di inserimento di una nuova associazione. **Attenzione! Questa modifica può impattare sui profili** (#TT03101/25)    
> -	SD - Calendario spedizioni - corretto caso per cui le spedizioni relative a diversi vettori, non erano ordinate correttamente nella stessa giornata (#TT04912/25) 
> -	SD - Ottimizzazione dell'importazione WebApi - vendite (#TT04576/25)  
> -	SD - Importazione documenti area Vendita tramite webapi - gestita importazione righe con riferimento a progetto (#TT05050/25) 
> -	WM - Corretti errori in Inserimento ordini in UDC da Gestione UDC (#TT04935/25) 

### Patch 707.1-0055 - 14/11/2025

> -	FI - Corretta la mancata registrazione del pagamento automatico in fase di contabilizzazione della fattura (#TT02936/25) 
> -	PM - Risolto caso per cui la configurazione non corretta di conti analitici, mandavano in loop la fatturazione da progetto (#TT04788/25) 
> -	SD - Ordini Clienti Diagramma Evasione: Corretto diagramma nel caso ci siano delle note di accredito collegate alla fattura che è nata dal ddt che ha evaso un ordine cliente collegato ad una offerta (#TT01207/25) 
> -	SD - Ottimizzazione dell'importazione WebApi - vendite (#TT04576/25) 
> -	WM - Analisi disponibilità risolto errore profilo contenente filtro tipo documento e calcoli per colonna (#TT03363/25) 


### Patch 707.1-0054 - 07/11/2025

> -	Arm - Aggiunti i report di riciclo acquisti (Stampe CONAI) nel menu standard (#TT04523/25) 
> -	CO - elaborazione del consuntivo di progetto, si ricercano i dati delle dimensioni di tipo progetto o anche progetto abilitato (#TT04783/25) 
> -	Disponibilità: migliora tempi di esecuzione (#TT04568/25) 
> -	FI - la contabilizzazione compensi ora assegna la data competenza iva in base alle impostazioni della causale (data reg o data doc.) (#TT04422/25) 
> -	FI - Risolvere anomalia su contabilizzazione fattura di acquisto con valori negativi per l'importo in valuta conto iva (#TT04827/25) 
> -	FI - revisione contabilizzazione dei dati iva in caso di importi iva portati a zero nel riepilogo della fattura di acquisto (#TT01757/25) 
> -	MS - Corretto bug che nel caso in cui fosse lanciata la pianificazione generale con esecuzione mrp e con la form MRP aperta, per visualizzare i dati dell’elaborazione della form MRP era necessario chiuderla e riaprirla (#TT00943/25) 
> -	MS - Corretto bug in Capacità centri di lavoro inerente ad una errata visualizzazione dei tempi di attesa coda presenti nelle fasi dei cicli di lavoro (#TT04629/25) 
> -	MS - Corretto bug in fase di rilascio degli ordini pianificati di produzione che generava ordini di conto lavoro con una quantità errata nel caso in cui in distinta fosse usata una UM alternativa (#TT04708/25) 
> -	MS - In capacità centri di lavoro nel caso in cui avvenga uno spostamento di fase in una giornata in cui il centro di lavoro è già completamente occupato, viene visualizzato un messaggio di errore. Altrimenti, viene saturata la giornata del centro di lavoro senza sovra-allocarla e il residuo del tempo (della fase spostata) viene ripartito nelle successive giornate lavorative per una capacità pari alla massima di quel centro di lavoro, indipendentemente dal carico di lavoro già presente (#TT03527/25) 
> -	SCS - Nell’importazione Web API del Ricevimento merci, viene considerata la quantità inserita (#TT04163/25) 
> -	SH - Chiusura tabella Aree. **Attenzione! Questa modifica può impattare sui profili** (#T03006/24) 
> -	SH - webapi di import FSLedgerAccount, revisione gestione destinatari/destinazioni, valorizzazione campo di gestione fatture elettroniche (#TT04641/25) 
> -	WM - Migliorato ed ottimizzato il report Esplosione distinta base. Selezionando il flag Riepilogata è possibile anche visualizzare gli articoli raggruppati per codice a parità di livello (flag multi livello) oppure per tutta la distinta base (flag mono livello) (#TT04557/25) 
> -	WM - Risolto problema su registrazione di magazzino - non proponeva il costo quando si selezionava piu lotti da help lotti (#TT04898/25) 

### Patch 707.1-0053 - 30/10/2025

> -	CO - Scritture di Rettifica: abilitata la possibilità di esportare i dati della griglia. **Attenzione! Questa modifica può impattare sui profili** (#TT04136/25)
> -	FI - Comunicazione liquidazioni periodiche iva: Risolto problema in fase di creazione LIPE (#TT04659/25) 
> -	FI - contabilizzazione compensi su compenso creato da liquidazione agenti, blocco del ricalcolo enasarco (#TT04577/25) 
> -	FI, PR - abilitata la multi-selezione nei campi combo per le form Pagamenti fornitori, Creazione automatica pagamenti fornitori e Gestione appoggio pagamenti. **Attenzione! Questa modifica può impattare sui profili** (#TT03917/25) 
> -	MS - Corretto bug nella procedura MRP che, in alcuni casi, calcolava in maniera errata la data di fine degli ordini pianificati di acquisto (#TT04624/25) 
> -	SCM: Nir - correzione delle fonti dei lotti e delle quantità residue per più lotti, corretto anche il carico del magazzino per Nir (#TT04615/25)
> -	SCS - Ordine di conto lavoro, corretta anomalia che causava la ripetizione di messaggi di errore in fase di sostituzione articolo, da non fittizio a fittizio, nelle righe ordine (#TT03838/25) 
> -	SCS - Ordine di conto lavoro, corretta anomalia che causava la ripetizione di messaggi di errore in fase di sostituzione articolo, da non fittizio a fittizio, nelle righe ordine (#TT03838/25) 
> -	SD - Nella conversione da Contatto CRM ad Anagrafica cliente, vengono riportati gli Extra Data, se attivati (#TT04525/25) 
> -	SD - Revisione valorizzazione centri di costo quando la priorità è sull’anagrafica articolo e ci sono più centri (#TT04670/25) 
> -	SD - Abilitata la possibilità di filtrare sul campo Tipo documento della griglia Lista Agenti nelle form Amministrazione > Percipienti > Procedure > Calcolo provvigioni e Vendita > Agenti > Procedure > Creazione automatica Liquidazioni provvigioni. **Attenzione! Questa modifica può impattare sui profili** (#TT04343/25) 
> -	WM - Analisi disponibilità, al cambio dell’articolo nel filtro e successivo rilancio della ricerca, la griglia di dettaglio viene aggiornata in base al nuovo articolo (#TT03562/25) 
> -	WM-Aggiornamento del costo effettivo per i lotti sui movimenti di carico a magazzino, provenienti da diverse aree (vendite, acquisti, produzione, terzista) (#TT04267/25)

### Patch 707.1-0052 - 23/10/2025
  
> -	FI - completata implementazione del regime iva Art 74 DPR 633/72 Trimestrali “per natura”. Allineata stampa della liquidazione IVA periodica e calcolo (senza interessi trimestrali) nella Comunicazione trimestrale delle liquidazioni (#TT03154/25) 
> -	FI - Creazione compenso da documenti di acquisto in entrata: risolto errore in fase di creazione del compenso dovuto a una descrizione troppo lunga e rivisti i calcoli nel riepilogo dati IVA (#TT02622/25) 
> -	MES - Corretto bug, che si verificava nel caso in cui venisse rilasciato un ordine pianificato di produzione di livello inferiore senza che aver rilasciato anche l’ordine padre, se veniva creato un lotto per quell’ordine di produzione e poi veniva rilasciato l’ordine pianificato di produzione padre, non venivano agganciati i riferimenti corretti del campo SourceProductionOrder (#TT04449/25) 
> -	MS - Corretto bug in costificazione delle commesse che non calcolava correttamente il tempo macchina se il centro di lavoro aveva il tempo fisso (#TT04500/25) 
> -	MS - Corretto bug in pianificazione generale che generava in alcuni casi ordini pianificati con quantità doppia (#TT04502/25) 
> -	PM - calcolo SAL - Corretta inclusione spese anche se l’attività dichiarata ha totale tempo 0 (#TT04384/25) 
> -	PR - distinte di anticipo, revisione gestione del tipo importo ‘imponibile’. **Attenzione! Questa modifica può impattare sui profili** (#TT04280/25) 
> -	PR - stampa lista fatture anticipate/incassate, revisione del repository method per gestione filtro incassate. **Attenzione! Questa modifica può impattare sui profili** (#TT04572/25) 
> -	Propaga il codice di nomenclatura da PurchaseDeliveryNoteItem e SubcontractorItem nell'articolo della fattura di acquisto (#TT04504/25) 
> -	Revisione procedure di carico magazzino per valorizzazione centri di costo su più dimensioni (#TT04277/25) 
> -	SCS - Risolta anomalia nel calcolo del costo degli articoli durante la registrazione di un Rientro di Conto Lavoro, in presenza di valorizzazione dei materiali a costo ultimo e valorizzazione per lotto e commessa di produzione (#TT04474/25) 
> -	SD - Creazione Fattura di Vendita da Picking: In fase di salvataggio della Fattura, a seguito di modifiche, viene ora visualizzato un messaggio che segnala la presenza di fatture di acconto intestate al cliente del documento (#TT04460/25) 
> -	SD - Listini di Vendita: Aggiunto un controllo sul tipo conto in fase di creazione di listini di vendita personalizzati per permettere la creazione di listini intestati solo a conti di tipo cliente. **Attenzione! Questa modifica può impattare sui profili** (#TT04472/25) 
> -	SH -  revisione webapi di import FSLedgerAccount, revisione gestione update su collection CustomerSupplierAccountPublicAdministrations (#TT04506/25) 
> -	WM - Duplica articoli- creare la possibilità di estendere in modo personalizzato per altre proprietà da duplicare (#TT04607/25) 
> -	WM - Tracciabilità lotti: corretto controllo validità componenti in distinta base (#TT04524/25) 
> - SH - Documenti Sdi: Risolto errore che si verificava nella maschera dei Documenti di Acquisto in Entrata in presenza di una personalizzazione sull'oggetto standard (#TT04538/25)    
> - SCM - DDT di Acquisto: Corretta anomalia nell'aggiornamento del prezzo di un articolo in caso di attivazione/disattivazione del flag Prezzo per unità di misura alternativa (#TT04561/25)    

### Patch 707.1-0051 - 16/10/2025

> -	CO - Ripresa dati da produzione del controlling, i valori di progetto ripresi dai rientri del conto lavoro ora usano il prezzo netto di riga e non il lordo (#TT04478/25) 
> -	FI - Corretto calcolo interessi trimestrali iva nella comunicazione periodica delle liquidazioni IVA. Non vengono più esposti nel quarto trimestre come da istruzioni ministeriali (#TT00124/22)
> -	FI - corretto problema che non riportava I dati dei centri di costo riferiti alle commesse nelle scritture di assestamento (#TT03979/25) 
> -	FI - Creazione compenso da documenti di acquisto in entrata: Risolto problema relativo alla creazione di un nuovo contatto e al calcolo delle righe all’interno del compenso (#TT01805/25) 
> -	MES - Dichiarazioni di produzione da soluzione MES - Corretta anomalia che, alla doppia pressione del pulsante **Avanza**, creava una doppia dichiarazione di produzione (#TT04436/25) 
> -	MES - Verticalizzazione Pharma - Ordini di produzione - Corretta anomalia che non effettuava un refresh della form al cambio stato workflow di "Parzialmente associato", non visualizzando automaticamente la griglia del dettaglio dei Lotti (#TT04063/25) 
> -	MES - Verticalizzazione Pharma - Ordini di produzione - Corretta anomalia che non decrementava la "Quantità totale" di consumo del materiale principale assegnando una "Quantità totale" di consumo ai materiali alternativi (#TT04062/25) 
> -	MS - Corretto bug in costificazione delle commesse di produzione che non valorizzava correttamente il costo di setup (#TT04167/25) 
> -	QY - Controllo articoli - Risolta l'anomalia che si presentava, nella sezione dei dettagli del documento di origine, alla creazione di un profilo (#TT04463/25) 
> -	SCM - Importazione da Prezzi fornitore: corrette alcune anomalie nell'aggiornamento dei dati nell'anagrafica articoli. Aggiunta la possibilità di aggiornare i dati di articoli esistenti che non sono stati originariamente importati tramite la procedura. Per i dettagli sulla logica applicata si rimanda alla documentazione in linea (#TT04060/25)
> -	SCM - In fase di duplicazione di un ordine fornitore, il flag Prezzo manuale viene ora impostato anche nel nuovo ordine, se presente in quello originale (#TT04446/25) 
> -	SCM Nir - correzione delle sorgenti lotti e delle quantità residue (#TT04344/25)
> -	SD - Abilitata la modifica del vettore nei DDT di Vendita valorizzati ma non ancora movimentati a magazzino (#TT03807/25) 
> -	SD - Corretto calcolo della provvigione agente negli ordini cliente che veniva azzerato in caso di percentuale agente impostata manualmente nelle righe ordine e inserimento sconto finale nei riepiloghi (#TT04058/25) 
> -	SD - Creazione DDT da Picking: corretta anomalia che in alcuni casi non riportava nel DDT il Destinatario e la Destinazione dell'Ordine cliente quando veniva utilizzato il raggruppamento per destinazione (#TT04275/25)   
> -	SD - Lo scarico di magazzino valorizza i centri di costo a carico di magazzino valutando la dimensione dei centri (#TT04277/25) 
> -	SD - Modificata la logica della stampa Provvigioni maturate che ora mostra la provvigione anche se il totale fattura è zero, nel caso di storno acconti, e l’agente ha il criterio di maturazione a fattura emessa (#TT04367/25)
> -	SD - Nelle procedure di creazione di DDT, Fatture o Picking da Ordini, DDT, POS, Picking, Liste di prelievo UDC, Liste di trasferimento UDC, Spedizioni o Interventi, è stato implementato un controllo che impedisce la generazione del documento qualora il cliente risulti bloccato nel Lock Manager (#TT04207/25) 
> -	SD - Provvigioni per Range Sconto: Per il calcolo del range sconto corretto  la % di sconto per la ricerca del range corretto viene calcolata nel seguente modo: totale sconto di riga (non arrotondato) diviso per la quantita di riga e il risultato diviso per il prezzo di riga, il risultato non arrotondato è la % di sconto per la ricerca del range corretto (#TT04408/25) 
> -	SD - Revisione creazione compenso percipiente da liquidazione agenti con opzione ‘Non ricalcolare enasarco’, caso con sottoconto di fatturazione attivo (#TT04247/25) 
> -	Utilizzo del campo Creditor invece che della Ragione sociale (#TT04407/25) 
> -	WM - Corretto bug che impediva di inserire lotto economico nei parametri MRP dell’articolo nel caso in cui l’unità di misura dello stesso fosse con zero decimali (#TT04418/25) 
> -	WM - Corretto mancato aggiornamento lotto economico in parametri mrp se um senza decimali (#TT04481/25) 
> -	WM - revisione test di quadratura quantità nei movimenti dei centri di costo delle registrazioni di magazzino, valutazione per dimensione dei centri (#TT04488/25) 
> -	SH - Allineamento workflow degli acquisti di RS come quello di HR (#TT04386/25) 


### Patch 707.1-0050 - 10/10/2025

> -	CO - Valorizzazione Distinta Base - E' stato corretto il calcolo del Costo dell'articolo. Il costo considera la ripartizione del Costo di attrezzaggio sulla base della quantità indicata nel parametro Lotto (parametro richiesto all'esecuzione del report) Costo materiali + Costo lavorazioni: macchina, manodopera ed esterne + Costo attrezzaggio / Lotto (#TT04238/25) 
> -	FI - Corretto Calcolo LIPE errato in presenza di IVA indetraibile e Pro-Rata (#TT03934/25) 
> -	FI - Implementato giroconto automatico dell’iva indetraibile per pro-rata in fase di stampa definitiva e contabilizzazione della liquidazione periodica. **Attenzione! Questa modifica può impattare sui profili** (#TT04295/25) 
> -	FI - Revisione contabilizzazione fatture per valorizzazione dimensione progetti (#TT04328/25) 
> -	FI - SafTGeneralLedgerEntryFilterResults - Aggiunta l’opzione “Grouped” con valore predefinito 0. **Attenzione! Questa modifica può impattare sui profili** (#TT04178/25) 
> -	MES - Corretta anomalia nella registrazione delle dichiarazioni di produzione nel caso in cui venisse inserita una quantità scartata per un materiale (#TT04110/25) 
> -	MES - Corrette anomalie in MES sul tab operatori, dove gli operatori non attivi venivano riproposti come attivi nelle dichiarazioni successive e all’ordine di produzione che rimaneva in alcuni casi bloccato (#TT04122/25) 
> -	MS - Generazione Commesse di produzione da previsionale - Corretta anomalia (exception) generata durante la creazione della Commessa di produzione dai prototipi commesse (#TT04284/25) 
> -	MS - Implementata nelle commesse indipendenti o previsionali (in stato non esaminato o pianificato) la possibilità di modificare le date di inizio e fine previsione (#TT03335/25) 
> -	MS - Ora quando viene aggiunta una fase manualmente in un ordine pianificato o di produzione viene riportato correttamente anche il flag movimentabile della fase stessa (#TT04269/25) 
> -	PR - Corretto errore in fase di raggruppamento delle note di accredito con le fatture nelle ricevute bancarie (#TT03636/25) 
> -	QY - Taratura strumenti - Corretta l'anomalia segnalata di errata gestione del numero di decimali nei valori da rilevare e rilevati dovuta alla non presenza dell'Unità di misura dello Strumento verificato (#TT04371/25) 
> -	Risolvere problemi di chiusura IVA versione RO (#TT04377/25) 
> -	SCM - L’importazione Web API dei DDT calcola correttamente le scadenze (#TT04223/25) 
> -	SCS - Conto lavoro di fase: Corretta anomalia che aggiornava lo stato della Commessa di Produzione a seguito dell’evasione di un Ordine di Produzione con ultima fase esterna, anche in presenza di ordini di livello superiore ancora in stato esecutivo (#TT03393/25) 
> -	SD - Abilitata la possibilità di modificare la Data consegna e la Data merce pronta negli Ordini Clienti che hanno generato automaticamente il Progetto e la Commessa di Produzione. Le modifiche nel SalesOrder object form possono avere un impatto sui profili (#TT03882/25) 
> -	SD - In fase di duplicazione di DDT, Fatture o Pos, se non viene trovata un’aliquota IVA valida tra dichiarazione d’intento, anagrafica cliente o anagrafica articolo, viene proposto il codice IVA presente nel documento di origine (#TT03962/25) 
> -	SD - L'Evasione di un Ordine cliente in DDT o Fattura accompagnatoria non comporta la modifica della data e dell'ora di inizio trasporto: vengono mantenute le informazioni presenti nel documento prima dell'evasione (#TT03386/25) 
> -	SH - Documenti Sdi: Abilitato l’invio massivo dei Documenti di Vendita in uscita anche per file Sdi importati dall’esterno (#TT03619/25) 
> -	SH - webapi sull’oggetto FSLedgerAccount, revisione attribuzione codice di sottoconto del file su conti con numero massimo raggiunto (#TT04339/25) 
> -	WM - Corretto calcolo analisi disponibilità su Scarichi di Produzione e calcolo Giacenza operativa per versamenti su ultima fase (#TT04304/25) 
> -	WM - Differenze Inventariali: aggiunge articoli a 0 anche per lotti su cui ci sono altri lotti dell’articolo in lista (#TT03865/25) 
> -	WMS - Corretta anomalia nel tab articoli delle forma gestione spunta e conferma picking nella quale non veniva visualizzato il corretto numero di decimali. **Attenzione! Questa modifica può impattare sui profili** (#TT04208/25) 

### Patch 707.1-0049 - 03/10/2025

> -	CO - Ottimizzazione scritture di integrazione (#TT03929/25) 
> -	FI - Nuove opzioni per la dichiarazione fiscale Ro 394. **Attenzione! Questa modifica può impattare sui profili** (#TT04183/25) 
> -	FI - La modifica della categoria cespite ora cambia il sottoconto patrimoniale in testata cespite (#TT03931/25) 
> -	FI - Revisione test di quadratura in contabilizzazione fatture con omaggi (#TT03708/25) 
> -	FI - Stampa Analisi Centri di Costo: Revisione logica proposta totali (#TT03996/25) 
> -	MS - Fase soggetta a controllo qualità in  un Ciclo di produzione -  Tipo piano di controllo inseribile anche se la fase è stata resa soggetta a Controllo qualità senza confermare i valori (cambio riga) (#TT04190/25) 
> -	Risolto bug esportazioni multiple (#TT03916/25)
> -	SCM - Verticalizzazione Pharma - Edizioni - Ora è possibile modificare le informazioni di: Acquistabile, Data inizio, Data fine e Osservazioni, prima non editabili. 
> -	SD - Abilitato l’inserimento degli articoli nei documenti tramite selezione dall’help, tab Documenti (#TT02792/25) 
> -	SD - Risoluzione dell’errore che duplicava gli sconti finali derivanti dal tipo pagamento, in tutte le procedure di evasione (#TT03745/25) 
> -	SD - Elimina le fatture con più di 2100 articoli (#TT04134/25) 
> -	SH - Gestione documentale: Corretta la scansione in formato PDF (#TT03705/25)  
> -	WM - Analisi Disponibilità: ottimizzazione delle prestazioni, corretta lettura della disponibilità e della quantità non disponibile, corretta lettura degli scarichi registrati e non, corretta lettura dei sovraconsumi di produzione. Corretta lettura difforme dei dati in base alle condizioni di filtro dell’articolo (#TT04181/25, #TT04123/25, #TT04175/25) 
> -	WM - Piani di carico - Migliorato inserimento ordine cliente in piano di carico (#TT03326/25, #TT02960/25) 
> -	WM - Tipologia prelievo FIFO dei lotti ora non considera le ubicazioni bloccate (#TT03598/24) 
> -	WMS - Gestione spunta: spunte multiple eseguite con registrazioni di scarico distinte (#TT04029/25) 

### Patch 707.1-0048 - 25/09/2025

> -	CRM - In conversione contatto CRM in contatto ERP, confermando la conversione vengono portati anche i riferimenti ai documenti allegati al contatto CRM nel contatto ERP (#TT03641/25) 
> -	FI - Dichiarazioni 300 e 394 per la Romania - codici IVA 11 e 21 (#TT04041/25) 
> -	FI - Liquidazione iva periodica, aggiunto collegamento alle anagrafiche per impostare la società che presenta la comunicazione per conto di un altro contribuente. **Attenzione! Questa modifica può impattare sui profili** (#TT04050/25) 
> -	FI - Proposta dipartimento PostingCostCenter quando non arriva sulla struttura (#TT04126/25) 
> -	FI/SD - Corretto problema di visibilità nel campo Conto Sottoconto Descrizione, Form Interessate: Tesoreria > Lock Manager > tab Blocco Clienti e Vendite > Ordine Cliente > Dettaglio righe > Tab Agenti. **Attenzione! Questa modifica può impattare sui profili** (#TT03290/25) 
> -	MES - Corretta anomalia nella dichiarazioni di produzione che non inseriva correttamente il valore nella registrazione di magazzino nel caso in cui nel centro di costo fosse specificata una unità di misura (#TT03519/25) 
> -	PM - Procedura di generazione fattura di vendita da progetto, gestito caso in cui non compariva messaggio di blocco nel caso di cliente bloccato nel Lock Manager (#TT03721/25) 
> -	PM - Risolto caso per cui generando fattura da interventi tramite procedura di valorizzazione, in caso di ritenuta d'acconto veniva riportata solo come riferimento e non calcolata nei totali (#TT03799/25) 
> -	SCM - Richieste di Acquisto: Corretto errore nella visualizzazione dei risultati delle tiles (#TT04139/25) 
> -	SCS - Distinta base, intercettato caso in cui, la quantità padre di un componente risulta pari a zero, con conseguente anomalia in fase di Esplosione livello da struttura distinta nell’ordine di conto lavoro (#TT03891/25) 
> -	SD - Corretta anomalia che in alcuni casi non liberava la quantità residua del lotto dopo l’evasione forzata di un Ordine cliente in DDT di Vendita (#TT03588/25) 
> -	SD - Creazione Fatture da DDT: corretti errori nella valorizzazione dei DDT di trasferimento merce con articoli gestiti a lotti e dei DDT contenenti articoli con lo stesso codice lotto riportato su più righe (#TT03901/25, #TT04043/25) 
> -	SD - Gestione Acconti: Corretto l’aggiornamento del residuo acconto in caso di storno parziale. Abilitata la chiusura forzata dell’acconto tramite l’attivazione del flag Forzatamente evaso anche su fatture contabilizzate o con documento Sdi generato (#TT03759/25) 
> -	SD - Nel caso in cui il parametro ‘Codice operatore obbligatorio’ sia attivo in fattura, la procedura ‘Creazione da DDT’ riporta l’operatore inserito nel DDT nel caso di evasione 1-1, mentre nel caso di evasione n-1 la creazione non avviene (#TT04107/25) 
> -	SD - Risolta anomalia nella duplicazione di DDT e Fatture di Vendita che applicava l’aliquota IVA del cliente anche alle righe di tipo Note (#TT04147/25) 
> -	SH - fast start, valorizzazione della tabella di dettaglio delle nature transazioni intrastat (#TT03930/25) 
> -	SH - Webapi di import FSLedgerAccount, revisione gestione banche d’appoggio e dati fido (#TT04082/25) 
> -	WM - Anagrafica articolo, correzione della coerenza dei dati nel tab Approvvigionamento (#TT03614/25) 
> -	WM - Anagrafica lotti: Aggiunti i campi “Quantità impegnata”, che consente di visualizzare i documenti e le quantità con cui il lotto risulta impegnato, e “Chiuso forzatamente”, che indica l’evasione forzata della riga con conseguente liberazione dell’impegno del lotto (#TT03787/25) 
> -	WM - Corretto mancato filtro su componenti scaduti in inserimento massivo componenti distinta base (#TT04070/25) 
> -	WM - Nascosti dati sensibili (costi) nell’expander dell’articolo (#TT02167/25) 
> -	WM - Piani di carico - Risolta anomalia in inserimento ordine cliente in piano di carico (#TT02960/25) 
> -	WM - Corretto calcolo giacenza in griglia anagrafica lotti (#TT04045/25) 

### Patch 707.1-0047 - 19/09/2025

> - CO - Corretta anomalia nella procedura di calcolo costo nel caso di listini con prezzi con UM diversa da quella principale dell’articolo (#TT03766/25) 
> - CO - Revisione ‘Ripresa ammortamento cespiti’ nelle chiusure infrannuali, ottimizzazione (si consiglia di eseguire la procedura con l’opzione ‘singola registrazione’ attiva) (#TT03929/25) 
> - Corretto tracciato per importazione excel cespiti che non riportava correttamente all’interno della scheda il dettaglio dell’ammortamento pregresso (#TT02237/25)
> - CRM - L’Agente principale viene riportato in testata Offerta anche se il Contatto CRM non ha un’anagrafica contabile associata (#TT02925/25) 
> - FI - Causali automatiche, revisione gestione Sottoconti automatici (#TT03869/25) 
> - FI - Corretto comportamento del filtro Categoria amministrativa nelle form generazione solleciti e generazione automatica solleciti (#TT03618/25) 
> - FI - Dichiarazioni 300 e 394 per la Romania - codici IVA 11 e 21 (#TT04041/25) 
> - Fi - Nella stampa di controllo delle dichiarazioni di intento, revisione calcoli per conteggio delle spese finali in esenzione nei documenti (#TT03765/24) 
> - FI - Stampa Liquidazioni Agenti - vuota (#TT03928/25) 
> - MES - Corretta anomalia relativa al ricalcolo dei materiali consumati nelle dichiarazioni di produzione (#TT03888/25) 
> - MES - Corretto bug che al refresh della form principale del MES cancellava il lotto di produzione nel tab lotti e serial number (#TT03739/25) 
> - "Numero ordine di produzione - numero lotto" e nel caso di una dichiarazione di produzione viene visualizzato: "numero ordine di produzione - numero lotto - numero dichiarazione di produzione" (#TT04069/25) 
> - PM - Risolto caso per cui generando fattura da progetti tramite procedura, in caso di ritenuta d'acconto veniva riportata solo come riferimento e non calcolata nei totali (#TT03799/25) 
> - Risolto bug esportazioni multiple da WorkFlow (#TT03916/25) 
> - Risolto problema di autenticazione per server di posta moderni  come GMail 
> - SD - Fatture di vendita: Per le fatture di tipo differito, l’attivazione del flag Stampata a seguito della stampa del documento non richiama più la procedura di scarico automatico (#TT03689/25) 
> - SD - I campi CIG e CUP inseriti nella testata dell’Ordine Cliente vengono riportati automaticamente anche nel Progetto generato dall’ordine. Inoltre, durante l’evasione di un progetto in Ordine Cliente, i valori di CIG e CUP presenti nella testata del progetto vengono trasferiti anche sulle righe articolo dell’ordine (#TT03627/25) 
> - SD - I DDT valorizzati nella stessa fattura possono essere scaricati anche separatamente. Le fatture generate da DDT sono scaricabili solo se di tipo immediato e con flag Scollega DDT, altrimenti lo scarico va effettuato direttamente dai DDT. Per le fatture immediate, quando tutti i DDT risultano scaricati, l’attivazione del flag Stampata in fattura imposta automaticamente anche il flag Scaricata (#TT03152/25) 
> - SD - Nell’importazione Web API dei documenti di vendita, l’agente inserito aggiorna l’eventuale agente proposto da anagrafica (#TT02486/25) 
> - SH - Fast start, valorizzazione della tabella di dettaglio delle nature transazioni intrastat (#TT03930/25) 
> - SH - Revisione webapi di import dell’oggetto FSLedgerAccount per gestione anagrafica agenti (#TT03911/25) 
> - WM - Corretta anomalia che nel caso in cui la form Visualizzazione giacenze avesse un profilo, quando con il tasto dx su un codice articolo veniva aperta, questa non aveva l’articolo filtrato (#TT03803/25) 
> - WM - Corretto bug nella procedura di chiusura di magazzino nel caso di gestione con UDC. Corretto bug nella procedura “Aggiungi / sposta articoli” presente in gestione UDC (#TT03596/25) 
> - WM - Corretto filtro magazzino nella chiamata API GetItemsAvailability  (#TT03867/25) 
> - WM - In analisi disponibilità migliorata la leggibilità del campo numero documento, dove nel caso in cui si tratti di un ordini di produzione viene visualizzato:  
> - WM - In conferma picking di articoli gestiti a lotti aggiornata quantità di riga anche alla prima sovraevasione (#TT04004/25)
> - WM - Ottimizzata e migliorata la visualizzazione in analisi disponibilità degli ordini di produzione e delle relative dichiarazioni di produzione (#TT03754/25 - #TT01102/25 - #TT04027/25) 
> - WM - Ottimizzato e velocizzato il caricamento dei picking nella form di filtro picking (#TT03764/25) 
> - WM - Rinominate le labels relative alla giacenza in analisi disponibilità, da: “Giacenza, Giacenza Disponibile, Giacenza Non Disponibile” a “Giacenza Operativa, Giacenza Operativa Disponibile, Giacenza Operativa Non Disponibile” (#TT04072/25) 
> - WMS - In conferma picking e Gestione spunta, nel caso in cui un articolo venga sovraevaso la quantità presente nel tab articoli non viene più visualizzata negativa ma viene visualizzata pari a zero (#TT03734/25)

### Patch 707.1-0046 - 11/09/2025

> - BI - Correzione della chiamata all’algoritmo da query basata su SWITCHBOARD (#TT03876/25) 
> - CO - Modificato algoritmo di creazione della chiusura da private a virtual (#TT03923/25) 
> - FI - Revisione gestione arrotondamenti sui movimenti dei centri di costo in contabilizzazione fattture di acquisto in valuta, revisione gestione natura articolo, sconti al lordo (#TT03742/25, #TT03840/25, #TT03845/25) 
> - FI - Risolto errore nella procedura di Creazione partita d’anticipo (#TT03779/25) 
> - MES - Ottimizzato la funzione “Inserisci nuove fasi” presente nel tab produzione del MES come dettagliato nella guida in linea (#TT03504/25) 
> - SCM - Corretta la proposta dei prezzi negli Ordini di Conto Lavoro rilasciati dalla Produzione, nei casi in cui il listino preveda prezzi diversi per fase di lavorazione (#TT03418/25) 
> - SCM - Corretto errore nella generazione della Stampa Scadenziario Ordini fornitori (#TT03881/25) 
> - SCM - Fatture di Acquisto: abilitato l’inserimento di Extra data nelle fatture già contabilizzate (#TT03564/25) 
> - SCM - Il numero de lotto è stato modificato dopo aver inserito manualmente il valore nella bolla di consegna TT03872/25. 
> - SD - La duplicazione documenti di acquisto/vendita ora riporta la dimensione del movimento di analitica (#TT03802/25) 
> - SD - Ordini Clienti: abilitata la possibilità di salvare un profilo impostando un filtro sulla data di creazione dell’ordine. **Attenzione! Questa modifica può impattare sui profili** (#TT03107/25) 
> - SD, SCM - Corretta la valorizzazione dei DDT di Acquisto e Vendita in presenza di parametri di raggruppamento differenti nell’anagrafica contatto (#TT03013/25) 
> - SD, SCM - Ottimizzata la gestione della numerazione nelle importazioni tramite web api (#TT03793/25) 
> - WM - Corretto bug nell’import webapi degli articoli di magazzino nel caso in cui venisse importato anche il barcode della variante (#TT03765/25) 
> - WM - Modificata la stampa della valorizzazione dell’inventario per la Romania (#TT03782/25) 
> - WM - Ora, i valori nella colonna "Stato Documento" della griglia di dettaglio dell'analisi analisi disponibilità vengono visualizzati correttamente (#TT02367/25) 
> - WM - Prototipi: Nel calcolo del costo dei componenti vengono ora considerati anche eventuali prezzi per quantità definiti nel listino del fornitore preferenziale. Per i dettagli fare riferimento alla documentazione (#TT03843/24) 

### Patch 707.1-0045 - 04/09/2025

> - FI - Contabilizzazione fatture di vendita per autofatture servizi esteri, revisione gestione “conto partner” nella causale automatica di giro (#TT03556/25) 
> - FI - Revisione allineamento dati analitica/partite al cambiamento del progetto in testata registrazione contabile (#TT02577/24) 
> - FI - Revisione creazione registrazioni contabili da file Sdi (#TT03573/25) 
> - FI - Tab analitica nelle registrazioni contabili, corretto caso in cui l'associazione al progetto salvava il riferimento solo alla testata e non alle righe progetto (#TT03591/25) 
> - MES - Il costo unitario indicato nella fase del ciclo viene considerato come prioritario (rispetto a tutti gli altri valori) nella valorizzazione del movimento di magazzino creato dalla registrazione della dichiarazione di produzione (#TT03502/25) 
> - MES - Ora con la procedura di rilascio degli ordini di produzione vengono movimentati solo gli articoli che hanno come tipo prelievo Automatico nei parametri MRP (#TT03691/25) 
> - MS - Corretta la creazione degli Ordini di Conto Lavoro da Pianificazione o Produzione in presenza del flag “Nessun materiale in Consegna” nei parametri di Conto Lavoro (#TT03679/25) 
> - MS - In fase di pianificazione generale, il tipo di approvvigionamento indicato in commessa ha la priorità sul tipo di approvvigionamento indicato nei parametri MRP dell’articolo (#TT03417/25) 
> - MS - Nel tab sotto scorta della generazione commesse di produzione ora vengono visualizzati e considerati anche i lotti economici e i multipli degli articoli di acquisto e conto lavoro (#TT02835/25 - #TT03073/25) 
> - MS - Ora trascinando dall’object navigator i seguenti campi: Lead time, Lead time fisso e Capacità produttiva verranno visualizzati con due decimali di default, mentre il campo Lotto economico di produzione verrà visualizzato con il numero di decimali indicato nella relativa unità di misura (#TT03668/25) 
> - PR - Creazione manuale movimenti ordini clienti/fornitori nel cash flow, ottimizzazione procedura. Quando le righe da inserire sono più di 100, Fluentis segnala che è necessario salvare direttamente il cash flow. **Attenzione! Questa modifica può impattare sui profili** (#TT01803/24) 
> - SCM - Creazione automatica Ordini da Ordini clienti: se nei parametri della procedura è attivo il flag "Esplosione livello da struttura distinta" l’ordine di acquisto generato conterrà il primo livello della distinta base dell’articolo presente nell’ordine cliente. Le quantità dei componenti saranno calcolate sulla base della quantità confermata in fase di generazione del prototipo, applicando i coefficienti di impiego indicati nella distinta base (#TT02802/25) 
> - SD - Creazione Fatture da DDT: Nei casi in cui la fattura non può essere generata, il DDT non viene più inserito tra gli Oggetti bloccati (#TT03343/25) 
> - SD - Duplica e manutenzione listini di vendita: se attivo, il flag “Movimento” indica che la riga listino è stata utilizzata per la ripresa del prezzo in un DDT di Vendita (#TT03291/25) 
> - SD - Introdotta la possibilità di cancellare un articolo da un ordine cliente anche quando risulta associato a una Commessa di produzione in stato Non esaminata (#TT03006/25) 
> - SD - Ordini e Offerte di vendita: Introdotta la possibilità di salvare un profilo includendo informazioni relative a Lingua e Nazione nella griglia (#TT02870/25) 
> - SD - Stampa DDT - Aggiunto riferimento ordine cliente nella stampa (#TT03639/25) 
> - WM - Corretto bug nelle registrazioni di magazzino che non visualizzava correttamente le cifre decimali inseriti nell’unità di misura alternativa (#TT03617/25) 
> - WM - Corretto bugs nella procedura  di modifica massiva articoli, che non aggiornava correttamente gli extra data presenti nell’articolo (#TT03141/25) 
> - WM - Implementato nell’import webapi dei seguenti documenti: Picking, DDT e fattura di vendita, l’aggiornamento dello stato del documento di evasione (#TT01153/25) 
> - WM - Ottimizzata la creazione del picking dal piano di carico. Ora i lotti e serial number vengono riportati con la logica indicata nella documentazione relativa ai piani di carico (#TT03063/25) 
> - WMS - Corretto bug nel widget delle ubicazioni che non filtrava solo le ubicazioni attive (#TT03652/25) 

### Patch 707.1-0044 - 08/08/2025

> - Bizlink - Importazione da DocFinance, se la partita da chiudere è legata ad un compenso professionista con partite gestite al netto ora Fluentis aggiunge automaticamente la registrazione che valorizza il debito della ritenuta (#TT03211/25) 
> - PM - Corretto caso di calcolo SAL con documenti parzialmente evasi nelle vendite (#TT03389/25) 
> - SCS - Conto Lavoro di fase: La creazione di un Rientro aggiorna lo stato dell’Ordine di Produzione e della Commessa solo quando il rientro è riferito all’ultima fase produttiva e movimentabile dell’ordine (#TT03393/25) 
> - SD - Aggiunto BatchRegisterSetter per FSSalesOrderItemBatchMovement(#TT03486/25) 
> - SD - Creazione Fatture da DDT: Corretto l’aggiornamento dello stato del DDT in fase di ripristino valorizzazione, che non veniva aggiornato correttamente in presenza di righe di tipo Note (#TT03493/25) 
> - SD - Stampa Fattura di Vendita: Risolta anteprima di stampa che esce vuota se non è già attivo il flag stampata (#TT03536/25, #TT03531/25) 
> - WM - In Analisi disponibilità non viene tracciata tutta la parte di semilavorato di produzione interna e di conto lavoro di fase (esterna); quindi la giacenza presente in analisi disponibilità potrebbe differire dalla giacenza presente in visualizzazione giacenze, la quale considera anche tutti i movimenti dei semilavorati delle fasi intermedie. Per fare in modo che coincidano, è necessario utilizzare un magazzino WIP per la produzione interna e un magazzino di conto lavoro WIP per quella esterna.  Migliorata anche la velocità della procedura (#TT03565/25 - #TT03566/25 - #TT03571/25)   
> - WMS - Aggiunto il pulsante Chiudi nei pop up di ricerca presenti nel WMS (#TT03526/25) 
> - WMS - Corretto bug in fase di creazione DDT da Ricevimento merci che non aggiornava correttamente la quantità residua visualizzata (#TT03545/25) 


### Patch 707.1-0043 - 01/08/2025

> - CO - Corretto bug che non permetteva il rollback delle scritture di rettifica e integrazione nella chiusura conti infrannuale (#TT03342/25) 
> - CO - Nel modulo Chiusure infrannuali, per la procedura Valorizzazione area acquisti e vendite sono stati rivisti i test effettuati all’esecuzione del rollback (#TT04436/24) 
> - CO - Revisione esecuzione procedura (#TT03054/25) 
> - CRM - In fase di conversione contatto crm in anagrafica erp, viene notificato un avviso in caso di anagrafica già esistente con la stessa partita iva (#TT03299/25) 
> - FI - Contabilizzazione fatture di vendita, revisione per omaggi senza rivalsa iva nelle note di credito (#TT03298/25) 
> - FI - Creazione registrazioni contabili da file Sdi di acquisto, ottimizzazione caricamento dati (#TT03272/25) 
> - FI - Revisione contabilizzazione enasarco per chiusura partita nei compensi con partite gestite al lordo (#TT03400/25) 
> - FI - Stampa registri iva: revisione del riporto dei totali in caso di stampa del registro IVA con il flag Riepilogativo attivo (#TT03414/25) 
> - MES - Corretto bug in lista prelievo materiali che non calcolava correttamente la quantità residua se venivano fatti due o più evasioni parziali di seguito (#TT03368/25) 
> - MES - Nel widget Macchina del tab produzione del MES, non vengono  più visualizzate le macchine non attive (#TT03456/25) 
> - MES - Nella stampa Etichette, presente nel tab etichette del MES, ora è possibile disporre del campo MESSI_User (#TT03356/25) 
> - MS - Corretto bug in pianificazione generale che si verificava nel caso in cui venissero pianificate contemporaneamente più commesse in stato esecutivo (#TT03451/25) 
> - SCM - Procedura di creazione automatica ordini, tab Scelta fornitore: corretto un malfunzionamento nel trascinamento degli articoli tra fornitori (#TT03358/25) 
> - SCS - Ordini di Conto Lavoro: Corretto errore nel calcolo delle quantità dei Materiali da impiegare, nel caso di proposta dei materiali mediante esplosione livello da distinta base contenente componenti fittizi (#TT02947/25) 
> - SD - Blazor correzione sul comportamento dell combobox sdi (#TT03375/25) 
> - SD - Calendario spedizioni - nel caso di assenza vettore-autista senza causale valida assegnata, verranno mostrati i dati principali su sfondo bianco (#TT03357/25) 
> - SD - Correzione del problema di conversione da Offerta di Vendita a Ordine di Vendita già collegato (#TT02871/25) 
> - SD - Gli sconti finali inseriti nel riepilogo dei documenti non vengono applicati alla riga spesa relativa alla Gestione Conai (#TT03284/25) 
> - SD - Il pulsante “Nuovo” rimane attivo dopo il salvataggio e lo scarico del DDT di consegna (#TT01515/25) 
> - SD - In fase di duplicazione di un documento di vendita con Dichiarazione di intento viene verificata la presenza di una dichiarazione attiva; in assenza, l’aliquota IVA degli articoli viene ripresa dall’anagrafica del cliente o dell’articolo (#TT03382/25) 
> - SD - La data trasporto del DDT viene valorizzata con data e ora di creazione, non ereditata dall’ordine cliente (#TT02030/25) 
> - SD - Stampa liquidazioni provvigioni e Stampa provvigioni maturate: risolto problema che si verificava in caso di inserimento di un agente con ‘pagamento totale’ come tipo documento considerato nel calcolo provvigionale. **Attenzione! Questa modifica può impattare sui profili** (#TT03352/25) 
> - SH - Risolta anomalia che in alcuni casi impediva l’attivazione del pulsante Salva a seguito di una modifica del Volume nell’anagrafica articolo (#TT03371/25) 
> - WM - Corretta la liberazione dei lotti nel picking tramite spunta, che in alcuni casi particolare non liberava correttamente il lotto prenotato (#TT03439/25) 
> - WM - Corretto bug in fase di inserimento di un nuovo magazzino nella versione web (#TT03438/25) 
> - WM - Corretto bug in fase di inserimento di una nuova causale di magazzino nella versione web (#TT03440/25) 
> - WM - Corretto bug in Valorizzazione magazzino nel caso in cui venisse fatta la rollback senza chiusure presenti (#TT03409/25) 
> - WM - Il contenuto del tab Amministrazione viene copiato durante l'utilizzo della funzione Duplica articoli (#TT03181/25) 
> - WM - In Analisi disponibilità non viene tracciata tutta la parte di semilavorato di produzione interna e di conto lavoro di fase (esterna); quindi la giacenza presente in analisi disponibilità potrebbe differire dalla giacenza presente in visualizzazione giacenze, la quale considera anche tutti i movimenti dei semilavorati delle fasi intermedie. Per fare in modo che coincidano, è necessario utilizzare un magazzino WIP per la produzione interna e un magazzino di conto lavoro WIP per quella esterna (#TT03347/25) 
> - WM - Nel filtro dell’anagrafica articolo premendo il tasto +, ora vengono visualizzate correttamente i valori dei campi seconda descrizione e note (#TT03428/25) 
> - WM - Registrazioni di magazzino della versione WEB: Corretto bug che non visualizzata correttamente i dati della riga articolo fino alla su a conferma nel caso in cui fosse utilizzato un certo tema (#TT03424/25) 


### Patch 707.1-0042 - 25/07/2025

> - FI - Anagrafiche contatti: Risolto problema nella versione web relativo alla ricerca delle anagrafiche. **Attenzione! Questa modifica può impattare sui profili** (#TT03225/25) 
> - FI - Completamento webapi FSMaturityOnDate (#TT03068/25) 
> - FI - La generazione solleciti avvisa se mancano i parametri di default di generazione automatica solleciti (#TT02737/25) 
> - FI - Stampe intrastat, revisione valorizzazione campo numero trimestre (#TT00095/25) 
> - MES - Aggiunto il tab note (relativo alla note della singola dichiarazione) presente nel MES anche nelle dichiarazioni standard di Fluentis (#TT03295/25) 
> - MES - Corretto bug nelle dichiarazioni di produzione che non aggiornava correttamente la data fine effettiva dell’ordine di produzione quando veniva effettuata la dichiarazione di chiusura (#TT03071/25) 
> - MES - Corretto bug nelle dichiarazioni di produzione che non inseriva correttamente il costo per gli articoli alternativi prodotti (#TT03238/25) 
> - PM - Interventi - servizi , gestite alcune casistiche di assegnazione prezzo da progetto. Se la riga di progetto ha un'unità di misura che non è "tempo" oppure se la riga di progetto è di tipo note, il prezzo e la UM non verranno proposti da progetto; il prezzo quindi verrà con le priorità già esistenti - listino ed articolo (#TT03256/25) 
> - PR - Corretto errore nel calcolo del cashflow relativamente al flusso delle richiesta di acquisto (#TT03145/25)
> - PR - La contabilizzazione pagamenti fornitori verifica se la riga è già stata contabilizzata (#TT03216/25) 
> - SCM - Corretto errore che impediva la Registrazione dei DDT di Acquisto a magazzino, nel caso di utilizzo di una causale di scarico con contropartita e di articoli gestiti a lotti con quantità superiore a uno (#TT03305/25) 
> - SCM - Dettaglio Righe Ordini - Aprendo l'ordine dalla procedura di Dettaglio Righe Ordine viene proposto il profilo come all'apertura dell'ordine dalla form di Ricerca Ordini Fornitori (#TT03252/25) 
> - SCM - Ricevimento merci: Corretto il mancato salvataggio del valore di un Extra data associato all’articolo (#TT03265/25) 
> - SCM - Risolto errore che non calcolava correttamente il valore della percentuale nella stampa Fatturato acquisti (#TT02798/25, #TT05463/24) 
> - SCS - Listini di Conto lavoro con prezzi per fase: Corretta la ripresa dei prezzi negli Ordini di Conto lavoro generati da Ordini di Produzione con fase esterna (#TT03313/25) 
> - SD - Calendario spedizioni - gestito caso di assenza vettore-autista senza causale valida assegnata (#TT03357/25) 
> - SD - Generazione progetto in automatico da ordine, se i contatti di destinatario e destinazione sono impostati nell'ordine verranno riportati anche nel progetto (#TT03281/25) 
> - SD - Risolto errore che impediva la valorizzazione di un DDT di Vendita in presenza di articoli gestiti a lotti, nel caso in cui fossero presenti più righe con lo stesso codice lotto (#TT03286/25) 
> - SH - Datasource - caricamento della proprietà di estensione se è presente una personalizzazione per l’oggetto business (#TT03250/25)  
> - SH - Introdotta la possibilità di salvare la riga filtro all'interno dei profili (#TT02942/25) 
> - WM - Aggiunta la colonna ubicazione nella griglia lotti e serial number del picking. Inoltre, corretto bug in gestione spunta nel caso in cui venisse spuntato un lotto, già presente nel tab lotti e serial number, ma con un'altra ubicazione. **Attenzione! Questa modifica può impattare sui profili** (#TT03288/25) 
> - WM - Corretto bug nell’help articoli movimentati delle liste inventariali che non visualizzava correttamente gli articoli nel caso in cui le date di inizio e fine ricerca fossero uguali (#TT03340/25) 
> - WM - Corretto bug nelle spedizioni che non permetteva di rimuovere il mezzo inserito in precedenza (#TT03324/25) 
> - WM - In fase di creazione DDT e Fattura da picking, è stato aggiunto un nuovo flag: Utilizza magazzino e causale da tipo DDT / Fattura. Questo fa si che la procedura utilizzerà per le righe del ddt/fattura magazzino e causale presi da quelli indicati nel tipo DDT/Fattura (#TT03254/25)  
> - Allineamento tecnico script editor “rimosso OnSelectedCloudServerChanged” 

### Patch 707.1-0041 - 17/07/2025

> - CO - La ripresa dei dati da produzione (ripresa ore di progetto / ripresa movimenti fisici) applicano le logiche di duplicazione impostate nel “Flusso movimenti fisici” ai movimenti per progetto (#TT02025/25) 
> - CO - Fix problema CO SalesForecast ModelDocumentFilter (#TT03248/25) 
> - FI - Visualizzazione delle partite percipienti in ricerca partite e stampe partitari (#TT03050/25) 
> - FI/SD - La creazione della partita d’anticipo da ordine, se è attiva la gestione contabile delle provvigioni, consente (#Tramite un flag disattivabile) di creare i dati delle commissioni per la quota parte della partita creata, in modo da registrarne la chiusura al momento dell’incasso. La procedura di creare fattura d’anticipo, se è prevista la gestione delle provvigioni per le righe acconto e storno acconto, riporta tale valore in fattura (#TT03010/25) 
> - MS - Corretto bug in pianificazione generale nel caso in cui venissero ripianificate commesse in stato evaso o lanciato (#TT03166/25) 
> - MS - Costificazione commesse: Considerazione del Costo di Fase manuale. Per il calcolo del costo di lavorazione di una fase preventivo, ora il la priorità maggiore viene data al valore indicato nel campo Costo unitario presente nel ciclo di lavoro (#TT01782/25) 
> - PM - Generazione intervento da attività, se nelle attività sono presenti delle spese sostenute queste vengono riportate anche nell’intervento (#TT00461/25) 
> - PR - Nella distinta di presentazione effetti, l’help effetti ora presenta i filtri di ricerca per Cig/Cup. **Attenzione! Questa modifica può impattare sui profili** (#TT03078/25) 
> - SCM - Richieste di Acquisto: corretta la proposta del costo zero/ultimo in assenza di listini (#TT03169/25) 
> - SCM - Risolta un'anomalia che, in caso di ordine evaso in DDT successivamente valorizzato, non aggiornava correttamente lo stato di evasione delle righe articolo dell'ordine a seguito di una modifica delle quantità in fattura (#TT03193/25) 
> - SCM, SCS - Gli sconti inseriti nelle Fatture di Acquisto generate da un Rientro di Conto lavoro vengono riportati nel Rientro e nella relativa registrazione di magazzino, anche quando il prezzo degli articoli non viene modificato (#TT02900/25) 
> - SCS - Nell’Anagrafica Lotti viene ora riportato correttamente il numero del Rientro di Conto Lavoro utilizzato per lo scarico del materiale (#TT03187/25) 
> - SD - Nella stampa “Provvigioni maturate” e nella procedura di “Creazione automatica liquidazione provvigioni” è stato aggiunto un nuovo flag di conteggio dei pagamenti in registrazioni provvisorie. **Attenzione! Questa modifica può impattare sui profili** (#TT03196/25) 
> - SD - Offerte di Vendita: Aggiunta una barra di scorrimento verticale nel tab Dati articolo per facilitare visualizzazione dei dati nelle offerte contenenti un numero elevato di righe articolo. **Attenzione! Questa modifica può impattare sui profili** (#TT03170/25) 
> - WM - Corretto bug nella procedura di valorizzazione di magazzino nel caso in cui fossero presenti delle unità di carico (#TT03094/25) 
> - WMS - In conferma picking e gestione spunta, se nel tab lotti e serial number del picking sono presenti dei lotti prenotati, quando vado a confermare la spunta selezionando uno di quei lotti viene proposta la quantità residua per quel lotto, altrimenti se il lotto inserito non è tra quelli prenotati viene proposta la quantità residua totale della riga articolo (#TT03104/25) 


### Patch 707.1-0040 - 11/07/2025

> - PR - Risolto problema in fase di elaborazione del cashflow a causa della mancanza del codice DocFinance nella tabella Anagrafiche in corrispondenza della società in uso (#TT02965/25)
> - SD - Fix problema SalesOrder widget (#TT01258/21) 
> - WMS - Corretto bug in gestione spunta e conferma picking che non riportava correttamente i lotti spuntati nel tab lotti e serial number (#TT03052/25) 
> - MS - In sequenza fasi implementata la possibilità di filtrare con stringhe concatenate e separate dal simbolo "%" (#TT02901/25) 
> - PM - Progetti - tab fatturazione, nel campo Valore reso possibile inserimento di più decimali (#TT02937/25) 
> - PM - Generazione interventi da attività, corretto caso per cui la quantità del servizio era arrotondata nel caso di attività con ora fine 00.00 (#TT02732/25) 
> - WMS - Corretto bug in gestione spunta e conferma picking nel caso in cui ci fossero dei lotti indicati nel tab lotti e serial number della riga articolo e ne venissero spuntati degli altri (#TT03082/25) 
> - WMS - Implementata nella form ricevimento merci la possibilità di leggere barcode tokenizer composti da articolo + lotto e barcode codificati con la quantità (#TT02603/25) 
> - MS - Corretto bug in costificazione della commessa sul costo dei materiali (#TT02704/25) 
> - SCM - Corretta anomalia che disabilitava alcuni campi della sezione “Annotazioni Fornitore” durante la creazione di una nuova fattura dall’interno di una fattura esistente (#TT03033/25) 
> - ARM - Importazione interventi tramite webapi - risolto caso per cui non importava i servizi in presenza di materiali (#TT02431/25) 
> - SCM - Risolto errore che, in presenza di articoli con la Gestione Conai, non aggiornava correttamente lo stato dei DDT di Acquisto a seguito della valorizzazione del documento (#TT03072/25) 
> - SD - spedizioni - gestiti destinatari/destinazioni impostati come default in anagrafica cliente. **Attenzione! Questa modifica può impattare sui profili** (#TT00524/25) 
> - SCM - Corretto il ricalcolo della quantità residua dell’ordine evaso in una Fattura di Acquisto caricata a magazzino, che risultava errata dopo il ripristino della registrazione (#TT03020/25) 
> - PR - Creazione file Sepa, modificata gestione caratteri speciali ‘-‘ (#TT02214/25) 
> - FI - Revisione del rollback della contabilizzazione compensi o la modifica della data/numero documento definitivo nel compenso, quando questi sono stato esportati nel cash flow (#TT02868/25) 
> - MS - Corretto bug in costificazione della commessa di produzione inerente al valore dell'articolo in conto lavoro nel caso venisse usata un unità di misura alternativa (#TT02907/25) 
> - SD - Nella maschera di Ricerca degli Ordini Clienti è stata implementata la possibilità di salvare un profilo impostando dei filtri relativi allo stato di evasione dell’ordine.  (#TT02637/25) 
> - WMS - Corretto bug nella form ricevimento merci che generava DDT con quantità zero (#TT03089/25) 
> - WMS - Ricevimento merci con Serial number (#TT02878/25) 
> - SCM - Risolto un errore che aggiornava erroneamente la quantità dell’articolo nel DDT a seguito di una sua evasione parziale in una Fattura di Acquisto (#TT03116/25) 
> - WM - Risolto blocco in fase di cancellazione articolo con ricalcolo costi già eseguito (#TT02818/25) 
> - FI - La fatturazione di una partita d’anticipo ora non inserisce più gli sconti finali impostati in anagrafica o nei tipi pagamento (#TT03087/25) 
> - WM - In anagrafica lotti sono state nascoste le righe relative a righe di documenti (ad esempio picking) forzatamente evase, che venivano visualizzate erroneamente (#TT02903/25) 
> - WMS - In Rievimento merci è possibile anche sovraevadere le quantità presenti nell’ordine fornitore (#TT03148/25) 
> - FI - Importazione registrazioni da DocFinance, revisione gestione importi per separatori migliaia/decimali (#TT03076/25) 
> - FI - Revisione contabilizzazione da acquisti/vendite per assegnazione, in tab intrastat della registrazione, della nazione del codice iso partita iva; modifica dell’inserimento manuale in griglia intrastat (#TT01817/25) 
> - WM - In gestione picking è stata variata la logica nel seguente modo: nel caso di inserimento di un lotto manualmente, in automatico dalla riga spunta, con importazione WebApi (se manca la data inserimento lotto nel file), la data inserimento per la riga lotto del picking sarà la data odierna. Mentre, la data inserimento per la riga lotto del picking sarà la data del picking nel caso della proposta automatica lotti, all’evasione da ordine cliente, alla creazione del picking per lista UDC e dal Piano carico. **Attenzione! Questa modifica può impattare sui profili** (#TT03114/25) 
> - WM - In gestione picking i lotti, presenti nel tab lotti e serial number, durante la spunta vengono liberati a partire dall’ultimo inserito (#TT03137/25) 
> - MES - Migliorato il calcolo delle ore degli operatori nel report Consuntivo ore operatori presente nel filtro delle dichiarazioni di magazzino (#TT03091/25) 
> - SD - Nell'importazione Web API, se il flag Prezzo Manuale viene impostato a true, non vengono riportati gli sconti di listino (#TT03009/25) 
> - MES - Migliorato il calcolo del tempo macchina e manodopera nel report Controllo utilizzo risorse (#TT02648/25) 
> - WMS - Corretto bug in ricevimento merci che creava i DDT con i riepiloghi a zero nel caso in cui le quantità fossero sovra evase (#TT03168/25) 
> - PM - Webapi interventi - risolto caso in cui il progetto nelle righe servizi non veniva riconosciuto e gli orari dei servizi non erano corretti (#TT02412/25) 
> - FI - Revisione calcolo visualizzazione conti per conteggio saldo precedente nella colonna progressivo (#TT03163/25)

### Patch 707.1-0039 - 02/07/2025 

> - Risolto il problema con il protocollo SSL sul connettore email BizLink. 
> - SD - Planner spedizioni - risolto caso in cui dava un messaggio di errore cambiando il sito produttivo nei filtri di ricerca (#TT02953/25) 
> - WM - Ora attivando il flag forzatamente evaso su picking, ordini e DDT di vendita, l’eventuale quantità impegnata di un lotto (non movimentato) viene automaticamente liberata (#TT01474/25) 
> - WM - Conferma Picking, risolto il problema che impediva la modifica del lotto e dell'ubicazione durante la conferma picking da WMS (#TT02950/25) 
> - QY - Controllo articoli - Nei filtri di ricerca per tipo documento e nell'elenco risultato dell' "Importa articoli da controllare" sono state aggiunte le informazioni di "Lotto fornitore" e "Commessa di produzione". In particolare nelle ricerche di: "Importa articoli da controllare", "Ricerca Controlli articolo" e "Ricerca Certificati di analisi": - il "Lotto fornitore" è stato aggiunto per i tipi documento: "Ricevimento merce", "DDT di acquisto", "Fattura di acquisto", "Rientro da conto lavoro" e "Movimentazione di carico"; - la "Commessa di produzione" è stata aggiunta per i tipi documento: "Rientro da conto lavoro", "Fase ordine di produzione", "Dichiarazioni di produzione" e "Movimentazione di carico" (#TT04271/24) 
> - WMS - Nelle form gestione spunta e conferma picking, è possibile vedere nella tabella sottostante la quantità impegnata per quell’articolo e per quel lotto (#TT00035/25) 
> - PM - Corretta la visualizzazione dei diagrammi “Globale” e “Vendite” nei Progetti generati automaticamente dalla conversione di Offerte di Vendita contenenti righe non codificate (#TT02550/25) 
> - WMS - Aggiunto il messaggio che avvisa di inserire l’ubicazione nella form rettifica articolo prima di confermare la rettifica stesse (#TT02753/25) 
> - SCM, SCS - Gli sconti inseriti nelle Fatture di Acquisto generate da un Rientro di Conto lavoro vengono ora riportati anche nel Rientro e nella relativa registrazione di magazzino (#TT02900/25) 
> - WM - Corretto bug nella valorizzazione di magazzino inerente al carico dei serial number (#TT02681/25) 
> - WM - Corretto bug nella procedura duplica articolo che si verificava nel caso in cui venisse duplicato un articolo su un’altra società (#TT02928/25) 
> - MES - Corretto bug nel MES nel caso in cui si effettuassero degli avanzamenti con una work station associata ad un unico centro di lavoro (#TT02930/25) 
> - WMS - Corretto bug nella lettura di alcuni codici  ubicazione contenenti il carattere “–“ (#TT03008/25) 
> - FI - Revisione setter della data valuta per errore in gestione cambio con ricalcolo partite (#TT02940/25) 
> - SCM - Generazione RDO da RDA: se nella Richiesta di Acquisto il prezzo dell’articolo non è stato modificato manualmente, in fase di generazione delle RDO il sistema propone automaticamente prezzo e sconti dal listino dei fornitori preferenziali associati all’articolo. Se invece il prezzo è stato modificato manualmente nella RDA, sarà possibile intervenire anche sul campo Prezzo nel tab Generatore RDO della Richiesta di acquisto. In questo caso, la RDO verrà generata utilizzando il prezzo inserito nel tab stesso e sarà attivato automaticamente il flag Prezzo manuale nella RDO risultante (#TT01951/25, #TT02553/25) 
> - SCM - Risolto errore che non riportava il flag Prezzo manuale nell’Ordine fornitore generato da una Richiesta di Offerta (#TT02721/25) 
> - SCS - Ordini di Conto Lavoro: alla modifica della quantità dei Materiali da impiegare viene ricalcolato automaticamente anche il coefficiente di impiego unitario del materiale (#TT02873/25) 
> - WMS - Nel report della form sposta articolo sono stati passati anche i parametri relativi al lotto e alla quantità (#TT03026/25) 
> - SD - La creazione fatture d'anticipo dalla gestione partite d'anticipo ora restituisce il messaggio di cliente bloccato nel rischio cliente (#TT02855/25) 
> - WM - Ora attivando il flag forzatamente evaso su picking e ordini di vendita, l’eventuale quantità impegnata di un lotto (non movimentato) viene automaticamente liberata (#TT02977/25)   
> - SD - Impostato il progetto per tutte le righe articolo, inclusi i NoteItem (#TT02904/25)   
> - SD - Listini di Vendita: abilitata la possibilità di gestire delle customizzazioni nela procedura di duplica e manutenzione listini (#TT02914/25) 
> - WM - Nel momento in cui viene creato un movimento di magazzino con costo medio o ultimo, questo viene calcolato al momento stesso del movimento (#TT01412/25) 
> - WEB - SCM, SCS, PM - Risolto errore che impediva la visualizzazione in anteprima del dettaglio articoli nei documenti, tramite il pulsante “+” nella griglia di ricerca (#TT02892/25)


### Patch 707.1-0038 - 27/06/2025 

> - SD - Spedizioni -risolto caso per cui sulla prima riga di groupage l'indirizzo di provenienza  non veniva proposto correttamente, mentre sulle righe a seguire sì (#TT01276/25) 
> - SD - Stampa Fatture di Vendita: corretto il campo Totale a pagare che in alcuni casi non corrispondeva al totale riportato nel riepilogo del documento (#TT02739/25) 
> - SD - Righe groupage spedizioni - indirizzo del luogo di carico proposto dai dati società oppure dal sito produttivo se indicato; Indirizzo del luogo di destinazione proposto dall’anagrafica cliente. **Attenzione! Questa modifica può impattare sui profili** (#TT00514/25) 
> - SD - Nel file XML generato per l’invio allo SDI, le righe spese vengono ora raggruppate anche per aliquota IVA (#TT02705/25) 
> - PR - Nelle distinte di anticipo è stata abilitata la possibilità di cambiare l’importo anticipato, ricalcolando la relativa percentuale (#TT02585/25) 
> - SCM - Creazione Automatica Ordini: quando l'ordine viene creato da RDA la data di prevista consegna e la data consegna vengono riportate nei prototipi di creazione e poi anche nell'ordine fornitore (#TT02696/25) 
> - SCM - Corretto errore nel Carico a magazzino di DDT in valuta estera che non convertiva il valore delle spese ripartite inserite nel riepilogo del DDT (#TT02447/25) 
> - MES - Corretto bug nell’help fasi del MES nel caso in cui fossero state ordinate le righe per sequenza (#TT02658/25) 
> - PM - Interventi - servizi, cambiata la priorità di ricerca prezzo. Se il prezzo viene assegnato manualmente ed è attivo il flag "E' manuale" non verrà fatto alcun ricalcolo. Nel caso di flag disattivo, la priorità è prima il progetto se presente; se non presente verrà considerato il prezzo da listino; se non presente verrà considerato il prezzo di vendita dell'articolo (#TT01678/25) 
> - PM - Elaborazione SAL di progetto - risolto caso in cui la singola spesa dell'intervento veniva moltiplicata per ogni riga di servizio intervento (#TT02781/25) 
> - SD - Nella procedura di Creazione compenso percipiente del modulo agenti, quando viene eseguita senza impostare il flag di ‘ricalcolo enasarco’ ora mantiene i dati enasarco originali della liquidazione agenti (#TT02376/25) 
> - SCM - Corretto il calcolo del costo totale dei materiali nella Stampa Materiali Conai per l’Articolo (#TT02803/25) 
> - MS - Corretto bug in pianificazione generale nel caso in cui fosse lanciata con la logica al più presto (#TT02796/25) 
> - MS - Corretto bug in costificazione nel caso in cui in distinta fosse utilizzata una unità di misura alternativa per la quantità di utilizzo (#TT01823/25) 
> - MS - Implementata la stampa disponibilità nel tab Storico della procedura MRP. Questa permette di visualizzare nell’analisi disponibilità tutti gli articoli considerati in quell’elaborazione del MRP (#TT00841/25) 
> - SD - Risoluzione errore uscente nella ricerca, dopo il trascinamento di alcune proprietà dal Navigatore oggetti della Ricerca Offerte (#TT02870/25) 
> - SD - Localizzazione dei campi della ‘Base liquidazione agenti’ (#TT02893/25) 
> - SCS - Creazione Ordine di Conto Lavoro da rilascio ordini pianificati: Se il fornitore ha un listino predefinito, questo viene riportato su tutte le righe articolo. In caso di articoli non presenti nel listino, il prezzo sarà impostato a 0 e sarà attivato il flag Prezzo manuale nell’ordine. Se il fornitore non ha un listino predefinito, il listino verrà riportato sulle righe solo se utilizzato per la ripresa del prezzo (#TT00776/25) 
> - WMS - Corretto bug in ricevimento merci nel caso in cui fosse attivo il flag “lotti e serial number obbligatori” nei parametri dei DDT di acquisto (#TT02756/25) 
> - WEB - SCM, SD - Corretto errore che non permetteva l’inserimento di una nuova riga articolo nei documenti (#TT02892/25) 
> - QY - Reclami e Non conformità - Gestione dell'Unità di misura, ora obbligatoria per la generazione delle righe Spesa delle Note di accredito e addebito generate dai Reclami e Non conformità (#TT02607/25) 
> - QY - Reclami e Non conformità - Allineamento della metodologia di proposta dell'I.V.A. nelle Note di accredito e di addebito generate dai Reclami e dalle Non conformità (#TT04331/24) 
> - MES - Sono state implementati dei controlli e delle restrizioni nel widget Macchina presente nel tab produzione del MES. Per i dettagli fare riferimento alla documentazione (#TT02769/25) 
> - FI - Modificata la procedura ‘Liquidazione iva di gruppo’ per abilitare la creazione della liquidazione di gruppo anche quando non c’è un gruppo iva. > - WM - In gestione picking è stata variata la logica nel seguente modo: nel caso di inserimento di un lotto manualmente, in automatico dalla riga spunta, con importazione WebApi (se manca la data inserimento lotto nel file), la data inserimento per la riga lotto del picking sarà la data odierna. Mentre, la data inserimento per la riga lotto del picking sarà la data del picking nel caso della proposta automatica lotti, all’evasione da ordine cliente, alla creazione del picking per lista UDC e dal Piano carico. **Attenzione! Questa modifica può impattare sui profili** (#TT02321/25) 
> - MS - Ora gli stati delle commesse di conto lavoro e acquisto raggruppate in pianificazione vengono correttamente aggiornati su tutte le commesse raggruppate (#TT00649/25)  
> - FI - compensazione veloce, abilitata la compensazione anche su partite con pagamenti fornitori non contabilizzati (saranno conteggiate per la differenza nell’edit del residuo da pagare presente sopra la griglia) > - WM - In gestione picking è stata variata la logica nel seguente modo: nel caso di inserimento di un lotto manualmente, in automatico dalla riga spunta, con importazione WebApi (se manca la data inserimento lotto nel file), la data inserimento per la riga lotto del picking sarà la data odierna. Mentre, la data inserimento per la riga lotto del picking sarà la data del picking nel caso della proposta automatica lotti, all’evasione da ordine cliente, alla creazione del picking per lista UDC e dal Piano carico. **Attenzione! Questa modifica può impattare sui profili** (#TT02037/25) 
> - SH - La verifica sulla validità delle date di competenza inserite nel tab Analitica dei documenti di Acquisto e di Vendita e sulle righe articolo delle Fatture di Vendita viene ora effettuata alla conferma della riga (#TT02693/25)
> - SCS - Risolto errore nella Duplicazione di un Ordine di Conto lavoro in presenza di un Extra Data di riga articolo riferito all’oggetto FSBatchRegister (#TT02134/25)
> - EAM - Corretto errore nella maschera di ricerca delle Anagrafiche impianti che si verificava impostando un filtro sulla data (#TT02418/25)

### Patch 707.1-0037 - 20/06/2025 

> - PR - L’esportazione del cash flow per DocFinance ora inserisce nel file tutti i cash flow di tutte le società che esportano dati a DocFinance (#TT02723/25) 
> - FI - Inserimento manuale di righe nell’analitica delle registrazioni, revisione assegnazione Fluentis.FluentisErp.Core.Scs.SubcontractorReturns.ReadWrite.Algorithmslink alle righe di giornale (#TT00729/25, #TT04630/24) 
> - MES - Risolto errore che, nel caso di cancellazione di un Ordine di Produzione associato a una riga articolo di un Ordine di Conto Lavoro, comportava l’eliminazione dell’intero Ordine di Conto Lavoro (#TT01078/25) 
> - WM - In Gestione Spunta e conferma picking (WPF e WMS) è possibile prelevare un lotto diverso da quelli riportati nel tab lotti e serial number collegato all’articolo del picking e, di conseguenza viene aggiornata le quantità dell’articolo e del relativo lotto dopo aver effettuato il salvataggio della spunta. Questo permette anche la liberazione dei lotti non utilizzati inseriti nel tab lotti e serial number del picking stesso (#TT01474/25) 
> - ARM - Abilitata una nuova regola di validazione sull’oggetto standard quando Arm è in modalità personalizzata.
> - MS - Corretto bug nella procedura MRP che andava in time out nel caso in cui avesse dovuto cancellare una mole molto elevata di dati presenti nel tab storico (#TT00608/25) 
> - FI - Scheda Rollback pagamento fornitore - mostra registrazioni automatiche nella scheda precedente (#TT02623/25) 
> - SD - Le note finali inserite nella testata delle Offerte di Vendita vengono ora riportate anche nell’Ordine cliente generato mediante conversione dell’offerta (#TT02493/25) 
> - SD - Listini di Vendita - Duplica e Manutenzione Listini: apportate le modifiche necessarie per poter customizzare l'oggetto (#TT02782/25) 
> - SCM - Corretto errore nella procedura Evasione da Ordini che, a seguito della creazione del DDT, non aggiornava correttamente lo stato di evasione nell’ordine (#TT02346/25) 
> - SCS - Negli Ordini di Conto Lavoro è ora possibile associare un Ordine di Produzione alla riga articolo solo se viene specificata anche la fase (#TT01078/25) 
> - SCM - Creazione compenso da documenti SDI in entrata: Revisionata la procedura di eliminazione del compenso generato da fatture di acquisto provenienti dal ciclo passivo SDI (#TT00648/25) 
> - FI - Aggiunto nuovo controllo sulla data di fine validità della causale contabile rispetto alle registrazioni contabili già presenti create con quella causale #TT02356/25. 
> - PR - Creazione automatica cash flow, revisione Data scadenza e Data prevista per righe di tipo saldo contabile (#TT02672/25) 
> - SH - Ricarica il filtro dal widget dei risultati quando è selezionato il layout predefinito (#TT00474/24)  
> - ARM - Corretta la pubblicazione dei riferimenti dell’oggetto di estensione (#TT02289/25)  
> - WM - Corretto bug nella procedura di chiusura magazzino inerente ai serial number (#TT02528/25) 
> - WMS - Corretto bug nella form di dichiarazione di produzione inerente ai lotti dei materiali (#TT02805/25) 
> - MES - Ottimizzata la proposta dei materiali una volta premuto il pulsante inizia (#TT02674/25) 
> - MS - Corretto bug nel calcolo del costo manodopera in costificazione, nel caso fossero indicati i dipendenti nelle dichiarazioni di produzione (#TT02619/25) 
> - SH - Corretto bug in gestione prototipi che non salvava correttamente dopo aver importato una distinta (#TT02759/25) 
> - PM: dichiarazione attività progetti - corretto funzionamento del salvataggio extradata in profilo, relativo ad una tabella configurata in produzione (#TT02307/25) 
> - WM - Inserita la gestione profilo nella maschera degli inventari e delle liste inventariali (#TT02584/25) 
> - PM: Interventi - corretto ordine di inserimento righe da tab Materiali in tab Fatturazione, viene rispettata la sequenza del numero riga materiali (#TT02664/25) 
> - PM - Piano di fatturazione interventi - corretta data spese nel piano di fatturazione, affinchè prenda la data impostata nella riga della spesa e non più la data dalla testata intervento (#TT02783/25) 
> - WM - Corretto bug nel report Inventario a quantità valorizzato che non storicizzava correttamente alcuni valori (#TT02793/25) 
> - MS - Ora gli stati delle commesse di produzione raggruppate in pianificazione vengono correttamente aggiornati su tutte le commesse raggruppate (#TT00649/25) 
> - SH - Dichiarazioni di produzione, risolto blocco applicazione su filtro campo numerico con valore alfanumerico (#TT02629/25) 
> - FI/PR - Corretto il comportamento del flag Visualizza partite percipienti nella form Creazione automatica pagamenti fornitori rif #TT02022/25 
> - WM - Codificatore Articoli - Implementazione Extradata con origine dati di tipo Datasource. 
> - (#TT03912/24) 
> - MES - La procedura di Ricalcolo Costi ordine di Produzione ora ricalcola anche i costi presenti nei movimenti dei rientri di conto lavoro (#TT02522/25) 


### Patch 707.1-0036 - 13/06/2025 

> - SD - Il pulsante Cerca era mancante nella scheda Riepilogo dello scarico diretto delle fatture del magazzino TT02649/25 
> - FI - Revisione inserimento righe in tabella tassi d’interesse per non memorizzare ore/minuti nelle date, revisione form calcolo interessi per visualizzazione flag attivi, revisione calcolo interessi per lettere di sollecito (#TT02552/25) 
> - FI - Revisione form di “Generazione solleciti”, esclusione creazione solleciti vuoti (#TT02554/25) 
> - FI - Contabilizzazione pagamenti compensi: risolto problema in fase di contabilizzazione dei pagamenti compensi con ritenuta e previdenza sociale attiva (#TT01857/25) 
> - MS - In pianificazione generale corretto bug sul calcolo del lotto economico e i suoi multipli (#TT02641/25) 
> - SD - Correzione dell’esecuzione di SalesOrder/SalesDeliveryNote in modalità oggetto, risolvendo il problema di modifica della quantità (#TT02659/25) 
> - PR - Generazione file bonifici Sepa, sostituzione automatica caratteri invalidi (#TT02214/25) 
> - Sh - Profili - Risolta anomalia su blazor in caso di profilo custom nei riepiloghi fattura 
> - FI - Nelle stampe ‘Controllo sbilanci centri di costo/centri di ricavo/progetti’, ‘Brogliaccio’, ‘Riepilogo movimenti per causale’ è stato aggiunto il filtro per divisione impostato con la divisione attiva ma modificabile. **Attenzione! Questa modifica può impattare sui profili** (#TT02118/25) 
> - FI - Stampa Intrastat - Risolta anomalia nella stampa in caso di più società che utilizzando l’intrastat sulla stessa base dati. **Attenzione! Questa modifica può impattare sui profili** (#TT01937/25) 
> - FI - Stampa lista partite - Corretta anomalia su stampa (#TT01891/25) 
> - SH - Risolto errore che si verificava cambiando riga articolo durante l’utilizzo del Context Panel per l’Analisi Disponibilità negli Ordini cliente (#TT02314/25) 
> - WM - Corretto bug nelle liste di prelievo UDC che non permetteva di inserire dati correttamente nel campo note (aggiunto dall’object navigator e salvato nel profilo) (#TT02647/25) 
> - FI - Revisione contabilizzazione fatture acquisto e vendita per valorizzazione campo numero documento in sezione Intrastat della registrazione (#TT02640/25) 
> - MS - Corretto errore nella procedura di Rilascio ordini pianificati di Conto Lavoro che non aggiornava correttamente la quantità residua nei Materiali da impiegare (#TT02477/25) 
> - SCM - Stampa Listino - Corrette anomalie su stampa listino e dettaglio sconti (#TT01248/25) 
> - FI - Stampa registri iva - Corrette anomalie su stampa registri iva in caso di stampa riepilogativa per trimestre (#TT02537/25) 
> - FI - Revisione contabilizzazione fatture di vendita con totale a zero per chiusura automatica commissioni nella registrazione stessa (#TT02257/25) 
> - WMS - Corretto bug nella procedura di dichiarazione di produzione che permetteva di richiamare fasi di ordini evasi (#TT02368/25) 
> - WMS - Corretto bug nella procedura di dichiarazione di produzione inerente al pulsante conferma + stampa (#TT0 2634/25) 
> - WMS - Corretto bug nella procedura di dichiarazione di produzione che non aggiornava correttamente lo stato dell’ordine di produzione in evaso (#TT0 2634/25) 
> - PR - Risolta importazione DocFinance (#TT02102/25) 
> - MS - Corretto bug in pianificazione generale che si verificava nel caso fosse attivo il flag relativo all’MRP (#TT02430/25) 
> - FI - Prendere la prima descrizione non vuota per PostingData.MovementDescription durante l’importazione/gestione di DocFinance (#TT02172/25) 
> - SD - Risoluzione errore che lasciava valorizzato il DDT dopo la cancellazione della fattura collegata (#TT02690/25) 
> - FI - Download cambi ufficiali per localizzazione serba (#TT02725/25) 
> - WM - Corretto bug in fase di chiusura di magazzino (#TT02409/25) 

### Patch 707.1-0035 - 06/06/2025 

> - SD - Nel caso in cui più DDT vengano valorizzati in una fattura immediata che non ha il flag "Scollega DDT", i documenti non possono essere movimentati singolarmente. Lo scarico e l’eventuale ripristino della registrazione di magazzino devono essere eseguiti congiuntamente per tutti i DDT valorizzati nella stessa fattura (#TT02481/25) 
> - PR - Pagamenti fornitore - gestite le differenze di cambio (#TT02563/25) 
> - MS - Implementato in pianificazione generale nel caso in cui venga usato il raggruppamento, gli ordini pianificati creati sono raggruppati anche per versione della distinta base (#TT02179/25) 
> - MES, Repository method - disporre del campo FSSignalLabelDeclaration - BatchRegister-Note (#TT02543/25) 
> - FI - Comunicazione liquidazioni periodiche IVA: rivista la generazione del file nel caso in cui il campo "Impegno alla presentazione telematica" sia impostato su "Nessuno" (#TT02451/25) 
> - PR - Risolto errore in fase di apertura form parametri pagamenti fornitori “l’oggetto è stato cancellato da un altro utente” (#TT00246/25) 
> - WM - Nella procedura differenze inventariali è stato implementato un widget per poter scegliere l’inventario da considerare (#TT00700/25) (forms modificate: StockDifferenceFilterWidget, StockDifferenceReport) 
> - SD - Nei listini di vendita è ora possibile inserire una Data fine validità antecedente alla Data aggiornamento delle righe articolo (#TT02062/25) 
> - SD - Nella fattura di vendita, il calcolo sconti prende ora in considerazione anche le righe di tipo 6 e 7 (#TT02243/25) 
> - SH - Blazor sql query windows - riorganizzazione/ridimensionamento (#TT02595/25) 
> - MS - Corretto bug nel report di stampa della costificazione commesse (#TT02218/25) 
> - MS - In Sequenza fasi non vengono più visualizzate le fasi che hanno una dichiarazione di produzione di chiusura (#TT02028/25) 
> - MES - Corretto bug sulla proposta dei lotti nelle dichiarazioni di produzione (#TT02471/25) 
> - MES - Bug fix per MES - Aggiornamento (#TT02621/25) 
> - SH - Revisione gestione inserimento gruppi di parametri generali con natura custom (#TT01965/25) 
> - SD - Nel caso in cui nel Tipo documento non sia presente il flag ‘Verifica lotti’, è permessa la cancellazione di lotti e numeri seriali tramite Web API (#TT01142/25) 
> - SH - Risolto problema nella generazione degli script per prefissi diversi da Fluentis (#TT02551/25)


### Patch 707.1-0034 - 30/05/2025 

> - WM - Corretto bug nella gestione picking che non generava correttamente i DDT e le fatture se contenevano articoli gestiti con CONAI (#TT02385/25) 
> - SD - Creazione Listini di Vendita da Listini di Acquisto: risolta anomalia nel calcolo del prezzo di vendita nel caso di utilizzo del flag “Ripresa sconti” (#TT02370/25)
> - WM - Stampa liste inventariali - Sostituita la proprietà Location.Code con Location.CodeLocation (#TT02074/25) 
> - FI - Stampa registri iva - Revisione riporto dei totali sulla stampa registri iva completo (#TT01950/25) 
> - FI - Stampa estratto conto a partite aperte - revisione formattazione del campo 'Numero documento' (#TT02229/25) 
> - SH- Consentito al Supervisor di utilizzare i report con il tag RepositoryMethodParameters. **Attenzione! Questa modifica può impattare sui profili** (#TT02012/25) 
> - MS - Corretto bug in generazione commesse di produzione. Nel tab sottoscorta non venivano correttamente riportati nel tab riepilogo prototipi gli articoli selezionati se questi avevano disponibilità nel passato e in due magazzini diversi (#TT02408/25)
> - ARM - Corretto l'errore di inserimento della regola di restrizione (#TT01859/25) 
> - CO - nelle scritture di integrazione, esclusione righe con giorni totali 0 (#TT02417/25) 
> - SD - Nella ricerca dei DDT e delle Fatture di Vendita è ora possibile aggiungere come filtro il campo Zona (#TT02413/25)
> - MS - Corretto bug nel calcolo del costo totale preventivo della costificazione di una commessa (#TT02182/25) 
> - FI - Problemi con la stampa 'OpenMaturityValuesAccountStatement' (#TT02401/25)
> - WMS - Corretto bug nella procedura di Dichiarazione di produzione presente nel WMS (#TT02368/25)
> - FI - nella griglia analitica delle registrazioni contabili, revisione inserimento nuova riga da conto/sottoconto per valorizzazione importo senza ricalcolo importi già inseriti (#TT02189/25) 
> - Stampa Riepilogo per tipo operazione, modulo cespiti, revisione report per tipi operazione in lingua utente (#TT02473/25) 
> - FI - stampa Riepilogo per tipo operazione, modulo cespiti, revisione visualizzazione in lingua dei tipi operazione. **Attenzione! Questa modifica può impattare sui profili** (#TT02473/25) 
> - ARM - Corretto l'allineamento degli oggetti per le viste di database e le funzioni che restituiscono tabelle (#TT02475/25) 
> - WM - Corretto bug sulla roll back del carico UDC (#TT01656/25) 
> - FI - revisione caricamento oggetti in una nuova registrazione creata dall’interno di una registrazione esistente (#TT02508/25) 
> - SD - Ottimizzata la procedura di creazione Fatture da DDT di Vendita (#TT02317/25, #TT00435/25) 
> - SH - Risolto errore sul restore profili (#TT02298/25) 
> - ARM - Risolto errore sull'esportazione report (#TT02519/25) 
> - SD - Rivisto calcolo nella stampa provvigioni maturate per le note di accredito, ora con il criterio del pagamento avvenuto seguono la stessa logica delle fatture (#TT02360/25) 
> - SCS - ordine conto lavoro, corretto mancato inserimento unità di misura quando viene inserito un articolo codificato in tab articoli (#TT01773/25) 
> - FI - nelle registrazioni contabili, l’inserimento manuale di una riga in griglia intrastat propone la sezione bis/quater a seconda del tipo riga iva generico/servizio (#TT02207/25) 
> - SH - Corretto errore nell'Analisi Disponibilità che visualizzava anche le righe dei picking forzatamente evasi (#TT02279/25)
> - MS - Corretto bug in schedulazione a capacità finita che visualizzava il messaggio "Non è un giorno lavorativo" in alcuni casi particolari (#TT02228/25) 
> - MS - In fase di costificazione di una commessa di produzione, corretto bug inerente al calcolo del costo effettivo della manodopera nel caso fossero inseriti i dipendenti nel tab squadra della dichiarazione di produzione (#TT02415/25) 
> - FI - revisione creazione automatica solleciti per risolvere creazione solleciti vuoti, ottimizzazione tempi, creazione lettere anche quando numero e data documento partita sono vuoti, assegnazione scadenza sollecito da partita o sollecito precedente, numero partita assegnata alla testata sollecito (#TT02248/25 e #TT02406/25) 
> - SD, SCM - È stato introdotto un controllo in fase di inserimento delle date di competenza nei documenti, che impedisce l’inserimento di una data fine antecedente alla data inizio. Il controllo viene effettuato sulle date inserite nel tab Analitica di tutti i documenti di acquisto e vendita e sulle righe articolo delle Fatture di Vendita (#TT02421/25) 
> - PR - nella creazione distinte Riba, lettura parametro riba ‘Senza riferimenti per import insoluti’ (#TT01647/25) 


### Patch 707.1-0033 - 23/05/2025 

> - ARM - Generazione del codice per il servizio OData: usare un’interfaccia al posto di una classe per la risoluzione del modulo di servizio (#TT02308/25) 
> - F2023 - Commissioni agenti - ricalcolo. **Attenzione! Questa modifica può impattare sui profili** (#TT01871/25) 
> - FI - revisione webapi sull’oggetto FSPosting, revisione gestione messaggi di avviso/errore relativi ai test della causale contabile (#TT01810/25) 
> - FI - nuova registrazione contabile, valorizzazione del campo stato partita per le nuove partite in creazione (#TT02304/25) 
> - BZ - effettuate correzioni su schema importazione dichiarazione attività di progetto 
> - CO/PR/CRM/FI - miglioramenti delle perdite di memoria - Pulizia dei dati in cache per maschere/sessioni chiuse e dati più vecchi di 1 giorno (#TT02231/25) 
> - FI - revisione attivazione pulsanti di gestione nella ribbon della form di modifica Commissioni (#TT02312/25) 
> - ARM - Corretto il confronto tra snapshot, includendo anche il formato dei campi DateTime nullabili (#TT02362/25) 
> - SD - Inserita la colonna ‘Variante’ nel tab ‘Listini di vendita’ dell’anagrafica articolo. **Attenzione! Questa modifica può impattare sui profili** (#TT01997/25)” 
> - WMS - Nelle form del WMS sono stati esclusi gli articoli archiviati (#TT02210/25) 
> - MS - Risolto errore nel rilascio Ordini Pianificati di Produzione che non generava gli ordini di Conto Lavoro per le fasi esterne in presenza del flag “Raggruppare gli ordini dello stesso terzista” (#TT02140/25)
> - WM - Implementata la gestione del tipo scadenza lotto selezionabile nel tab lotti e serial number dell’anagrafica articolo (#TT02270/25) 
> - WM - Creata la nuova webapi GetItemsStock per interrogare le giacenze di magazzino (#TT02610/24) 
> - SH - Creazione del Web API Controller per FSDocument (#TT02095/25) 
> - WM - Risolto errore nella ricerca Listini del Navigatore Articoli (#TT02115/25) 
> - SD - Nel caso in cui più DDT vengano valorizzati in una fattura immediata che non ha il flag "Scollega DDT", i documenti non possono essere scaricati singolarmente. È necessario effettuare lo scarico della fattura oppure lo scarico congiunto di tutti i DDT valorizzati (#TT01416/25) 
> - WM - Corretto bug nell’import tramite WebApi delle spunte di un picking che caricava in maniera errata i lotti degli articoli spuntati in particolari condizioni (#TT02373/25) 
> - FI - revisione gestione widget conti nella form Tipo contabilizzazione cespiti. **Attenzione! Questa modifica può impattare sui profili** (#TT02375/25) 
> - FI - revisione assegnazione numerazione partite/pagamenti, caso di esecuzione compensazione da registrazione contabile e contemporanea contabilizzazione documenti vendite/acquisti (#TT01832/25) 
> - MS - Corretto bug nella procedura di rilascio ordini pianificati di acquisto per proporre il prezzo dell’articolo in maniera corretta (#TT02221/25) 
> - MES - Nella capacità dei centri di lavoro ora non vengono più visualizzati nel grafico gli impegni delle fasi chiuse (#TT02042/25) 
> - SH - Nel Navigatore articoli, tab Listini associati al cliente, vengono ora visualizzati solamente i listini validi alla Data validità inserita nel filtro. Corrette anche alcune anomalie nella ricerca articoli all’interno della sezione di filtro della maschera (#TT02115/25) 
> - MES - Corretto bug nel Mes. Nel caso in cui venissero avanzate più fasi contemporaneamente non veniva splittato correttamente il tempo su ciascuna fase. 
> - Ora nel caso di un centro di lavoro multifase, il tempo viene suddiviso tra le varie fasi in questo modo: se viene dichiarata una quantità (prodotto o scartata) allora il tempo di ciascuna fase viene calcolato con la seguente formula: (#Tempo dichiarato / quantità totale (prodotta + scartata)) * quantità dichiarata (prodotta + scartata) della singola fase = Tempo della fase; mentre se non viene dichiarata nessuna quantità, ma solo tempo, allora viene calcolato con la formula: Tempo dichiarato / numero delle fasi = Tempo della fase (#TT01977/25) 
> - MS - Corretto bug in costificazione delle commesse che non considerava correttamente il costo delle fasi esterne (#TT02218/25) 
> - SH - Navigatore articoli: Risolta anomalia nel caricamento dei dati che causava un rallentamento della maschera (#TT02306/25)

### Patch 707.1-0032 - 16/05/2025 

> - Intervento creato da intervento pianificato o da task - proporre valuta dal documento sorgente se esiste, altrimenti proporre dall'account/compania  
> - WM - Risolto errore che impediva l’importazione Web API del Picking se nel file di importazione venivano inseriti sia il lotto dell’articolo, sia quello della riga spunta (#TT02053/25) 
> - SCM - Nella maschera del Ricevimento Merci è ora possibile indicare quantità decimali all’interno dei lotti (#TT01885/25)
> - SD: Quando si crea un documento  vendita da un altro, lo scambio viene aggiornato (#TT02206/25)
> - FI - revisione cancellazione commissioni da maschera di ricerca (#TT02199/25) 
> - Corretto tracciato per importazione excel cespiti che non riportava correttamente all’interno della scheda il dettaglio dell’ammortamento pregresso (#TT02237/25)
> - FI - revisione visibilità del campo ‘Data valuta banca’ all’apertura in modifica delle registrazioni contabili (#TT02073/25) 
> - PM - piano di fatturazione interventi - migliorata gestione riferimento a progetto nelle righe di fuori orario (#TT02165/25) 
> - SH - Corretto bug che non visualizzata correttamente il context menu aperto con il tasto destro del mouse. 
> - Quando si crea un ordine di vendita da un’offerta, il sistema propone il tipo di fatturato di vendita per i materiali nel registro articoli (#TT02225/25) 
> - SD, SCS - Risolto errore in fase di salvataggio dei documenti che si verificava quando il Numero riga e il Tipo riga erano stati inseriti manualmente (#TT02061/25) 
> - PM - gestita cancellazione interventi con piano di fatturazione già calcolato, ma intervento non ancora fatturato (#TT05270/24) 
> - Stampa schede cespiti, revisione gestione in lingua del campo tipo proprietà (#TT02155/25) 
> - SD - Risolto errore nella procedura di Creazione Listini Avanzata che si verificava filtrando per un cliente la cui ragione sociale conteneva il carattere “&” (#TT02184/25)
> - SCM - Risolta anomalia in fase di Valorizzazione DDT di Acquisto che non ricalcolava le spese per il Conai in fattura (#TT01916/25) 
> - PM - gestita priorità proposta prezzo negli interventi, se prezzo manuale ha priorità maggiore rispetto al progetto (#TT01678/25) 
> - PM - procedura generazione interventi da attività, corretto caso per attività che terminano a mezzanotte (#TT01677/25) 
> - SH - In analisi disponibiltà è stata aggiunta la possibilità di filtrare valori incompleti con %xxx anche nel filtro principale e non solo nel filtro di colonna. 
> - Nella creazione fatture di acquisto da file Sdi, revisione visibilità griglia di assegnazione dei pagamenti (#TT01958/25) 
> - SD - Gli sconti finali articolo vengono riportati nelle righe di tipo spesa, anche se gli sconti vengono inseriti dopo l’inserimento degli articoli (#TT00869/25) 
> - Aggiunte colonne per gestire da data competenza economica a data competenza economica al tracciato excel per import scritture contabili 
> - SD - Corretta anomalia nella Creazione DDT da Picking che, in presenza di sconti sulla riga articolo, non ricalcolava correttamente le spese riportate nel riepilogo dell’ordine (#TT02129/25) 
> - SD - Nelle procedure di Scarico DDT e Scarico Fatture Immediate da Magazzino è stata aggiunta nel tab Riepilogativo la possibilità di aprire la stampa degli Errori, per visualizzare eventuali errori che hanno impedito lo Scarico del documento (#TT05465/24) 
> - SH - Corretta la visualizzazione delle righe nell’Analisi Disponibilità in presenza di Ordini Cliente aventi una causale di scarico con contropartita (#TT01892/25) 
> - FI - Aggiunto nuovo campp Note in FSPartnerVatStatus. **Attenzione! Questa modifica può impattare sui profili** (#TT02146/25) 
> - QY - Controllo articoli - Risolta anomalia durante la richiesta di apertura di più controlli contemporaneamente; si apriva solamente uno e gli altri rimanevano bloccati(#TT02161/25) 
> - SH - WEB - Risolta anomalia nella versione web che non permetteva l’inserimento di pesi con cifre decimali nelle anagrafiche articolo (#TT02194/25) 
> - SD - Risolto errore in fase di creazione di un nuovo documento mediante l’utilizzo del pulsante Nuovo del tab Articoli (#TT02166/25) 
> - SCM, SCS, PM - Risolto errore in fase di salvataggio dei documenti che si verificava quando il Numero riga e il Tipo riga erano stati inseriti manualmente (#TT02061/25) 
> - SCM - Risolto errore nella Registrazione dei DDT di Acquisto in magazzino in presenza di righe articolo di tipo note (#TT02313/25)


### Patch 707.1-0031 - 08/05/2025

> - SD - Introdotta la possibilità di customizzare la data di creazione dei documenti generati in fase di evasione DDT e Fatture dalla ricerca Ordini Clienti (#TT01863/25)
> - SD - Quando si crea un ordine di vendita da un'offerta di vendita, lo scambio viene aggiornato (#TT02206/25)
> - SD - Corretto errore generazione righe duplicate in report ordini a quantità (#TT01991/25) 
> - WM - corretto calcolo valore totale materiale della stampa distinta base valorizzata che non veniva valorizzato (#TT02077/25) 
> - PM - corretta gestione numeratori nei vari documenti area progetti - al fine di rispettare la configurazione del periodo annuale/mensile/giornaliero/nessuno (#TT00020/25) 
> - FI - Registrazioni contabili: attivata la possibilità di modificare il centro aziendale di imputazione per fatture di acquisto estere anche in caso di autofattura contabilizzata e inviata. **Attenzione! Questa modifica può impattare sui profili** (#TT01112/25) 
> - MS - Corretto bug nel report Ordini di produzione che non mostrava correttamente il valore della fase esterna (#TT00242/25) 
> - WMS - Ottimizzazione conferma Picking (#TT01258/21) 
> - SD - il campo sconto e sconto finale del widget sconti viene compilato anche in presenza di sconto testata e sconto finale in tutti i documenti area vendite (#TT01455/25) 
> - MS - Generazione Commesse di produzione - Revisione del metodo di generazione delle commesse da Ordine cliente. Il raggruppamento attua sempre il raggruppamento per Versione (se gestita nella riga articolo dell'ordine cliente)La quantità della riga commessa è la somma delle quantità ordinate considerate nel raggruppamento.La data merce pronta della riga commessa è la minore tra quelle considerate nel raggruppamento (#TT05586/24) 
> - EAM - Resi i campi Targa Veicolo e Data Immatricolazione Veicolo nullable (facoltativi) (#TT02142/25) 
> - EAM - Correggi Filtro per data sul filtro CreateFromAsset (#TT02144/25) 
> - SCM - Correggere verifica unicita numero seriale (#TT02145/25) 
> - CO - Nella sezione di filtro del Calcolo Costo, il campo Variante viene ora filtrato sulla base dell’articolo selezionato (#TT02148/25)
> - SCM - Implementata la proposta automatica dei lotti di scarico nei documenti di Acquisto. Nel caso in cui sia utilizzata una causale di scarico in un DDT o in una Fattura di Acquisto contenenti articoli gestiti a lotti, se i lotti non sono stati inseriti manualmente nel documento e la Tipologia prelievo è FIFO o Data scadenza, i lotti verranno proposti automaticamente in fase di registrazione a magazzino (#TT01355/25)
> - SD - Risolta anomalia in fase di inserimento di un Ordine Cliente che causava un errore premendo "Nuova Riga" con il focus ancora attivo sulla riga precedente (#TT02097/25) 
> - SD - Ricerca offerte filtrando per anagrafica cliente con abilitato flag “Ricerca contatto anche come contatto padre” - estende la ricerca ai contatti crm che hanno come padre un contatto collegato con l’anagrafica ricercata. **Attenzione! Questa modifica può impattare sui profili** (#TT01265/25) 
> - CO - Scritture per cost driver, revisione assegnazione conti (#TT02108/25) 
> - FI - Nella procedura Scritture di assestamento, l’impostazione del flag ‘Spunta tutto’ per la sezione superiore restituisce ora un messaggio di spunta su tutte le righe dei Centri di costo. **Attenzione! Questa modifica può impattare sui profili** (#TT00890/25)  
> - FI - Revisione assegnazione link di collegamento alle registrazioni di assestamento. Chiusura automatica conti, revisione contabilizzazione (#TT02116/25) 
> - SD - Risolto errore nella visualizzazione degli sconti articoli in griglia, nel caso di modifica manuale del listino nel documento (#TT01936/25) 
> - SCM - Risolto errore che, dopo la creazione del DDT da un Ricevimento Merci già registrato a magazzino, non visualizzava più la riga di movimento per gli articoli gestiti a lotti (#TT02141/25)
> - SD - Introdotti 2 flag nei parametri per Operatore delle spedizioni per la gestione filtri nel Calendario Spedizioni:  Visualizza tutti gli autisti e Vista settimanale lun-ven (#TT01580/25) 
> - WM - Nel filtro picking quando clicco il + delle testate dei picking ora vengono visualizzate le righe degli articoli contenuti. **Attenzione! Questa modifica può impattare sui profili** (#TT01443/25) 
> - SH - Corretto il riepilogo di altre griglie nei documenti in presenza di un riepilogo predefinito (#TT00322/25) 
> - SH - Fix aggiornamento totali in ddt vendita (#TT01489/25) 
> - MS - Correzione bug nell'aggiornamento dello stato degli ordini di produzione pianificati tramite metodo di raggruppamento (#TT00649/25)


### Patch 707.1-0030 - 30/04/2025

> - BZ - Correzione della creazione di Documento di Trasporto/Fattura da Lista di Prelievo, caso SalesTurnoverType (#TT001258/21)
> - QY - Taratura strumenti - Aprendo un documento di Taratura dall’elenco “Storico rapporti e Certificati di taratura” presente nell’anagrafica dello Strumento di misura, veniva aperto non il documento di Taratura richiesto ma sempre il primo in lista (#TT01933/25)  
> - MS - Corretto bug in pianificazione generale sul multiplo del lotto economico (#TT01522/25)  
> - SCM - Ottimizzata la procedura di evasione DDT nelle Fatture di Acquisto (#TT01779/25)   
> - WM– Corretto bug in creazione prototipi quando si inseriva una distinta base già esistente che conteneva un componente con delle note (#TT01979/25) 
> - WMS - Corretto bug in gestione spunta e conferma picking che non aggiornava correttamente il lotto dell’articolo nella form di conferma (#TT02035/25)  
> - CO - nel controlling, l’Elaborazione periodi ora va a memorizzare la chiusura utilizzata nelle registrazioni dello Storico registrazioni gestionali create. **Attenzione! Questa modifica può impattare sui profili** (#TT01919/25)  
> - FI - all’interno del cespite, la modifica manuale dell’ammortamento calcolato va ora ad aggiornare gli importi a centro di costo così come i campi di deducibilità/indeducibilità. **Attenzione! Questa modifica può impattare sui profili** (#TT01809/25)  
> - FI - la creazione Intra2 acquisti da fatture di acquisto ora valorizza la nazione della partita iva dal campo IsoCode dell’anagrafica e non dalla nazione dell’anagrafica stessa (#TT01817/25)
> - MS - Corretto bug in pianificazione generale che aggiornava la data merce pronta in maniera errata in alcuni casi particolari (#TT01036/25) 
> - FI - Correzione errore nella Dichiarazione rumena 300 (#TT01632/25)  
> - WM - Nella maschera di ricerca dei Picking è ora possibile salvare un profilo impostando un filtro sullo stato evasione del picking. **Attenzione! Questa modifica può impattare sui profili** (#TT01190/25)  
> - SCS - Risolta anomalia nella visualizzazione dell’anteprima righe Ordini di Conto lavoro. **Attenzione! Questa modifica può impattare sui profili** (#TT01831/25)
> - SD - Correzione errore che non inseriva il prezzo di vendita nell’importazione Web API, se nel file di importazione veniva inserita anche la variante (#TT01669/25) 
> - SD - L’importazione Web API permette l’inserimento dell’ubicazione per lotto per i documenti che lo prevedono (#TT02000/25)  
> - WM - Nelle registrazioni di magazzino, Sposta articolo, picking, conferma picking e gestione spunta, sono stati implementati i controlli per lo spostamento di un lotto prenotato (#TT01620/25)  
> - FI - revisione gestione numerazione intrastat, gestione per società (#TT01935/25)  
> - FI - revisione stampa “Libro cespiti ammortizzabili” e “Schede cespiti” per visualizzazione tipo operazione in lingua (#TT01929/25)   
> - FI - Revisione gestione registrazione con incremento cespiti (#TT02082/25, TT01155/25)  
> - BI - Correzione del caricamento dei layout/profili dei 'Cruscotti' (#TT01133/25)
> - SCM - Abilitata la possibilità di effettuare una ricerca multipla per Tipo Fattura, nella ricerca Fatture di acquisto (#TT01939/25)  
> - SCM - Se Tipo Ordine e Tipo DDT hanno associate causali con ubicazioni diverse, al momento dell'Evasione viene riportata l'ubicazione della causale di magazzino dell'ordine (#TT01993/25)

### Patch 707.1-0029 - 18/04/2025

> - SD - Spedizioni, corretto caso in cui non era possibile aggiungere o eliminare una riga di groupage, e migliorato messaggio di segnalazione in fase di eliminazione spedizione collegata ad altri documenti (#TT01282/25) 
> - WM - Implementata la barra di scorrimento verticale nel tab note dell’anagrafica articolo e migliorato lo scorrimento (#TT01514/25) 
> - SD, SCS - Abilitato l'inserimento di righe nota per offerte, ordini, ddt, fatture e ddt di consegna con prezzo ivato (#TT01811/25) 
> - FI - revisione gestione causale automatica per giroconto iva in sospensione, escluso messaggio di protocolli non ordinati (#TT01845/25) 
> - FI - Acquisizione effetti da fatture: revisione del raggruppamento delle scadenze (#TT01162/25) 
> - SD - Risolto errore nella cancellazione di un Ordine Cliente creato tramite conversione di un’Offerta, quando il tipo ordine prevedeva la generazione automatica del progetto (#TT01211/25) 
> - MES - Corretto bug nella stampa delle etichette dal tab etichette del MES, nel quale veniva stampata solamente la prima (#TT01862/25, #TT01349/25) 
> - FI - Scritture di assestamento: revisione procedura di ripristino assestamento. **Attenzione! Questa modifica può impattare sui profili** (#TT01860/25) 
> - SD - Corretto bug in fase di creazione della fattura tramite la procedura di Creazione da DDT, nel caso in cui una riga articolo avesse più righe lotti con lo stesso lotto (#TT01804/25) 
> - SD - Stampa portafoglio ordini a quantità - modificato layout stampa ingrandendo alcune label (#TT01251/25) 
> - FI - Stampa Liquidazione iva periodica - modificato layout in modo che non vada a capo per ogni voce (#TT01838/25) 
> - SD - Nella maschera di Evasione ordini nei DDT di Vendita, il pulsante Evasione forzata ordine consente di impostare la riga articolo come forzatamente evasa (#TT01603/25) 
> - WM - Corretto bug in fase di creazione di una nuova distinta base nella versione browser di Fluentis (#TT01615/25) 
> - WMS - Corretto bug nelle form conferma picking e gestione spunta che non permetteva di sovraevadere la quantità del picking più di una volta anche se nel tipo picking era attiva la sovrevabilità (#TT01585/25) 
> - SH - Cruscotti - Correzione bug durante il drill down (#TTT01540/25) 
> - SD - Risolto errore che, in fase di Evasione di un Ordine cliente in Fattura, applicava lo sconto cliente alle righe di tipo 2 anche se precedentemente rimosso dalla riga dell’ordine (#TT01767/25) 
> - SCM - Proponi centro di costo e conto per modificare il tipo fatturato della fattura di acquisto (#TT01584/25)
> - WM - Corretto bug nell’import SignalItem tramite webapi nel caso in cui l’articolo avesse una variante (#TT01904/25) 
> - WMS - Corretto bug nelle form carico, scarico articolo e rettifica articolo inerente ad un articolo con zero cifre decimali. 
> - FI - se la categoria cespite ha la gestione extracontabile/oggettiva, ora l'acquisto da contabilità valorizza automaticamente la scheda. #TT0155/25 
> - WMS - Corretto bug in conferma picking (#TT01944/25) 
> - SD - Implementata la possibilità di effettuare lo Storno di un DDT di Vendita anche quando è già stato valorizzato (#TT01475/25) 
> - FI - Mancato riporto Dichiarazione d'intento da Documento SDI (#TT01820/25) 
> - SD - WEB - Corretto errore di visualizzazione nella maschera dei Listini di Vendita (#TT01861/25) 
> - SCM, SD - Risolta anomalia nel ricalcolo dei riepiloghi documento in presenza di sconto a valore, nel caso di modifica del flag “Prezzo unità di misura alternativa” (#TT01844/25) 
> - FI - regolarizzazione valuta, quando l'operazione è gestita sulle partite ora è attivo un nuovo parametro per gestire utili e perdite separatamente senza compensarli. **Attenzione! Questa modifica può impattare sui profili** (#TT01807/25) 
> - CO - chiusura infrannuale, nuovi campi per memorizzare la data creazione e l’utente arm di creazione. **Attenzione! Questa modifica può impattare sui profili** (#TT01918/25) 
> - MES - Corretto bug nel filtro date della form di stampa del Foglio di lavoro (#TT01928/25) 
> - WM - Corretto bug nell’export FSItem tramite webapi. Non  venivano esportati correttamente gli extradata delle varianti dell’articolo nel caso in cui il file fosse generato in Json (#TT01631/25) 
> - CRM - Workflow nei contatti crm - risolto avanzamento stato non funzionante in alcune casistiche (#TT01783/25) 
> - SH - Risoluzione errore in visualizzazione dashboard (#TT01540/25) 

### Patch 707.1-0028 - 10/04/2025

> - MES - Nel tab Materiali di Fluentis MES, sono state aggiunte le colonne priorità, unità di misura alternativa e quantità alternativa (#TT01344/25) 
> - WM - Corretto bug sul report di stampa Inventario a quantità valorizzato nel caso in cui si usasse il costo ultimo (#TT00966/25, #TT01668/25) 
> - FI - Revisione generazione automatica solleciti per gestione giorni negativi (#TT05205/24-#TT01644/25) 
> - SCS - Non è possibile cancellare articoli dai Listini di Conto lavoro se sono stati utilizzati all’interno dei documenti (#TT01569/25)
> - PM - calcolo costo attività nel SAL di progetto - cambiato criterio data. In base al range indicato in elaborazione SAL vengono inclusi tutti i documenti in base alla Data Attività e non più data inizio-fine (#TT01284/25) 
> - WMS - Corretto bug in ricevimento merci nel caso si confermasse un quantità parziale di un articolo (#TT01599/25) 
> - FI - Ricerca movimenti e Ricerca registrazioni contabili, aggiunta gestione filtri per extra-data (#TT01524/25) 
> - SD - Bloccata la possibilità di creazione del compenso percipiente se la liquidazione provvigioni ha totale zero. Creato nuovo messaggio di avviso utente per la mancata creazione quando la liquidazione è a zero (#TT01334/25) 
> - WM - Stampa valorizzazione assiemi - Risolto anomalia su script stampa (#TT01784/25) 
> - SH - Nella form di ricerca delle anagrafiche aggiunto campo per ricercare la vecchia ragione sociale storicizzata. **Attenzione! Questa modifica può impattare sui profili** (#TT01579/25) 
> - FI - Stampa liquidazione iva periodica - Corretto il calcolo della percentuale degli interessi (#TT01754/25) 
> - WM - Nelle registrazioni di magazzino, Sposta articolo, picking, conferma picking e gestione spunta, sono stati implementati i controlli per lo spostamento di un lotto prenotato. **Attenzione! Questa modifica può impattare sui profili** (#TT01620/25) 
> - MES - Implementato nelle risorse di produzione del MES il nuovo flag Importa tutte le fasi del gruppo. Se attivo, anche l'omonimo flag presente nell’help fasi del tab produzione del MES risulta attivo di default. In questo modo se l'utente seleziona una fase appartenente ad un gruppo e l'aggiunge, vengono aggiunte anche tutte le altre fasi appartenenti al gruppo (#TT01509/25) 
> - FI - ricalcolo centri di costo al variare manuale dei dati degli ammortamenti all’interno del cespite (#TT01610/25)
> - SCM - revisione contabilizzazione fatture da ricevere su bolle acquisto con articoli fittizi caricati su magazzini differenti (#TT01550/25) 
> - SCM - la contabilizzazione fatture da ricevere utilizza il prezzo netto di riga invece di calcolare (prezzo*qta)-sconti (#TT01612/25) 
> - CO - nei modelli di riclassificazione, per i nodi di tipo espressione, è stato aggiunto il tipo ‘percentuale’, utilizzato nella form di visualizzazione del risultato della riclassificazione per formattare il nodo. **Attenzione! Questa modifica può impattare sui profili** (#TT00914/25) 
> - SCM - Nella maschera di evasione degli ordini nei DDT di Acquisto è ora possibile visualizzare il campo Vostro riferimento (#TT01326/25)
> - SD - Nei DDT e nelle Fattura di Vendita create da Picking vengono ora riportate le righe di analitica (#TT01508/25) 
> - MS - Corretto bug sull’ordinamento delle righe delle fasi nella capacità dei centri di lavoro dopo aver eseguito la schedulazione a capacità finita (#TT01478/25) 
> - MS - In sequenza fasi top down grid è stata resa dinamica la seconda griglia; inoltre, inserendo una sequenza nella fase della prima griglia questa viene spostata direttamente nella seconda (#TT01692/25)
> - MS - Corretto bug in sequenza fasi inerente al pulsante Calcola tempo fase in base alla priorità (#TT01696/25) 
> - BI - Stampa cruscotti - Aggiuntà possibilità di poter stampare dai cruscotti i report utilizzando la versione TILE (#TT00614/25) 
> - SCM - Creazione automatica Ordini da RDA: risolto errore che applicava due volte gli sconti associati al fornitore nel caso di ripresa prezzi e listini dalla richiesta di acquisto (#TT01729/25)

### Patch 707.1-0027 - 03/04/2025  

> - ARM - revisione esportazione collezioni nella webapi dell’oggetto FSLedgerAccount (#TT01586/25) 
> - CO - Corretto bug nel calcolo costo che non leggeva correttamente il valore del listino fornitore di conto lavoro (#TT01080/25) 
> - CO - nella ripresa dati da produzione del Controlling, revisione gestione elaborazione tempi con opzione ‘Tempi ciclo’ (#TT01215/25)  
> - SD - Nelle Fatture di Vendita le righe di tipo note vengono inserite con il campo Imponibile non valorizzato (#TT00993/25) 
> - PM - risolto caso di mancata memorizzazione causale di magazzino e magazzino nelle righe materiali di un intervento (#TT01553/25) 
> - PM - Nel calendario generico di Fluentis, planner e wbs assegnazione risorse, introdotta evidenza giornate non lavorative colorando lo sfondo in rosso (#TT01402/25) 
> - WM - Creazione DDT/Fatture da picking: Se presente, il vettore inserito nel picking viene riportato nel DDT o nella fattura, altrimenti viene ripreso dall’ordine cliente o da anagrafica (#TT01430/25, #TT01449/25)
> - SH - WebApi Import/Export  - Fasi di lavorazione dei Prototipi - Rilascio della Web Api di Import/Export per le Fasi di lavorazione dei Prototipi (#TT01359/25) 
> - SH - WebApi Import/Export  - Prototipi - Rilascio della Web Api di Import/Export per i Prototipi (le Fasi di lavorazione sono escluse; è stata creata una WebApi dedicata) (#TT01575/24) 
> - MS - Risolto errore nella procedura di Rilascio Ordini Pianificati quando il flag per il rilascio degli ordini di produzione esecutivi era attivo (#TT01655/25) 
> - QY - Controllo articoli - Certificati di analisi - Sono state variate le condizioni che non permettevano la modifica dei "Valori multipli rilevati": il controllo non deve essere "Approvato"; nei “Parametri del controllo articoli” devono essere indicati: il flag di "Abilita il rilevamento multiplo valori" e, per il Tipo documento di origine del controllo, il flag della colonna "Mult." (#TT01461/25) 
> - PM - selezione cliente nella generazione nuovo progetto da modello - Se il cliente ha data di chiusura antecedente alla data nuovo progetto da modello, non verrà proposto nella ricerca (#TT01126/25) 
> - PM - bloccata generazione automatica interventi da attività senza cliente indicato (#TT01635/25) 
> - SD, WM - Nei documenti in cui è attivo il parametro dei Lotti obbligatori, l'importazione tramite Web API non consente di specificare una quantità lotto diversa dalla quantità articolo (#TT01298/25) 
> - SH - Risoluzione errore uscente eseguendo l’Apri form nei risultati della ricerca documenti (#TT00585/25)
> - SCS - Risolto errore che impediva la cancellazione multipla di articoli da un Listino di Conto lavoro (#TT01076/25) 
> - MES - Dichiarazioni di produzione nella soluzione MES - E’ stato considerato il parametro di “Stesso lotto per gli scarti articoli” presente nei “Parametri ordini di produzione” per la proposta dello stesso lotto o lotti distinti per le dichiarazioni di quantità prodotte e scartate (#TT01343/25) 
> - SD - modificato test al salvataggio fatture, per il nuovo tipo delle Autofatture TD29 (#TT01693/25) 
> - SCS - Ordini di Conto Lavoro: all’inserimento di un articolo in un ordine, il parametro 'Dati materiali proposti' verrà inizialmente impostato in base al valore predefinito nei Parametri di Conto Lavoro. Se modificato, per le righe successive sarà mantenuto il valore utilizzato nell’ultima riga inserita (#TT01458/25) 
> - WMS - Risolto problema in apertura della form conferma picking (#TT01325/25) 
> - CO - Corretto bug nel report Inventario a quantità valorizzato che non mostrava il costo ultimo dell’articolo (#TT00966/25) 
> - WM - In gestione UDC, corretto bug in fase di caricamento di una UDC con una causale di carico con in contro partita una di scarico, che generava delle movimentazioni di magazzino di contro partita vuote (#TT01435/25) 
> - MES - Corretto bug nella procedura di ricalcolo costi ordini di produzione presente nel filtro degli ordini di produzione (#TT01547/25) 
> - WM - In gestione UDC, corretto bug in fase di caricamento di una UDC con una causale di carico con in contro partita una di scarico, che generava delle movimentazioni di magazzino di contro partita vuote (#TT01435/25)

### Patch 707.1-0026 - 28/03/2025  
> - SD - corretto problema di visibilità nella stampa delle provvigioni maturate in presenza di fatture a zero create stornando acconti nati dalle partite di anticipo (#TT00783/25)  
> - SD - corretto problema di visibilità della formattazione delle date documento nella stampa delle provvigioni maturate quando la fattura aveva al suo interno due agenti, uno con tipo maturazione fattura messa, l’altro con pagamento avvenuto (#TT01134/25)  
> - PR - corretto errore di visualizzazione commissioni nella form Contabilizzazione accrediti (#Tesoreria) e mancata implementazione della contabilizzazione delle commissioni automatiche (presenti sulle righe da contabilizzare) (#TT01145/25)
> - FI - Implementata nel 2023 la procedura FT_VatFor418 - esiste già nel 2023 per l'acquisto FA_VatFor408 (#TT01089/25)  
> - SD: spedizioni- aggiunti destinatario e destinazione in testata spedizione. Aggiunto ordine di priorità degli stati. Stati resi visibili in riga e per tipo spedizione possibile impostare uno stato iniziale. Corretta proposta indirizzo del luogo di carico e del luogo di destinazione. 
Modifiche in ShippingState, ShippingType e nei moduli di spedizione che *possono avere un impatto su un profilo* (#TT04871/24)  
> - SH - Errore nell'aggiunta di un nuovo account per un partner (#TT01481/25) 
> - SD - calendario spedizioni - risolto caso per cui scorrendo oltre ad un certo numero di settimane precedenti si bloccava (#TT01383/25)   
> - WMS - corretto bug nella form di Ricevimento merci che non creava correttamente le righe dei DDT caricati (#TT01081/25)  
> - Corretto bug per sovrascrivere la funzione con l'editor di script. 
> - CO - revisione inserimento nuove righe nelle Tariffe standard dei centri aziendali del controlling (#TT01348/25)  
> - SD - Stampa scadenziario ordini clienti: corretto errore di visualizzazione delle quantità residue dopo la modifica della quantità articolo nel DDT di evasione dell’ordine cliente (#TT01459/25)  
> - SD - Calendario spedizioni - Documenti di riferimento mostrati nel popup di ogni spedizione - se presenti N occorrenze dello stesso documento corretto in modo da visualizzare il riferimento una volta sola (#TT01272/25)  
> - PR - in una nuova distinta di anticipo fatture, il cambio del tipo distinta aggiorna entrambi i sottoconti delle testata distinta (#TT01384/25)  
> - WM - corretto bug in visualizzazione giacenze inerente al filtro di colonna del campo numero progetto (#TT01554/25)  
> - SD - corretto bug in fase di creazione della fattura nel caso in cui una riga articolo avesse più righe lotti con lo stesso lotto (#TT01433/25)  
> - QY - Taratura Strumenti di Misura - Risolta l’anomalia di errata proposta dell’Esito in caso di tarature con richieste di valori negativi (#TT01104/25)  
> - PM - in caso di dichiarazione attività senza orari ma con il solo monte ore, bloccata con avviso creazione intervento automatica (#TT01457/25)  
> - SCM - Nei DDT di Acquisto è ora possibile inserire solo Unità di misura alternative che sono state precedentemente inserite nell’anagrafica dell’articolo. **Attenzione! Questa modifica può impattare sui profili** (#TT01067/25)  
> - WM - Implementata la barra di scorrimento verticale nel tab note dell’anagrafica articolo (#TT01514/25)  
> - WMS - In ricevimento merci, rimosso il messaggio di avviso relativo all’apertura della form di creazione UDC quando l’articolo non è gestito a UDC (#TT01530/25)  
> - WM - Nel filtro delle spedizioni implementata la possibilità di aggiungere le colonne inerenti al sito produttivo dall’object navigator e salvare il profilo. *Modifiche nel modulo di filtro delle spedizioni che possono avere un impatto su un profilo* (#TT00336/25)  
> - SD: aggiunta descrizione articolo nella griglia di dettaglio del groupage delle spedizioni. *Modifiche nel modulo di spedizione che possono avere un impatto su un profilo* (#TT00877/25)  
> - SH - Abilitati i filtra per extra data nella form di ricerca dei Dipendenti (#TT01524/25)  
> - PM - Wbs assegnazione risorse, risolto caso in cui non venivano assegnati correttamente gli orari (#TT01376/25)  
> - FI - Modifiche nella contabilità delle fatture di vendita del centro di costo (#TT00383/25) 
> - FI - Selezione del periodo per SAFT (#TT01563/25) *Modifiche nel modulo di dichiarazione SAFT che possono avere un impatto su un profilo*  
> - WM - In gestione prototipi, utilizzando il pulsante Esporta, ora vengono esportate nella distinta base tutte le righe di un articolo inserito nello stesso livello ma con priorità diverse (#TT01369/25)  
> - MS - Rilascio ordini pianificati - Ottimizzazione delle prestazioni (#TT01062/25)  
> - SD - Proposta Ubicazione Causale: risolto nel framework il mancato caricamento dell'ubicazione (in alcuni casi) della causale proposta nella prima riga documento 
Modifiche nei moduli SubcontractorDeliveryNote, SalesDeliveryNote, SalesInvoice, SalesOrder e Picking object che *possono avere un impatto su un profilo* (#TT00960/25)   
> - WMS - Migliorata la velocità nelle form Conferma picking e Gestione spunta. Inoltre, è stato risolto il problema relativo alla perdita del focus nel campo barcode dopo una lettura di un codice a barre (#TT01325/25-#TT01398/25) 

### Patch 707.1-0025 - 21/03/2025  
> - SD - Al momento dell’evasione degli Ordini Clienti in Fattura, le righe di tipo nota vengono ora riportate con il campo Imponibile non valorizzato (#TT01166/25)
> - WMS - In gestione spunta e conferma picking ora viene proposto da confermare il primo articolo del picking (#TT01091/25)
> - WMS - Coretto bug in gestione spunta e conferma picking che non caricava correttamente i dati dell’articolo se ne veniva letto uno diverso da quello caricato (#TT01097/25)
> - SD - Nelle Fatture di Vendita scaricate per cui è stato generato il documento Sdi le quantità e i prezzi degli articoli non sono più modificabili (#TT00881/25)
> - ARM - Correzione ItemNature per BusinessObjectInformation
> - WM - nuovo report RO - verifica valori FIFO
> - SD - Nella form di Dettaglio righe Ordini clienti è stata bloccata la possibilità di applicare un filtro sulla colonna Quantità residua - Modifiche nel modulo di dettaglio righe Ordini Clienti che possono avere un impatto su un profilo (#TT01000/25)
> - MES - Corretto bug nel calcolo delle quantità dei materiali delle dichiarazioni di produzione nel caso in cui il materiale avesse quantità fissa in distinta base (#TT01176/25)
> - MES - Ora le Causali di sospensione sono filtrate per Società per Divisione (#TT01351/25)
> - SCS - ordine conto lavoro, corretto errore controllo ubicazione nella riga materiale (#TT01002/25)
> - SCM - Corretto errore nella Modifica massiva degli Ordini fornitore che non aggiornava correttamente lo stato dell'ordine nel caso di evasione forzata (#TT01259/25)
> - SCM - Corretto errore negli Ordini Fornitore che non riportava il flag Prezzo manuale su tutte le righe quando si utilizzava il pulsante Suddividi quantità in più date consegna (#TT01035/25)
> - PM - Interventi - servizi , cambiato parametro nell’algoritmo dell’assegnazione prezzo. Ora è sempre abilitata la ricerca in tutti i listini predefiniti.
> - CO - nel report ‘Consolidato di progetto’, filtro per società sulla tendina ‘consolidato di commess’ (#TT01128/25)
> - FI - revisione calcolo ammortamento su categorie impostate sul conteggio giornaliero (#TT01271/25)
> - CO - Errore grammaticale from stampa riclassificazione (#TT01364/25)
> - FI - Stampa liquidazione iva annuale - Corretta anomalia che impediva la visualizzazione dei totali per codice iva (#TT00867/25)
> - SH - corretto errore data creazione conto contabilità creato da contatto (#TT01050/25)
> - MS - Corretto bug in pianificazione generale nel caso di impiego del flag Considera anche le alternative dei materiali (#TT01345/25)
> - WM - ripristinato valore in anagrafica articolo tab listino fornitori campo conto fornitore (#TT01233/25)
> - SH - WEB: Corretto il funzionamento del filtro di ricerca nella form delle Anagrafiche Articoli e Contatti (#TT01356/25)
> - WM - In visualizzazione giacenze, implementata la possibilità di filtrare nelle colonne utilizzando il carattere “%” (#TT00773/25)
> - PM - SAL progetto - gestito caso per cui in mancanza di date inizio-fine nella dichiarazione attività, l'elaborazione viene fatta sulla data attività principale (#TT01286/25)
> - Risolto bug sulla duplicazione dell’attività per impostare ItemNature su Clientnature
> - SCM - Nella form di Dettaglio righe Ordini fornitori è stata bloccata la possibilità di applicare un filtro sulla colonna Data documento evasione (#TT00786/25)  (*Modifica nei dettagli dell’Ordine Fornitore che può avere un impatto su un profilo*)
> - FI - revisione contabilizzazione chiusura/riapertura conti per caso di periodo senza costi o senza ricavi (#TT00308/25)
> - PM - calcolo SAL progetto - costi e ricavi fatture di vendita, costi fatture di acquisto - introdotto calcolo dei valori proporzionato su data competenza fattura e range date elaborazione SAL (#TT01289/25)
> - PM - duplica progetto - ora viene anche considerato il tipo intervento pianificato nella procedura di duplica (#TT01394/25)
> - PM - interventi - piano di fatturazione. Risolta anomalia in caso di cancellazione contemporanea del piano di fatturazione e del relativo servizio collegato senza salvare tra i due passaggi (#TT01382/25)
> - PM - attività con ora fine nel giorno successivo, gestita corretta suddivisione nelle righe servizi di un intervento per le ore relative ad una giornata e le ore relative alla giornata successiva (#TT01287/25)
> - PM - attività con ora fine nel giorno successivo, gestita corretta suddivisione nelle righe servizi di un intervento per le ore relative ad una giornata e le ore relative alla giornata successiva (#TT01287/25)
> - MES - Negli Ordini di produzione è stata data la possibilità di prenotare un lotto materiale, da un magazzino gestito ad ubicazione, senza doverla necessariamente specificare (#TT01056/25)
> - ARM - correzione per la modifica del tipo di espressione nella web API (#TT01454/25)
> - PM - L’ora di fine si resetta quando si utilizza il modulo di ricorrenza; correzioni per l’eliminazione di FSWorkReportService (#TT01376/25)
> - WM - Creazione DDT/Fatture da Picking: Vengono utilizzati per il raggruppamento i parametri di raggruppamento presenti tra i parametri di raggruppamento DDT e Fatture presente in Configurazione. I dati non ri raggruppamento vengono presi dall'anagrafica cliente mentre quelli di raggruppamento dal documento raggruppato (#TT01430/25 - #TT01299/25)
> - QY - Taratura strumenti - Alla creazione manuale (non pianificata) di una taratura strumento, viene ora riportato correttamente il “Tipo taratura” impostato nei “Parametri Taratura Strumenti” alla voce “Tipo taratura manuale”.
 (#TT01100/25)
> - CRM/CO/CPM/FI/PR/SH - disabilitato il filtro di griglia per colonne calcolate (#TT00793/25) Sono state apportate modifiche ai campi calcolati dei moduli: ContactFilterResults, ContactOpportunityFilterResults, AreaPosting, AreaProjectPosting, DuplicatePhysicalPosting, PeriodTypeRWFilterResults, PhysicalFlowRWFilterResults, PhysicalMovementByItemAndJobRWFilterResults, PhysicalPostingRWFilterResults, ReclassificationsCompDetail, RecordCostProfitTab, RecordProjectTab, AdjustmentRecordsCostTab, AdjustmentRecordsRevenueTab, ClosureModelListAccountFilterResults, ClosureModelListProjectFilterResults, ClosureValorizationFilterResults, ConsolidationListAccountFilterResults, ConsolidationListProjectFilterResults, CategoryRWFilterResults, TargetingRWFilterResults, VariableRWFilterResults, AccountCompensationTypeRWFilterResults, AdjustmentRecordsManagementTab, BankImportRWFilterResults, CertificationHold, CertificationHoldRWFilterResults, DeductionPaidRWFilterResults, EmploymentCostElementRWFilterResults, IntrastatTransactionNatureRWFilterResults, PostingCostProfitTab, PostingIntrastatTab, PostingProjectTab, ProfessionalCostCenter, AdvanceMaturityFilterResults, AutomaticDepreciationFilterResult, BankLoanFilterResults, EmployeeFilterResults, EmploymentCostElementFilterResults, FixedAssetDepreciationFilterResult, FixedAssetFilterResults, MaturityCashManagementFilterResults, MaturityFilterResults, MaturityFilterResultsSimple, ObjectiveDepreciationFilterResult, PostingCostCenterDefaultFilterResults, PostingLedgerViewAccountFilterResults, QuarterlyInvoiceCommunicationFilterResults, IntrastatSexies,PayrollResourceActivity, PayrollResourceActivityFilterResults, BasicCourseFilterResults, AdvancedTypesRWFilterResults, AdvanceManagementPresentationTab, BillsTypesRWFilterResults, CashFlow, CreditManagementRWFilterResult, AdvanceFilterResults, BillsTypesFilterResults, CreditManagementFilterResult, CustomerLastStatementFilterResults, ProimissoryListFilterResults, UnpaidFilterResults, AreaRWFilterResults, CityRWFilterResults, ContactAlternativeRWFilterResults, CountryRWFilterResults, GroupAccountRWFilterResults, ProvinceRWFilterResults, RegionRWFilterResults, CityFilterResults, CompanyFilterResults, NomenclatureFilterResults, ProvinceFilterResults, RegionFilterResults. *Il profilo può essere influenzato dai cambiamenti*
> - FI - tabella categorie cespiti, incrementata la dimensione del campo Descrizione categoria (#TT01428/25)
> - WM - Nella webapi di import ed export picking è stata implementata la possibilità di importare ed esportare i dettagli della spunta (#TT01142/25)
> - SH - Import excel - Revisione degli Import da excel: nuovo campo per suddividere l'import in blocchi di N elementi per poter migliorare le performance; nella configurazione dei parametri ora è possibilità definire che abbiano valore Null; controllo dei dati obbligatori in fase di validazione dei dati; validazione di campi obbligatori, se il campo obbligatorio (evidenziato in rosso) non è valorizzato appare un messaggio di errore; (#TT04900/24)

### Patch 707.1-0024 - 13/03/2025  
> - SD - Stampa Lista Fatture - corretta anomalia in ordinamento per numero (#TT01135/25)
> - FI - Stampa Lista Partite - corretta anomali che impediva la stampa (#TT01205/25)
> - PM - Ricerca attività - aggiunta gestione ricerca per data anche per le attività senza data inizio-fine con sola data principale (#TT00809/25)
> - Revisione campo ‘Codice fiscale sostituto subentrante’
> - Workflow - Corretta anomalia in fase di caricamento dati sulle tab (#TT01164/25)
> - MS - Corretto bug nel calcolo delle ore inizio e fine delle fasi nella procedura di schedulazione a capacità finita (#TT00820/25)
> - Nascondi il pulsante di conferma e allinea la validazione del login per la pagina delle impostazioni nel servizio Supervisor scheduler
> - FI - nelle scritture di assestamento, abilitazione della cancellazione da tastiera delle righe selezionate (#TT01093/25)
> - FI - revisione gestione rollback della procedura Ammortamenti fiscali (#TT01167/25)
> - WMS - Migliorato l’help lotti del WMS che ora visualizza i lotti filtrati per l’articolo selezionato.  (#TT01083/25)
> - WM Picking: Creazione DDT/Fattura - Sono stati tolti i parametri di raggruppamento nella procedura e sono stati uniformati alle procedure di raggruppamento che utilizzano i parametri di raggruppamento; in Parametri Area Vendita Raggruppamento DDT o Raggruppamento Fattura la procedura Creazione DDT/Fattura da Picking (#TT01315/25 - #TT01299/25)
> - WM - Stampa inventario - Modificato layout stampa inventario(#TT00658/25)
> - MES - Corretto il layout del report Foglio di lavoro presente nel filtro degli ordini di produzione (#TT01027/25)
> - SCS - Corretto errore nella registrazione di un Rientro di Conto lavoro che, in caso di rollback e successivo carico di un rientro valorizzato, non movimentava a magazzino gli articoli gestiti a lotti (#TT01040/25)
> - MES - Corretto bug nelle dichiarazioni di produzione. Nel caso in cui si crei un avanzamento con quantità zero e poi si vada a cambiare la quantità, ora viene mostrato il messaggio che chiede se ricalcolare o meno i materiali (#TT00374/25)
> - SCM - Corretto errore generico che si verificava in fase di caricamento automatico di una Fattura di Acquisto a magazzino (#TT00660/25)
> - FI - ottimizzazione procedure di creazione automatica intrastat, revisione gestione natura transazione per note di credito senza data riferimento fattura (#TT01061/25)
> - WM - bug fix per gestione prototipi
> - MS - added progress bar for release planned orders (#TT01062/25)
> - PR - nella form Controllo rimesse del modulo Rischio cliente, revisione gestione report di stampa (#TT01136/25)
> - FI - Registrazioni contabili: revisione del messaggio di avviso quando si apre una registrazione contabile che ha già la sua scheda cespiti aperta (#TT01023/25)

### Patch 707.1-0023 - 07/03/2025  
> - FI - Corretto problema del mancato riporto dei campi dl paese d’origine, paese di provenienza e provincia di destinazione negli elenchi intrastat. Corretto mancato riporto del campo modo trasporto nella stampa (#TT05326/24)
> - ARM - Busines Object Browser - fix filter on View/Table function names
> - CRM: data chiusura contatto - corretto funzionamento nei filtri di ricerca dei contatti (#TT00927/25)
> - FI - Stampa Certificazione Unica: Revisione descrizione del percipiente nel caso in cui si tratti di una persona giuridica (#TT01098/25)
> - FI - revisione creazione partite d’anticipo e partite da import excel (#TT01171/25)
> - Add ConnectionTimeout to BizLink Service
> - CO - nelle procedure di Creazione chiusura infrannuale, Contabilizzazione rimanenze, aggiornamento stato partite, allineamento tecnico per tracing procedure (#TT05604/24)
> - PM - Risolto caso in procedura Generazione interventi da attività con condizioni di raggruppamento - se impostato articolo in dichiarazione attività, questo non veniva considerato (#TT01170/25)
> - SCS - Corretto errore in fase di rilascio di un Ordine pianificato di Conto lavoro che riportava sull’articolo l’aliquota IVA del cliente e non del fornitore (#TT00959/25)
> - SCM - Nella procedura di Importazione prezzi fornitori, sono state corrette le intestazioni di colonna per 'Classe articolo' e 'Codice articolo', che erano invertite (#TT05100/24)"
> - PR - Risolto problema nei tempi di elaborazione di alcune tipologia di flusso finanziario nel cash flow, ad esempio RDA, migliorate le prestazioni generali nell'elaborazione del cashflow e dell'apertura delle maschere e implementata la barra di stato avanzamento elaborazione (#TT00408/25)
> - FI - revisione e ottimizzazione processo di rollback delle contabilizzazioni (#TT00647/25)
> - SD - Shipping Calendar implementations (#TT00735/25,#TT00734/25,#TT00733/25, #TT00456/25, #TT04936/24)
> - SD: Spedizioni - Introdotta data di fine validità in anagrafica autisti , che viene confrontata con la data del documento di spedizione. Sono di conseguenza filtrate anche le combo di selezione autisti (#TT04935/24)
> - WM - In fase di creazione DDT e fattura da un picking, è stata implementata la possibilità di raggruppare, nel DDT o nella fattura, le righe spuntate dello stesso articolo tramite il flag Raggruppa righe spuntate (#TT00481/25)
> - FI - Intrastat - Problema su gestione pesi inferiori a 1kg e Note di credito mese corrente (#TT01061/25)
> - ARM - DB Browser - fix filter on Views/Table Valued Functions
> - WM - Nelle spedizioni, in fase di creazione del picking non vengono più riportati anche tipi di riga diversi da tipi 1 e 5 (#TT01009/25)
> - SCM - Corretta la memorizzazione dei filtri impostati nella form Dettaglio righe ordini, che non venivano salvati correttamente nei profili. **Attenzione! Questa modifica può impattare sui profili** (#TT01063/25)
> - SCM - Corretto errore nel Carico di un DDT o di una Fattura di Acquisto, che non riportava il Fornitore nell’anagrafica lotto quando il codice lotto veniva modificato manualmente (#TT01124/25)

### Patch 707.1-0022 - 28/02/2025
> - FI - revisione creazione nuova Dichiarazione iva periodica (#TT00975/25)
> - FI - revisione filtro stampa liquidazione iva periodica con periodicità trimestrale e calcolo acconto trimestrale (#TT00866/25)
> - FI - Conto analitica con importo a zero in contabilizzazione fattura di vendita con righe omaggio senza rivalsa (#TT00316/25)
> - SCM - la contabilizzazione dall’interno della fattura di acquisto (il tab riepiloghi) ora imposta la data registrazione uguale alla data documento se questo è superiore alla data ultima registrazione del registro iva di riferimento, e imposta la data competenza rispetto alle impostazioni dei parametri utente (#TT04804/24)
> - SCM - Stampa Portafoglio ordini a quantità - Corretta visualizzazione di dettaglio fatture (#TT00937/25)
> - FI - Stampa Lista Partite - Corretto formato data in caso di raggruppamento per scadenza in dd/mm/yyyy (#TT00940/25)
> - SD - Stampe conai - Corretta anomalia in caso di salto pagina (#TT00952/25)
> - SD - Stampa Fattura di vendita immediata - Corretta anomalia sulla data in quanto in fase di export pdf non veniva esportata (#TT00984/25)
> - SCM - Corretto errore nella procedura di Valorizzazione DDT di Acquisto e di rientro, che talvolta generava un doppio movimento di magazzino per gli articoli gestiti a lotti (#TT00596/25)
> - SCM- Cambia layout per fatture di acquisto diChiusura documenti - filtra per ordine di essere correlato agli articoli(#TT00550/25)”
> - Arm - workflow - corretta anomalia sulla priorità (#TT00878/25)
> - FI - nella creazione manuale delle partite, revisione salvataggio per assegnazione prossimo numero libero (#TT00507/25)
> - SCM - Nei documenti di acquisto, quando il listino viene modificato manualmente, il prezzo viene aggiornato e proposto in base al nuovo listino (#TT00651/25)
> - FI - Compensi: risolto problema in variazione compensi con Enasarco (#TT00606/25)
> - SCM - Nella procedura di Duplica e manutenzione Listini fornitori l’arrotondamento viene ora applicato correttamente (#TT00642/25)
> - FI - Stampa liquidazione IVA annuale: risolto errore nella stampa della liquidazione IVA annuale quando veniva attivato il flag nei parametri ‘Memorizza il numero dell'ultima pagina’ (#TT00200/25)
> - PR/FI/CO/SH/ CPM/CRM - revisione filtri di griglia per disabilitare l’opzione su alcune colonne (#TT00793/25) Changes were made in calculated fields of forms CustomerLastStatementFilterResults, CreditManagementFilterResult, BillsTypesFilterResults, AdvanceFilterResults, CreditManagementRWFilterResult, BillsTypesRWFilterResults, PayrollResourceActivity, IntrastatSexies, QuarterlyInvoiceCommunicationFilterResults, ObjectiveDepreciationFilterResult, MaturityFilterResultsSimple, MaturityCashManagementFilterResults, FixedAssetFilterResults, FixedAssetDepreciationFilterResult, EmploymentCostElementFilterResults, EmployeeFilterResults, BankLoanFilterResults, AutomaticDepreciationFilterResult, AdvanceMaturityFilterResults, PostingIntrastatTab, IntrastatTransactionNatureRWFilterResults, EmploymentCostElementRWFilterResults, CertificationHoldRWFilterResults, CertificationHold, AccountCompensationTypeRWFilterResults, VariableRWFilterResults, TargetingRWFilterResults, CategoryRWFilterResults, ConsolidationListProjectFilterResults, ConsolidationListAccountFilterResults, ClosureValorizationFilterResults, ClosureModelListProjectFilterResults, ClosureModelListAccountFilterResults, PeriodTypeRWFilterResults, ContactOpportunityFilterResults, ContactFilterResults, NomenclatureFilterResults, ContactAlternativeRWFilterResults. **Attenzione! Questa modifica può impattare sui profili**
> - Ottimizzazione stampa “Brogliaccio di magazzino”
> - MES - Nelle dichiarazioni di produzione i costi dei materiali vengono spalmati solo sui prodotti finiti e non sui prodotti alternativi. Il costo dei prodotti alternativi viene assegnato in base al costo proposto della causale che li carica a magazzino (#TT00678/25)
> - WM - Corretto bug nell’help scarico lotti che non visualizzava correttamente i dati tra la griglia principale e quella per ubicazione (#TT00722/25)
> - MS - Corretto bug sul funzionamento del pulsante Rilascio ordini pianificati presente nella procedura MRP (#TT00837/25) (changed xamls: MrpDetailFilterResults, MrpDetailFilterWidget)
> - MES - Corretto il layout del report Foglio di lavoro presente nel filtro degli ordini di produzione (#TT01027/25)
> - SCM - Corretta la visualizzazione dei campi Classe articolo e Codice articolo nella procedura di Importazione da Prezzi fornitore (#TT00715/25) **Attenzione! Questa modifica può impattare sui profili**
> - WM - Corretto errore che non permetteva la modifica della quantità del padre in una Registrazione con contropartita e scarico distinta base nel caso di articoli gestiti a lotti (#TT01026/25)
> - MS - Corretto bug in sequenza fasi inerrente al pulsante Rilascio ordini pianificati di produzione (#TT01031/25)
> - WM - Corretto bug in distinta base legato al pulsante copia componente (#TT00438/25)
> - FI - revisione generazione file CU per carriage return finale errato (#TT00965/25)
> - FI - Unlimited digit number on currency adjustment procedure (#TT00991/25) Changes were made in exchange field of form CurrencyAdjustmentAccounting. **Attenzione! Questa modifica può impattare sui profili**
> - Modificata la stampa della comunicazione trimestrale iva, ordinamento dei periodi (#TT00981/25)
> - PM - risolta visualizzazione diagramma nei progetti, nel caso di fatture con righe non codificate (#TT00985/25)
> - SCS - Nei Rientri di Conto lavoro il prezzo dell’articolo viene ripreso dal Listino di Conto lavoro, se presente, altrimenti viene sempre proposto pari a zero (#TT00986/25)
> - SD - Ottimizzata la ricerca nelle form di Evasione ordini e DDT nei documenti di Vendita (#TT00797/25 and TT01016/25)
> - SCM and SD - Corretto errore in fase di Aggiornamento prezzi nella procedura di Duplica e Manutenzione Listini fornitori e Duplica e Manutenzione Listini di vendita (#TT01060/25)
> - ARM - Fix for Workflow (#TT01086/25)
> - FI - revisione gestione visualizzazione/memorizzazione/esportazione dati della Comunicazione iva periodica (lipe) nel caso in cui sia stato cancellato un periodo in dichiarazione iva periodica (#TT00981/25)

### Patch 707.1-0021 - 20/02/2025
> - Risolto bug nella generazione di codice in un algoritimo relativo alla sezione blockly
> - MES - Nelle dichiarazioni di produzione la proposta dei materiali viene fatta indipendente dalla quantità dichiarata (#TT04864/24)
> - SH - fix ExtraData widget in ItemCodifier (#TT00851/25)
> - SH - Nell’import dell’oggetto FSLedgerAccount, abilitati i setter sui campi dei codici Abi/Cab per creare la banca d’appoggio automaticamente (#TT00813/25)
> - SD - Nella Stampa Conai, l'Anno di Riferimento viene inserito in base ai filtri impostati (#TT00723/25)
> - ARM - Workflow - Corretta anomalia che generava documenti doppi in caso di azione automatica (#TT00333/25)
> - CO - nuova riclassificazione, visualizzazione del tipo saldo in griglia sottoconti (#TT00826/25)
> - FI - Stampa Enasarco - Revisione somma in stampa Enasarco (#TT00766/25)
> - SD - Nella Ricerca ordini, espandendo il dettaglio delle righe, vengono riportati Nostro e Vostro riferimento di testata (#TT00830/25)
> - SD - Nella Ricerca Offerte, la Tile standard 'Scadute' riporta le offerte non confermate e con data fine validità anteriore ad oggi (#TT00825/25)
> - FI - nelle stampe dei partitari, rivisto filtro ‘Mostra cauzioni’ (#TT00257/25)
> - SCM - Ottimizzata la cancellazione di molti articoli dai documenti di acquisto (#TT01963/24)

### Patch 707.1-0020 - 13/02/2025
> - CO - Ottimizzazione procedura chiusura infrannuale (#TT00699/25)
> - SD - stampa fattura accompagnatoria - risolta anomalia sul campo totale a pagare (#TT00672/25)
> - SCS - Negli Ordini di Conto lavoro, corretto errore nella proposta delle quantità dei materiali nel caso in cui il materiale fosse gestito con l’unità di misura alternativa nella Distinta base (#TT05226/24)
> - SCS - Se attivo nell’Ordine di Conto lavoro, il flag Prezzo manuale viene riportato anche nel Rientro creato mediante evasione da ordine (#TT05336/24)
> - SCM - La contabilizzazione fatture da ricevere ora esclude le bolle di acquisto con flag ‘Forzatamente valorizzate’ (#TT0558/25)
> - ARM - Workflow - Implementata la gestione dei dirtti nei workflow. Tre diritti parametrizzabili: Visualizza e Modifica sullo stato. Diritto sulla transizione.
 In caso venga impostato il diritto di visualizza sullo stato senza tale diritto non si vedrà lo stato nella tab del workflow.
In caso venga impostato il diritto di modifica sullo stato senza tale diritto si potrà vedere lo stato ma non si potranno modificare di stato i documenti di tale stato.
Nel caso venga impostato un diritto sulla transizione si potranno vedere i due stati collegati dalla transizione. Provando a eseguire la transizione senza tale diritto riceverò l’errore “L’utente non ha il diritto di modificare lo stato” 
 (#TT04844/24)
> -  WM - Nel caso in cui fosse effettuata una spunta parziale di un picking e creato il relativo ddt, ora con le successive spunte è possibile generare i successivi ddt senza problemi (#TT00689/25)
> - SD - Nel caso in cui una fattura venga generata con la procedura di Gestione partite d’anticipo avrà i Pagamenti con Imponibile, e nel relativo Storno le scadenze verranno calcolate (#TT00646/25)
> - CRM - Nel Visit Report viene riportato l'Agente principale inserito in anagrafica Cliente o Contatto CRM (#TT00713/25)
> - FI - revisione stampa liquidazione iva per la localizzazione serba, per problema in interfaccia browser (#TT00777/25)
> - FI - Revisione tendina dei centri di costo quando nel piano dei conti è indicato solo dimensione e categoria centro (#TT00489/25)
> - SH - Analisi Dispnibilità: Risolto errore filtro per Tipo Articolo se viene effettuata una chiamata custom (#TT00790/25)
> - MES - Corretto bug nella registrazione delle dichiarazioni di produzione (#TT00352/25)
> - MES - Corretto bug nelle dichiarazioni di produzione. Nel caso in cui si crei un avanzamento con quantità zero e poi si vada a cambiare la quantità, ora viene mostrato il messaggio che chiede se ricalcolare o meno i materiali (#TT00374/25)
> - WM - Corretto bug nel report Inventario a quantità valorizzato nel caso in cui venissero attivati il dettaglio per ubicazione e lotto (#TT00658/25)
> - SD - Negli Ordini clienti, lo sconto associato al cliente viene ora riportato correttamente su tutte le righe articolo inserite in seguito al salvataggio e alla riapertura del documento (#TT00779/25)
> - Crm - Calendario - risolto caso per cui modifiche ad appuntamento già esistente non venivano salvate (#TT00768/25)
> - SD - Gli Extra Data inseriti nel Picking vengono trasferiti nella Testata del DDT che lo evade, se in rapporto 1 a 1 (#TT00353/25)
> - FI - Nella form di ricerca Partite, disabilitate le opzioni di filtro e di ordinamento nel campo calcolato ‘Stato partita’ (#TT00750/25)
> - SCS - Negli Ordini di Conto lavoro è ora possibile inserire descrizioni articolo con più righe (#TT05526/24)
> - PM - risolto caso di errore in procedura di rollback di Creazione interventi da Attività (#TT05370/24)
> - MS - Pianificazione generale - Applicazione errata del lotto economico (#TT00179/25)
> - CRM - La Proposta dati nel Contatto CRM non popola con l'Iso Code il Codice Fiscale (#TT00537/25)

### Patch 707.1-0019 - 06/02/2025
> - WMS - Nella form gestione spunta vengono visualizzati correttamente tutti i decimali nel campo quantità (#TT00208/25)
> - SH - Nella procedura di Duplica Articoli, la Data di Inserimento del nuovo articolo viene ora impostata correttamente alla data corrente (#TT00515/25)
> - MS - corretta la procedura di Generazione flusso nella form di Generazione commesse di produzione che proponeva dei parametri errati nella schedulazione (#TT00528/25)
> - SD - Proposta Spese/Sconti/Maggiorazioni: Nel flusso di evasione e valorizzazione dei documenti le Spese/Sconti/Maggiorazioni di tipo "Varie" vengono riprese dal documento di origine e inserite nel documento di destinazione solo nel caso di lavorazione di 1 documento di origine che crea 1 documento di destinazione, nel caso di raggruppamenti dei documenti di origine  le Spese/Sconti/Maggiorazioni di tipo "Varie"  vengono riprese dall'anagrafica cliente del documento di destinazione (#TT00417/25)
> - SCM - Corretto errore in fase di Valorizzazione congiunta di DDT di Acquisto e di Rientro mediante l’apposita procedura (#TT00595/25)
> - MES - Corretto bug inerente all’help lotti dei materiali negli ordini di produzione, il quale non proponeva correttamente la quantità selezionata per ubicazione in alcuni casi (#TT05597/24)
- SD - La creazione file Sdi non valorizza più il tag 'GiorniTerminiPagamento' quando il valore è negativo (#TT00601/25)
- MS - Corretto bug in Pianificazione generale che non generava gli ordini pianificati correttamente con flag Considera disponibilità al primo livello attivo (#TT00230/25)
> - WM - Corretti bug nella procedura di valorizzazione magazzino inerenti alla chiusura con UDC (#TT00535/25)
> - WM- Corretto bug nella procedura di calcolo costi che in alcuni casi generava un exception (#TT00231/25)
> - WM - Corretto errore nella procedura di Calcolo Costi che in alcuni casi resettava il valore del costo ultimo elaborato (#TT05527/24)
> - SD - Risolto errore nei DDT di Vendita che faceva scomparire le informazioni del tab Dati Articolo alla creazione di un profilo personalizzato (#TT00544/25)
> - WM - Ora quando viene inserita una nuova variante nel relativo tab dell'anagrafica articolo, i parametri MRP di quell'articolo/variante verranno creati copiandoli dai parametri MRP dell'articolo neutro (#TT00575/25)
> - WM - Corretto bug nel calcolo del costo proposto dell'articolo nei movimenti di magazzino con contropartita, nel caso in cui fosse effettuato utilizzando una causale di scarico (con il flag distinta base attivo) e in contro partita una causale di carico (#TT00393/25)
> - Import attività progetto da excel (#TT05598/24)
> - Risolto problema con la gestione delle AssociatedProperty e della lentezza nell’apertura del parser WebApi BizLink
> - PM - WEB Parametri per operatore - corretta visibilità campo Progetto, che era presente ma non visibile (#TT00590/25)
> - MS - Migliorata la generazione delle commesse di produzione da Sottoscorta per garantire il corretto funzionamento anche con molte righe (#TT00572/25)
> - PM - Risolto caso per cui se utente in uso ha diversi ruoli entrambi configurati nei permessi utente impostati in testata progetto, si verificava un'anomalia (#TT05350/24)
> - SD - Nella Creazione di DDT e Fatture di Vendita da Picking con spunta, i pesi degli articoli, se presenti, vengono ora riportati nei documenti generati (#TT00510/25)
> - SCM - Note articole to omit on purchase invoice accounting (#TT00688/25)
> - MS - Corretto problema nel filtro articolo della generazione commesse di produzione (#TT00597/25)
> - FI - la creazione della fattura di anticipi, dalla gestione partite d’anticipo, nel caso di selezione multipla ora crea una scadenza per ogni partita (#TT00631/25)
> - WM - Implementato in analisi disponibilità i riferimenti all’ordine cliente presenti nei campi Ordine cliente collegato e Quantità ordine cliente (#TT00124/25)
> - WM - Corretto bug nelle liste inventariali che non agganciavano correttamente le quantità nel caso in cui venisse indicato progetto e WBS (#TT00054/25)

### Patch 707.1-0018 - 31/01/2025
> - FI - Stampa lettere di sollecito - Risolta anomalia di arrotondamento sui valori monetari (#TT00361/25)
> - SCM - Documenti acquisto in entrata: Risolto errore che si verificava durante l'impostazione del filtro sulla data dell'ultimo evento (#TT00245/25)
> - SD: Offerte multilivello - conversione in progetto. Corretto caso per cui i Giorni assegnati nel progetto non venivano calcolati contestualmente alla conversione da offerta (#TT00206/25)
> - SCS - L’ubicazione inserita nella Mappa ubicazioni per articolo viene ora riportata anche negli Ordini e nei Rientri di Conto lavoro (#TT00154/25)
> - Sh - Noticeboard/Bacheca - Unificata visualizzazione tra wpf e versione web della bacheca (#TT04205/24)
> - CO - la stampa del consolidato di progetto consente ora di filtrare i dati per parte del codice del centro di progetto, tramite l’uso della percentuale (#TT00394/25)
> - WM - In fase di Trasferimento articoli nelle spedizioni, ora viene proposta correttamente la quantità residua sugli articoli parzialmente evasi (#TT00402/25)
> - Caricamento NIR - risolvere il problema quando la registrazione ha contrapartita di carico - proporre lotti(#TT00472/25)
> - WM - Facendo click con il pulsante destro del mouse su un articolo e selezionando visualizza giacenze, la  visualizzazione giacenze si apre con il codice articolo già filtrato (#TT00102/25)
> - WM - Articolo - nel campo unità di misura del tab fornitore preferenziale, i valori accettati sono limitati a quelli inseriti nel tab um alternative (05610/24)
> - FI - la contabilizzazione degli assestamenti ora valorizza nei centri di costo il campo della divisione (#TT00314/25)
> - FI - la contabilizzazione automatica degli storni fatture da ricevere ora gestisce i range di date competenza dall’operazione di origine (#TT00309/25)
> - FI - la creazione delle righe iva da movimento cespite ora imposta il periodo di competenza iva coerentemente con la data competenza iva (#TT00229/25)
> - PM - valorizzazione interventi - corretto caso per cui veniva assegnata dichiarazione d’intento anche se la fattura era di tipo proforma (#TT00439/25)
> - SD: Offerte gerarchiche, nel caso di cambio articolo in riga offerta già esistente, il prezzo viene proposto secondo procedura standard ed i flag di calcolo prezzo da risorse, materiali e prototipo vengono disabilitati (#TT00499/25)
> - Solved bug to view Locations on Xamarin part
> - MES - Corretto bug nelle dichiarazioni di produzione, che si verificava nel caso in cui fosse inserita una quantità scartata nella riga del materiale e questa quantità modificava la quantità consumata del materiale stesso (#TT00513/25)
> - Inserito controllo che impedisce la modifica della quantità di una riga progetto a 0 se già evasa (#TT00212/25)
> - WMS - Form di Ricevimento merci nel WMS. Ora cliccando su una riga già confermata (con il campo quantità vuoto, altrimenti crea una nuova riga) e premendo il pulsante “Conferma” è possibile rientrare nella form di gestione UDC con i dati precedentemente caricati e modificarli (#TT05491/24)
> - MS - Corretti bug nella procedura di schedulazione a capacità finita che creavano una discrepanza tra le date indicate nelle fasi e quanto riportato nel grafico sottostante, inoltre corretto anche il calcolo della data ora fine delle singole fasi (#TT00325/25 - #TT04638/24)
> - FI - nella creazione intra da fatture (acquisto o vendita), reso visibile la sezione di destinazione (#TT00344/25)
> - MS - Corretta la procedura MRP che generava ordini pianificati per articoli non validi nella distinta base (#TT05478/24 and #TT00376/25)
> - FI - Stampa liquidazione iva periodica - Rivisto il calcolo degli interessi derivanti da liquidazioni iva trimestrali (#TT00302/25)
> - MS - Corretto bug in rilascio ordini pianificati di acquisto che generava un errore nel caso in cui l’articolo avesse zero come multiplo del lotto economico (#TT00522/25)
> - FI - nel modulo intrastat, revisione gestione maschera Associazione articolo vendita (#TT00477/25)
> - SH - Risolto errore uscente al salvataggio dell'allegato dal foglio di stile del Registro dei Documenti SDI (#TT05495/24)
> - SCS - Gli Ordini di Conto lavoro forzatamente evasi non sono più visibili tra i rientri previsti (#TT00306/25)
> - SCM - Corretto errore che non permetteva la modifica del campo Ora nel tab Trasporto dei DDT di Acquisto (#TT00454/25)
> - SCS - Negli Ordini di Conto lavoro il pulsante Salva non è più attivo alla prima apertura del documento, ma si attiva solo a seguito di modifiche (#TT00468/25)
> - MS - Corretto bug nella procedura MRP che non generava gli ordini pianificati correttamente nel caso in cui in distinta base ci fosse il flag per la quantità fissa dell'articolo padre (#TT00169/25)
> - SD - Il Conai viene proposto anche se il DDT proviene da Picking con Articoli spuntati (#TT00407/25)
> - SCM - riordina filtri nella creazione della fattura di acquisto da sdi(#TT00550/25)
> - SH - Abilitato il parametro generale CurrentObjectId nelle SQL Query (#TT04078/24)

### Patch 707.1-0017 - 23/01/2025
> - Fi - esclusione fatture proforma da stampa di controllo dettagliata delle dichiarazioni di intento
> - CRM - Risolto bug di creazione script in un workflow con oggetto CRM 
> - QY - Controllo articoli - Nel Controllo articoli è stato aggiunto un nuovo pulsante "Aggiungi Piano di controllo".Questo pulsante permette, tramite un help di accodare nuove "Prove pianificate", provenienti da "Piani di controllo" diversi rispetto a quello proposto.Per ogni prova aggiunta è stato riportato il riferimento al "Piano di controllo" di origine come nuova colonna "Riferimento prova pianificata" (#TT03755/24) 
> - MES - Corretto bug nella procedura Completamento dati ordine degli ordini di produzione e pianificati; inoltre, corretto anche l’inserimento manuale di una fase che in alcuni casi non convertiva il tempo in maniera corretta (#TT04815/24)
> - SH - revisione gestione attivazione flag in anagrafiche clienti/fornitori (#TT02479/23)
> - SD - Corretto errore grammaticale (da 'sequenti' a 'seguenti') uscente nel messaggio di avviso di presenza articoli con importo di riga zero nella procedura di Creazione da DDT (#TT00241/25)
> - FI - revisione gestione modifica chiusura partite con commissioni collegate. Introduzione blocchi al ricalcolo o modifica per pagamenti associati a commissioni liquidate (#TT00202/25, #TT05082/24)
> - FI - gestione assestamento form issues (#TT04549/24)
> - SD - Risolti vari problemi sulle Tile (#TT00029/25)
> - SCM, SCS - Le numerazioni con periodo 'Nessuno' non vengono più resettate a inizio anno; la numerazione dei documenti nel nuovo anno partirà dal numero maggiore inserito nell'anno precedente (#TT00020/25)
> - Ottimizzata la visualizzazione per magazzino 2D/3D
> - SD - Le numerazioni con periodo 'Nessuno' non vengono più resettate all'inizio dell'anno; la numerazione dei documenti nel nuovo anno partirà dal numero più alto registrato nel periodo precedente (#TT00000/25)
> - MES - Corretto bug in fase di registrazione delle segnalazioni di produzione nel caso di una fase intermedia successiva ad una fase esterna (#TT05515/24)
> - MS - In fase di creazione delle commesse dall’ordine cliente, l’unità di misura alternativa che viene ereditata nella commessa dall’ordine cliente (sempre se questa è tra quelle indicate nel tab UM alternative dell’anagrafica dell’articolo)(#TT05068/24)
> - FI - revisione arrotondamenti centri di profitto nelle contabilizzazioni (#TT00186/25)
> - SCM - Risoluzione dell'errore che impediva la Valorizzazione di un DDT di acquisto di natura Reso, a seguito di un precedente Rollback della procedura (#TT00052/25)
> - WM - fix verifica giacenza per ogni scarico tra data scarico e data corente (#TT02878/23)
> - FI - gestione parametro di localizzazione ‘DF-AllowDeleteMaturities’ (#TT05467/24)
> - FI - nella stampa del libro giornale è stato aggiunto un flag di ‘Ristampa’ che rende editabili i valori di partenza da utilizzare nel report (#TT00243/25)
> - CRM - Rimozione della sovrascrittura del campo Nome all'inserimento dell'Operatore in un Riferimento di un Contatto CRM (#TT05345/24)
> - WM - Corretto bug nella procedura di export FSGetItemsAvailability tramite WebApi che non esportava correttamente alcuni valori (#TT00263/25)
> - SD - Corretto errore che talvolta non permetteva l’evasione di un Ordine cliente in Fattura, qualora fosse abilitato il flag Proposta lotti nei Parametri di Evasione della Fattura di Vendita (#TT00228/25)
> - WMS - Form di Ricevimento merci nel WMS. Ora cliccando su una riga già confermata (con il campo quantità vuoto, altrimenti crea una nuova riga) e premendo il pulsante “Conferma” è possibile rientrare nella form di gestione UDC con i dati precedentemente caricati e modificarli (#TT05491/24)
> - CRM: WEB risolto caso di campi non ben visibili nei contatti crm in presenza di molte righe di note attività; caso analogo risolto nelle campagne marketing in presenza di molte righe di contatti assegnati (#TT00266/25)
> - WM - Corretto bug nella rollback della procedura Scarico da spunta (#TT00286/25)
> - PM - risolto caso per cui totale ore attività non venivano conteggiate correttamente (#TT05258/24)
> - SCS - Corretto errore nella registrazione dei Rientri di Conto lavoro che creava lotti non vendibili (#TT00240/25)
> - SD - Correzione della non proposta dello Sconto finale nelle righe articolo degli ordini, quando era presente uno sconto con origine 'Gestione prezzi di vendita' (#TT05365/24)
> - MS - Ora la data di consegna proposta negli ordini pianificati nati da articoli gestiti a scorta tramite la procedura MRP tiene conto correttamente del lead time di approvvigionamento.
> - SD - Abilitazione della gestione di pesi totali e colli nelle Web API (#TT00321/25)
> - CRM - Risolta eccezione uscente all’invio di una Newsletter (#TT05511/24)
> - SD - Abilitati i filtri di colonna nella maschera ‘Dettaglio righe ordini’ per le colonne che non lo prevedevano (#TT04942/24)
> - FI - Risolti bug sull'iva con flag 'calcola acconto' (#TT00414/25)
> - FI - Revisione creazione file F24, se non è impostato un connettore allora si usa il folder impostato nella form (#TT05204/24)
> - FI - Centri di costo nella contabilizzazione fatture - miglioramenti sulla parte rumena (#TT00383/25)
> - SH - Vietato il drag and drop di Extra Data nelle griglie che non lo supportano (#TT04708/24)


### Patch 707.1-0016 - 16/01/2025
> - MS - In generazione commesse di produzione introdotti miglioramenti nel calcolo e nell’ordinamento delle righe degli articoli (#TT05568/24)
> - FI - Elaborazione cedolini - risolto messaggio bloccante per il mese di dicembre (#TT00093/25)
> - CO - nelle chiusure infrannuali, le procedure Scritture di rettifica, Scritture di integrazione e Contabilizzazione rimanenze non verificano più se i conti soggetti sono scaduti o no (#TT05145/24)
> - PM - in duplica interventi, se presente flag stampato = true, nell'intervento duplicato viene ripristinato ad = false (#TT05430/24)
> - SD - Correzione errore uscente al salvataggio di un documento di vendita con articoli inseriti tramite Barcode (#TT00061/25)
> - SCM - In Ordini, DDT e Fatture di Acquisto è ora possibile inserire descrizioni articolo con più righe (#TT05526/24)
> - SH - Corretto errore nel Context Panel degli Ordini Clienti che non visualizzava la disponibilità degli articoli (#TT05382/24)
> - WMS - In Ricevimento merci migliorato il funzionamento del campo codice barcode (#TT05311/24)
> - Combobox Sdi - risolvere problema: “dopo l'avvio di una transizione non viene svuotato”(#TT05312/24)
> - FI - stampa contabile sottoconti - Risolta anomalia che impediva l’apertura del report dal Ribbon Report Designer (#TT05607/24)
> - SCM - Importazione file XML: Rivista la codifica del file XML per l'importazione dai documenti di acquisto in entrata (#TT00043/25)
> - FI - revisione contabilizzazione compensi per gestione compensi occasionali senza iva (#TT05321/24)
> - MES - In dichiarazioni di produzione, aggiunto un controllo sul pulsante Registrazioni materiali per non movimentare i materiali con il flag Movimentabile (in distinta base) disabilitato (#TT00002/25)
> - WM - Corretto errore nelle Registrazioni di magazzino manuali che applicava alla Quantità Movimento il numero di cifre decimali della Quantità Gestionale (#TT00040/25)
> - WM - Corretto bug nella procedura di Modifica componenti della distinta base nel caso in cui fosse utilizzata l’opzione Annullamento (#TT00017/25)
> - MES - Corretto bug nelle import delle dichiarazioni di produzione tramite webapi. Non veniva inserito correttamente il lotto dell'articolo prodotto se questo fosse inserito nel campo lotto della testata della segnalazione (#TT00044/25)
> - Sh - Trasformation FullTextFiscalDescription - Modifica trasformation in modo che funzioni in base alla lingua della società (#TT00176/25)
> - PM - WEBAPI importazione dichiarazioni attività, migliorata efficienza chiamate, che nel caso di chiamate frequenti causava il timeout (#TT05487/24)
> - SH - Corretto errore nella griglia di dettaglio dell'Analisi Disponibilità, che non riportava correttamente le date quando derivavano da una commessa con più righe dello stesso articolo, ma diverse date richiesta (#TT05364/24)
> - SH - rimozione degli Extra Data obsoleti in colonna dalla griglia salvata con profilo, se l'Extra Data è stato cancellato (#TT00149/25)
> - SH - Modulo di filtro del gestore documenti - Correzione del messaggio di eccezione durante l'eliminazione con diritti (#TT05557/24)
> - ARM - Consentire l'estensione di più oggetti standard collegati alla stessa tabella (#TT05480/24)
> - CRM - al salvataggio dell’anagrafica, se i parametri CRM sono attivi, viene salvato il contatto anche in CRM con i riferimenti. In caso di modifica dell’anagrafica o ai riferimenti, si allinea in automatico anche il contatto crm ed i relativi riferimenti (#TT05555/24)
> - PM - WEB - assegnazione wbs nei servizi di un intervento, corretto caso in presenza di righe multiple perdeva il riferimento al progetto in inserimento (#TT05023/24)
> - SH - Abilitato il filtro di colonna per gli Extra Data booleani, nelle griglie di risultato filtrate con Extra Data (#TT05143/24)
> - PM - Interventi - assegnazione progetti in riga servizio, risolto caso per cui non funzionava al primo tentativo (#TT05379/24)
> - WMS - In Ricevimento merci implementata la possibilità di inserire un numero lotto manualmente (#TT00009/25)
> - SD - Revisione gestione file Sdi per fatture con prezzo ivato e sconti applicati (#TT00204/25)
> - SD - Miglioramento dello scroll della maschera nell'inserimento dei campi nei tab della griglia Articoli dei documenti. **Attenzione! Questa modifica può impattare sui profili** (#TT00183/25)
> - SD - Corretto errore che veniva generato in fase di creazione automatica liquidazione agenti, quando la liquidazione conteneva il residuo di partite parzialmente pagate già incluse in una liquidazione precedente (#TT00138/25)
> - SCS - WEBAPI Rientri Conto Lavoro: corretta importazione Rientri di conto lavoro quando viene utilizzata la Unità di Misura Alternativa (#TT05109/24)
> - FI - revisione calcolo ammortamenti su categorie con flag ‘Incrementale’ (#TT00113/25)
> - SD - Cambiamenti per il salvataggio delle customizzazioni (#TT0029/25)
> - WM - Corretto bug nella procedura di Sottoscorta (#TT05117/24)
> - SH - Extradata - Correzione bug quando è presente lo stereotipo con il flag Nascondi valore predefinito (#TT00112/25)
> - SH - Extradata - Aggiornamento del widget di raccolta Extradata per considerare il flag di visualizzazione (#TT04797/24) 

### Patch 707.1-0015 - 09/01/2025
> - MS - Corretto bug in schedulazione a capacità finita che non generava correttamente l’occupazione degli ordini con il flag tassativo attivo (#TT05445/24)
> - MES - Corretto bug nelle segnalazioni di produzione che chiedeva di ricalcolare i materiali consumati anche quando veniva cambiata la data delle dichiarazione (#TT05184/24)
> - WMS - Corretto bug nella form Inventario che generava la lista inventariale con i numeri riga errati (#TT05581/24)
> - revisione gestione file di controllo fatture Sdi in entrata
> - SCM - Se nell’anagrafica fornitore è stato inserito un Vettore di default, questo sarà riportato anche negli Ordini di acquisto generati da RDA (#TT05456/24)
> - MES - Corretto problema nel tab materiali del MES che non inseriva correttamente l’ubicazione del lotto del materiale in automatico (#TT05602/24)
> - WM - ottimizzazione elaborazione Inventario a quantità valorizzato e Contabilizzazione rimanenze (#TT005604/24)
> - SCM - Corretto errore nella procedura di Creazione automatica ordini che si verificava selezionando il parametro “Fornitore con miglior condizione di pagamento” (#TT05575/24)
> - SCM - Corretto errore nella procedura Carico Fatture di Acquisto in Magazzino che non eliminava la riga contenente i dettagli dell'operazione a seguito del ripristino del carico (#TT05501/24)
> - MS - Ora con la generazione automatica del flusso di produzione attiva, se nell'ordine cliente è indicata la versione della distinta base quell'artciolo sarà creato con quella versione indipendentemente da quale sia quella di default (#TT05560/24)
> - SD - Fatturazione Elettronica: Tag 2.1.3 DatiContratto, è stato creato un nuovo parametro globale “SD_IsSalesInvoiceItemProjectLinkedToContractTagXML” che se attivato pemette di riportare i dati progetto delle singole righe fattura come dati del tag 2.1.3 DatiContratto.
> - (#TT05419/24)
> - SH - Nuovo cliente: La Proposta ExtraData riporta solo gli extra data settati nella società che hanno l'attivazione all'oggetto FSContactCustomerSupplierAccount (#TT05547/24)
> - CO - nella creazione del consolidato di progetto, inserimento messaggi di avviso sulla mancata individuazione del centro di commessa (#TT05550/24)
> - FI - Stampa Scadenziario clienti fornitori - corretta anomalia in caso di raggruppamento per ragione sociale (#TT05147/24)
> - SD - Corretto errore nella stampa DDT di Vendita che si verificava in presenza di righe articolo non codificate o righe note (#TT00049/25)
> - WM - Nelle registrazioni di magazzino, propone la corretta data registrazione quando la data inizio periodo o la data ultima chiusura (indicate nei parametri iniziali di magazzino) sono nel futuro (#TT04502/24)
> - WMS - In Gestione spunta corretti bug relativamente al pulsante annulla e al calcolo della giacenza nel caso in cui sia letto il barcode di un articolo comprensivo del lotto e questo fosse già inserito in interfaccia (#TT05539/24)
> - SD - Report CMR - Aggiunti campi in stampa: mittente - trasportatore - numero colli - tipo imballaggi - numero statistico (#TT04637/24)
> - Considera un oggetto personalizzato quando gestisci l'espressione in schede aggiuntive (#TT05002/24)
> - FI - la creazione automatica solleciti gestisce ora la possibilità di creare un ‘sollecito’ di avviso scadenza, tramite la definizione di giorni ritardo negativi (#TT05205/24)
> - FI - nelle registrazioni di pagamento con divisa estera in testata, revisione gestione totali in valuta per considerare anche righe manuali nella stessa divisa (#TT05254/24)
> - SD - Listini Vendita - Procedure - Duplica e Manutenzione Listini: risolto exception nella ricerca di righe listino con quantità a 0. Attenzione: nelle righe listino la quantità può essere impostata a 0 ma viene comunque considerata come fosse 1 (#TT00070/25)
> - SD - Corretta duplicazione dei Vettori nel DDT creato da Picking proveniente da Ordine, nel caso in cui il Cliente avesse già un Vettore predefinito in anagrafica (#TT00069/25)
> - WMS - In Conferma picking, ora la spunta di un articolo riporta correttamente anche le informazioni dell’unità di misura alternativa (#TT00056/25)
> - Visualizzazione 2D e 3D delle Ubicazioni (#TT04155/24)

### Patch 707.1-0014 - 20/12/2024
> - WMS - Implementata la logica per le funzioni di Gestione spunta e Conferma picking. Ora se alla riga picking sono associati due o più lotti vengono proposte le quantità corrette da confermare per ciascun lotto (#TT05397/24)
> - WMS - In Gestione spunta, il focus si sposta nella form delle UDC solo dopo aver evaso completamente tutti gli articoli (#TT05313/24)
> - FI - revisione esportazione file per flag ‘Esportazioni’ impostato nelle righe e non in testata. All’impostazione del flag ‘dettagli del file’, ora nella riga il link all’anagrafica contatto non viene più resettato (#TT05510/24)
> - CO - nella form delle ‘Scritture di rettifica’, sistemazione della visualizzazione dei codici dei conti di rettifica in griglia (#TT05464/24)
> - WMS - In Rettifica articolo sono visibili gli articoli con giacenza diversa da zero (positivi o negativi) (#TT05129/24)
> - FI - revisione campo ‘Modo trasporto’ in stampa del modello Intra2-Bis

### Patch 707.1-0013 - 18/12/2024
> - FI - la stampa definitiva della liquidazione iva periodica ora memorizza il saldo a credito nel campo del credito precedente della form di Dichiarazione iva periodica, non più in quello delle Variazioni iva periodo precedente (#TT03694/24)
> - FI - problemi in fase di annullamento stampa definitiva liquidazione (#TT04859/24)
> - MS - In Generazione commesse di produzione, implementata la possibilità di trascinare dall’object navigator il campo relativo alla caratteristica del tab generalità dell’anagrafica articoli (#TT05371/24)
> - WM - Nel picking, creato con la procedura evasione da ordini,  vengono agganciati i lotti con logica FIFO o data scadenza anche se l’ubicazione non è indicata nella riga dell’articolo all’interno del picking (#TT05388/24)
> - SD - Stampa DDT - Corretta anomalia in quanto il campo calcolato CalcCustomerDescription non teneva in considerazione la variante (#TT05368/24)
> - SD - La Fatturazione riepilogativa può essere impostata anche per i clienti che hanno lo stesso Sottoconto di Fatturazione (#TT05284/24)
> - SCM - Risoluzione errore in fase di Update quantità articoli ordine/DDT con Web API, che richiedeva l’inserimento dell’unità di misura (#TT05432/24)
> - SD - Corretto errore generico che talvolta compariva durante l’inserimento degli articoli nei documenti (#TT05366/24)
> - SH - corretto errore calcolo livello distinta base nell’analisi disponibilità (#TT05376/24)
> - SCM, SCS - Corretto errore generico che talvolta compariva durante l’inserimento degli articoli nei documenti (#TT05392/24)
> - WMS - Ottimizzata e migliorata la form di Ricevimento merci nel WMS. Inoltre, ora cliccando su una riga già confermata (con il campo quantità vuoto, altrimenti crea una nuova riga) e premendo il pulsante “Conferma + stampa” è possibile rientrare nella form delle etichette con i dati precedentemente caricati e modificarli (#TT05292/24)
> - SD - Implementata l’importazione Web API con lotti per ordini, ddt di vendita, fatture, picking, ddt di consegna (#TT05354/24)
> - WM - Corretto bug in fase di inserimento di nuovi articoli utilizzando il tasto “Salva e Nuovo” (#TT05386/24)
> - SD - L’importazione Web API degli ordini considera il flag ‘Generazione commessa di produzione’, e se presente nel Tipo ordine, genera la commessa (#TT05455/24)
> - MS - Corretto bug in capacità centri di lavoro inerente alla procedure di cambio date (#TT05196/24)
> - SD: offerte gerarchiche, gestita casistica che cambiava posizione ad articoli da cui veniva generato un prototipo (#TT05451/24)
> - WM - Migliorato il filtro dell’ help articoli movimentati nelle liste inventariali (#TT05348/24)
> - FI - valorizzazione automatica dell’utile/perdita periodo precedente nella creazione delle chiusure infrannuali con impostazioni di filtro periodo patrimoniale/economico differenziate (#TT01804/24)
> - CO - Revisione procedura di valorizzazione area acquisti/vendite, esclusione test sulla stampa definitiva iva delle liquidazioni e dei registri (#TT04436/24)
> - SD - Ordini Clienti - Suddivisione quantità in più date di consegna: Abilitata la modifica delle quantità anche quando non è specificata la data consegna (#TT05446/24)
> - SH - Nella creazione di un’anagrafica contabile, viene controllata l’eventuale preesistenza della partita iva anche tra i Contatti CRM, e nel caso viene avvisato l’utente con un pop up (#TT04386/24)
> - FI - stampa controllo dettaglio dichiarazione intento fornitori (#TT05290/24)

### Patch 707.1-0012 - 13/12/2024
> - SD - Risoluzione errore che indicava l'apertura del listino dal proprio utente nel caso di precedente utilizzo della procedura di Duplica e Manutenzione Listini (#TT05236/24)
> - ARM - Web Api Export - write XML to UTF-8 encoding
> - SCM - Durante la creazione di un Ordine Fornitore a partire da una RDA, se l'articolo nella RDA è stato inserito con un'unità di misura alternativa, sulla riga articolo dell'ordine verranno riportate l'unità di misura principale e la relativa quantità. L'unità di misura alternativa e la sua quantità saranno inserite nell'apposito campo (#TT04650/24)
> - SCM - Corretto errore che non permetteva la cancellazione di una RDA generata da rilascio di un Ordine Pianificato di Acquisto (#TT05252/24)
> - PR - aggiunti alla form Distinte di anticipo i campi per il totale distinta e totale anticipato (#TT04711/24)
> - SCM - Contabilizzazione fatture di acquisto - Corretta anomalia in fase di contabilizzazione fatture di acquisto (#TT01625/24)
> - QY - Azioni correttive - E' stata implementata la gestione delle "Verifiche intermedie" presente nei dati generali dell'Azione correttiva e nei Programmi di azione (#TT03942/24)
> - QY - Taratura strumenti - Strumenti di misura - WebApi export - Sono stati gestiti i filtri per l’esportazione dati dell’oggetto. Vedasi documentazione on-line relativa (#TT04296/24)
> - MS - In Capacità centri lavoro migliorata e ottimizzata la visualizzazione degli orari di inizio e fine delle fasi (#TT04350/24)
> - FI - Stampa Scadenziario Clienti Fornitori - Corretta anomalia in caso di più conti con la stessa descrizione (#TT05147/24)
> - SCS - Form Rientri - Corretta anomalia che in caso di workflow alla prima apertura del documento dava errore (#TT04944/24)
> - FI - il doppio click sulla griglia delle registrazioni contabili del tab di rollback della contabilizzazione fatture di vendita ora apre in modifica la registrazione, se l’utente ne ha i diritti (#TT05304/24)
> - QY - Taratura strumenti - Taratura strumenti - WebApi export - Sono stati gestiti i filtri per l’esportazione dati dell’oggetto. Vedasi documentazione on-line relativa (#TT04297/24)
> - SD - I tipi riga 3 (spese) considerano il flag ‘Nessuna condizione commerciale’ dell’anagrafica articolo (#TT05255/24)
> - SH - La modifica del Tipo contenuto in un Extra Data fa aggiornare il dato anche nella Ricerca Extra Data (#TT03046)
> - SCM - Nella procedura di Importazione prezzi fornitori è ora possibile importare articoli anche quando il contatto indicato nel tab Parametri ha più di un tipo conto fornitore (#TT05086/24)
> - FI - nel caso di contabilizzazione fatture di acquisto in divisa estera con integrazione iva reverse charge, revisione gestione arrotondamento importo iva convertita in euro (#TT03221/24)
> - WMS - In gestione spunta del WMS, ora è possibile andare in negativo per articoli non gestiti a lotti se nei parametri iniziali di magazzino vengono attivati i relativi flag.  (#TT05102/24)
> - SD - Gli Arrotondamenti a valore sono validi anche quando il prezzo iniziale è 0 (#TT05223/24)
> - WM - Picking - Corretta anomalia per gestione workflow da form Picking (#TT05238/24)
> - WMS - Nel widget ubicazioni di tutte le form del WMS non vengono più visualizzate le ubicazioni inattive (#TT04727/24)
> - WM - Creando un DDT di Vendita da una lista di prelievo UDC ora vengono caricati correttamente i lotti nel documento di trasporto (#TT05327/24)
> - Scm: Errore della nota di consegna dell'acquisto durante il caricamento e il rollback #TT05306/24
> - SCS - Form Rientri - Corretta anomalia che in caso di workflow alla prima apertura del documento dava errore (#TT04944/24)”
> - MS - In Generazione commesse di produzione, implementata la possibilità di trascinare dall’object navigator i campi relativi alla linea e alla categoria produttiva del tab generalità dell’anagrafica articoli (#TT05309/24-#TT05141/24)
> - CO - nelle chiusure infrannuali, revisione della contabilizzazione rimanenze per non inserire righe di centro di costo con conti null (#TT05291/24)
> - FI - generazione file Dichiarazione di intento, revisione campo ‘Codice fiscale società dichiarante’ (posizione 296 del record B), ora viene valorizzata dal codice fiscale dell’anagrafica dichiarante impostata in testata e non più con il codice fiscale della società attiva (#TT05167/24)
> - SCS - Risolti problemi relativi al focus di riga articolo nell’inserimento dei Lotti negli Articoli dei Rientri (#TT04945/24)
> - Fixed column width issue in WebApi Import mapper
> - FI - Aggiunta campi totale selezionato in Compensazione Veloce (#TT05041/24)
> - SCS - Se la Società prevede la Gestione Controlling (con l’omonimo flag nella tabella Società), l’Evasione di un DDT o di un Rientro all’interno di una fattura riporta per date di competenza le date dello scarico documento, se non presente le date del documento (#TT05126/24)
> - SCM, SCS - Corretto errore nella registrazione di un Rientro di conto lavoro o di un DDT di Acquisto dall’interno del documento (#TT04754/24)
> - PM - effettuate alcune correzioni nella procedura di generazione interventi da attività: servizi interventi marcati sempre come fatturabili, anche se l'attività non lo è; gestito listino in riga servizi intervento; abilitati tasti rollback per tutti i tipi di selezione; permessa cancellazione interventi con invoice plan se non ancora fatturati (#TT05267/24
> - PM - corretto caso in riga servizi negli interventi, se riga di tipo non codificato e wbs progetto con tipo riga codificato, viene correttamente aggiornato il valore in tipo  in riga servizi in base a quanto presente in riga progetto (#TT05269/24)
> - PM - risolto caso per cui totale ore attività non venivano conteggiate correttamente (#TT05258/24)
> - WMS - In ricevimento merci, corretto bug che non riportava correttamente la quantità residua sui lotti di un articolo caricato su più righe del DDT (#TT05125/24)
> - FI - nella form di visualizzazione conti, l’esecuzione del report ora usa i filtri impostati nella maschera (#TT05273/24)
> - Solved bug to save configuration on WebApi BizLink  impoter
> - SH - Nelle form di filtro è possibile salvare correttamente nei profili le Colonne Personalizzate da ExtraData (#TT03599/24)
> - CO - modifica manuale delle registrazioni extracontabili del controlling, revisione valorizzazione dei centri di costo per valorizzazione campi importo in divisa e società (#TT05235/24)
> - MES - Risolto bug sull’impegno dei lotti dei materiali negli ordini di produzione evasi, nel caso in cui non fosse stato consumata tutta la quantità del materiale e l’ordine di produzione fosse evaso.  (#TT02850/24)
> - WEB - Anagrafica Articoli - Codifica articoli tramite extra-data della classe articolo: risolto la possibilità di inserire i valori extra-data per la codifica di un nuovo articolo in base alla sua classe (#TT04904/24)
> - MES - Nel picking, creato con la procedura Lista prelievo materiali,  vengono agganciati i lotti con logica FIFO o data scadenza anche se l’ubicazione non è indicata nella riga dell’articolo all’interno del picking (#TT04579/24)
> - FI - la stampa di verifica delle dichiarazioni di intento totalizza ora anche i dati dei rientri del conto lavoro non fatturati (#TT05290/24)
> - SH - Corretto errore rilevato alla prima apertura della maschera di Configurazione documenti elettronici (#TT05150/24)

### Patch 707.1-0011 - 05/12/2024
> - FI - revisione contabilizzazione fatture da ricevere per valorizzazione stringhe descrittive dentro la registrazione creata. Attenzione che in causale: 1 il tipo importo del costo deve essere ‘imponibile sottoconto + imposta indetraibile sottoconto’ 2 se si vuole riportare numero e data documento di trasporto servirà l’obbligo del tipo/numero e data documento (#TT05044/24)
> - SD - Modifiche tecniche nei documenti per la gestione del widget sconti semplificato (#TT04938/24)
> - SD - Optimizations for Unload SalesDeliveryNote (#TT01258/21)
> - CO - revisione gestione modelli di riclassificazione per livelli con codice/descrizione null (#TT05055/24)
> - FI - Corretto il comportamento del campo "Descrizione" conto, ripristinando l'auto compilazione automatica dei conti (#TT05172/24, TT05166/24)
> - Crea file SDI: correggi il doppio messaggio(#TT04734/24)
> - Arm - fix text flickering within dictionary autocomplete widget 
> - FI - purchase invoice accounting for Ro - change date and values for automatic posting (#TT05234/24)
> - PM - risolto caso relativo al widget progetti, che non sempre salvava il progetto selezionato nei vari documenti (#TT05177/24)
> - PM - nella griglia di ricerca interventi, aggiunto flag "fatturabile" nell'expander relativo ai servizi (#TT05083/24)
> - SD - Negli Ordini clienti, nell’help lotti ora sono visibili anche i lotti non disponibili alla data dell’ordine ma disponibili alla data odierna (#TT01258/21)
> - MES - Corretto bug che azzerava la Quantità prodotta di un Ordine di produzione quando veniva eseguito il Ricalcolo Costi ordine di Produzione (#TT05094/24)
> - MES - Corretto bug nel Calcolo costi Ordini di Produzione con valorizzazione dei materiali al costo del lotto (#TT04509/24)
> - SD - Fix Sales documents-set of percentage type (#TT05075/24)
> - FI - nella stampa del Libro cespiti ammortizzabili è stato aggiunto il filtro per Ubicazione del cespite (#TT05114/24)

### Patch 707.1-0010 - 29/11/2024
> - Sales Fix IndirectExchangeRate at migration (#TT04919/24)
> - Fix for blazor tiles
> - SD: Spedizioni - risolto refresh riferimenti ordine dopo aver trasferito gli ordini nella griglia articoli del groupage (#TT04874/24)
> - SD: spedizioni, corretto caso in cui non era possibile utilizzare l'help per selezionare un articolo in griglia (#TT04872/24)
> - SH - Corretto errore nel Navigatore articoli che, se usato in modalità ridotta, talvolta perdeva il focus del puntatore aprendo un documento diverso rispetto a quello selezionato (#TT01033/24)
> - SD: nelle spedizioni corretto caso di cambio autista automezzo in testata, con conseguente richiesta se proporlo su tutte le righe dove non presente (#TT04873/24)
> - SD - Esecuzione SalesDeliveryNote Windows: corregge l'errore nella ricerca quando SalesDeliveryNote è personalizzato (#TT05047/24)
> - Solved bug to localize string from script
> - SCS - Corretto errore che talvolta compariva dopo l’inserimento di un articolo in un DDT di Conto lavoro (#TT05007/24)
> - QY - Azioni correttive - Sono state implementate nuove informazioni descrittive:  "Verifica efficacia" e "Descrizione allegati" presenti nei dati generali dell'Azione correttiva e nei Programmi di azione (#TT03940/24)
> - QY - Azioni correttive - E' stata implementata la gestione dei "Soggetti coinvolti" presente nei dati generali dell'Azione correttiva e nei Programmi di azione (#TT03941/24)
> - Purchase/Project/Subcontractor - fix Indirect echange rate at migration (#TT04930/24)
> - SD - Correzione errore uscente nel caso di inserimento articoli nei documenti e spostamento tra le colonne tramite tab (#TT04747/24)
> - SD - La Duplica fattura riporta il campo LedgerAccountForStatisticReport.Id nel nuovo documento (#TT05040/24)
> - FI, PR, CO - update IndirectExchangeRate in administrative area (#TT05095/24)
> - PR, FI - L’import dei file bancari per la riconciliazione ora assegna in testata la divisa dall’anagrafica banca. Revisione dell’assegnazione per movimenti (#TT04525/24)
> - SD - WebApi Sales: fix importo -> riferimento null quando tipo documento non è specificato nel file (#TT05070/24)
> - MS - Corretto bug in pianificazione generale nel caso fosse presente una attrezzatura nel ciclo senza l’articolo associato (#TT05077/24)
> - SCM - Aggiornamento delle priorità di ricerca nella Definizione politiche sconti acquisti (#TT01467/24)
> - WM - In spedizioni è possibile creare un picking anche se nella spedizione sono presenti righe tipo note (queste verranno escluse dal picking) (#TT05092/24)
> - SCM - Corretto errore nei DDT di Acquisto che non permetteva di modificare la quantità di un articolo con prezzo a zero (#TT04858/24)
> - PM - Calcolo SAL Progetto, effettuata correzione criteri di inclusione fatture di vendita - contabilizzate e non - per i codici SLSC004 - SLSP004
> - CPM - nella solution CPM, la maschera dei Targetings ora visualizza in ogni società i target standard che non sono collegati a nessuna società (#TT05020/24)
> - FI - nella form di ricerca solleciti, refresh delle griglia dei movimenti dopo la cancellazione del sollecito (#TT05096/24)
> - WM - Corretto bug in lista prelievo UDC che creava un picking con quantità residua errata (#TT05093/24)
> - PM - procedura creazione intervento da attività, migliorate funzionalità (#TT04800/24)
> - PR - revisione gestione ‘Creazione effetti da fatture’ per mancanza parametri del modulo (#TT04829/24)
> - Cambia comportamento per pulsante ConvertXmlToPdfCommand in Sdi Cerca documenti Vendite Acquisto per versione RO - esportare nella cartella
> - WMS - In gestione spunta rimossa banda azzurra con le informazioni del picking in modo da ottimizzare lo spazio sul terminale (#TT05072/24)
> - SD - Stampa Lista fatture con spese bollo - Modificato campo calcGroup in modo che venga ordinato il report correttamente per numero fattura se selezionato tale ordinamento
> - WM - Aggiunto il flag di stampa nella testata della form di picking (#TT05053/24)
> - ARM - Add UserSolutionSettings
> - SD-Revisione assegnazione dichiarazione di intento su righe di storno acconto, ora si legge la dichiarazione valida per la data fattura. Cancellando il riferimento assegnato sarà visibile la dich intento della riga originale acconto o quella valida sui riferimenti fattura impostati per la riga articolo (o in testata) (#TT04907/24)
> - WMS - In gestione spunta viene correttamente valorizzato il campo WMM_LoadingUnitItem_WMLUI_Id delle UDC create con più righe (#TT05104/24)
> - FI - FI_Finance and Accounting Error opening the window for posting outgoing invoices (#TT04992/24)
> - FI - revisione aggiornamento flag di chiusura Sollecito al variare della chiusura dei singoli movimenti al suo interno (#TT02651/24)

### Patch 707.1-0009 - 21/11/2024
> - ARM - migration F2021-F2023 - manage parent/children properties/parameters in stand alone custom objects
> - FI - stampa controllo cespiti, revisione segni conti dei fondi ammortamento (#TT04667/24)
> - SH - Corretto problema di visibilità e salvataggio valori degli extradata nella form dell’anagrafica agente (#TT04860/24)
> - FI - visualizzazione conti, ora è possibile filtrare con entrambi i flag ‘ da riconciliare’-‘riconciliati’ attivi (#TT04836/24)
> - CRM - L'Offerta creata dall'interno dell'anagrafica di un Contatto CRM, riporta correttamente i Destinatari dell'anagrafica contabile collegata al contatto (#TT04831/24)
> - Schedulazione eventi con Task che usano la Sessione (#TT04732/24)
> - QY - Azioni correttive - Sono state implementate nuove informazioni descrittive:  "Verifica efficacia" e "Descrizione allegati" presenti nei dati generali dell'Azione correttiva e nei Programmi di azione (#TT03939/24)
> - SD - Risoluzione errore che non riportava la descrizione articolo nell'evasione POS in DDT; risoluzione errore che inseriva prezzo a 0 nell'evasione POS in DDT con prezzo ivato (#TT04925/24)
> - WM - Nelle liste di Trasferimento UDC ora vengono visualizzate solo le stampe con contesto = 'TransferList'. Inoltre sono stati aggiunti i pulsanti di stampa anche all'interno della lista di prelievo e di trasferimento (#TT04654/24)
> - WM - In Duplica articoli, implementata la possibilità di duplicare anche articoli archiviati. Nell’articolo duplicato il flag archiviato e i dati di legati al flag in esaurimento non verranno riportati (#TT04809/24)
> - Improved script editor for smoother writing
> - SCS - Ordini di Conto lavoro - Revisione della proposta prezzi di lavorazione se associata una fase di lavorazione di un Ordine di produzione.
> - La priorità di ricerca e proposta del prezzo, fermo restando la ricerca di un listino valido per Terzista, Articolo e Unità di misura, è la seguente; ricerca del Prezzo indicato per:
o	- Fase standard, Fase e Sottofase indicate nella riga Ordine;
o	- Fase standard, Fase indicate nella riga Ordine con Sottofase vuota;
o	- Fase standard indicata nella riga Ordine con Fase e Sottofase vuote;
o	- Articolo privo di Fase standard, Fase e Sottofase.
> - SCM - Corretto errore negli Ordini fornitore che non permetteva la modifica del fornitore se nel Tipo ordine era attivo il flag “Controllo fornitore” (#TT04857/24)
> - Per le società con il controlling attivo, valorizzazione della griglia dei centri di costo dell’articolo nell’analitica dei documenti d’acquisto (#TT04580/24)
> - La webapi di import dei file Sdi ora accetta un nuovo parametro “SendFromGeneratedToDeliver” che, se impostato a 1, dopo l’inserimento del file Sdi in stato ‘Generato’ fa eseguire automaticamente la transizione ‘da spedire’ sul file stesso (#TT04171/24)
> - ARM - Add ItemNature property to ArmFormContext
> - Disabled the creation of client scripts for 100% custom modules
> - MES - Corretto bug nella registrazione delle dichiarazioni di produzione. Inoltre, nel messaggio di errore della registrazione è stata aggiunta anche l’informazione relativa all’ubicazione (#TT04826/24)
> - SH - Nel Navigatore articoli, tab Acquisti sono state aggiunte le colonne di Descrizione sconto e Sconto unitario anche per i DDT e le Fatture di Acquisto (#TT04759/24)
> - SD - Fix Exchange Rate transfer between SD documents (#TT04919/24)
> - SCM - Se nei Parametri Commesse di Acquisto il flag “Evasione obbligatoria” è attivo, al momento dell’inserimento di un nuovo ordine fornitore si aprirà la form di Evasione commesse e non sarà possibile aggiungere manualmente articoli nell’ordine senza aver prima evaso almeno una riga di una Commessa di acquisto. Il flag “Evasione articoli da commessa obbligatoria” non permette l’aggiunta di altri articoli all’ordine, oltre a quelli inseriti mediante evasione da commessa. Il flag “Quantità fissa” non permette l’evasione di una quantità maggiore rispetto a quella inserita nella commessa (#TT04508/24)
> - FI - Correzione errore creazione Intrastat dalle registrazioni (#TT04980/24)
> - PM - Introdotto negli interventi - calcolo piano di fatturazione, possibilità di gestire orari notturni, e matrice articoli per sostituzione articolo in riga in caso di extra time/orari notturni (#TT00599/24)
> - MES - Implementata e migliorata la gestione dei parametri degli ordini di produzione per quanto riguarda magazzini e causali indicati nel tab magazzini. Per tutti i dettagli fare riferimento alla guida in linea sui Parametri degli ordini di produzione.
> - FI - revisione import da DocFinance (#TT04954/24)
> - FI - searching fixed assets to perform ammortamento for interim closure generates exception (#TT04993/24)
> - SD - Shipping calendar - Add default status color for background and foreground (#TT04932/24)
> - FI - show other linked sdi documents ( sales, purchase, professional) in view account and in view VAT movements (#TT05003/24)
> - ARM - fix publish extension in ODataController (#TT04973/24)
> - CO - Previsioni di vendita mensili - Blocco durante il consolidamento di una versione se un'altra versione, per lo stesso anno, è già stata consolidata(#Ticket #TT04573/24)

### Patch 707.1-0008 - 15/11/2024
> - SH - Inserito controllo, anche per le Varianti articolo, che impedisce l’inserimento di un Barcode uguale (#TT04624/24)
> - MES - Corretto bug nella procedura di completamento dati ordine degli ordini di produzione (#TT04741/24)
> - SD - Nella conversione F2021-F2023, valorizzazione del campo Dimensione nei documenti di vendita (#TT04775/24)
> - FI/PR/CO/SH - allineamento tecnico - FluentisLayoutControl and BaseForm (#TT04772/24)
> - SCM - Stampa lista ordini - Impostata la data di prevista consegna corretta (#TT04803/24)
> - WM - Corretto bug in analisi disponibilità inerente alla visualizzazione con dettaglio distinta base nel caso di varianti (#TT04602/24)
> - SD - La generazione del file Sdi viene bloccata quando la data fattura è successiva alla data odierna (#TT0431/24)
> - SD - Lo step di Controllo della fattura elettronica di vendita ora testa che, per le aliquote plafond inserite nelle dichiarazioni di intento dell’anno fattura, sia stata indicata in fattura anche la relativa dichiarazione di intento da utilizzare (#TT04751/24)
> - Add Reference to HttpClient for all server side scripts
> - Risolto problema di crash quando in ricezione merci si cerca di caricare una form custom(rif #TT04820/24.)
> - Solved problem to save script on Blazor
> - Bug script in object form blazor (#TT04421/24)
> - WM - Stampa Visualizzazione Giacenze - Creato repository Method e report standard visualizzazione giacenze (#TT04755/24)
> - MS - Risolta anomalia in generazione commesse di produzione nel caso in cui si usi il tipo commessa monoprodotto e raggruppamento per articolo (#TT04806/24)
> - CPM - calculation in CPM business crisis check (#TT04735/24)
> - FI - revsione contabilizzazione fatture di acquisto e vendita per gestione UM alternativa in scheda intrastat della registrazione creata (#TT04790/24)
> - Creazione Scripts su AlgorithmService con oggetto Custom (#TT04776/24)
> - Attività supervisor non visualizzate correttamente - sembrano vuote ma query presente in db (#TT04552/24)
> - CO/FI/PR - Blazor - administrative area (#TT0482/23)
> - FI - nel tab intrastat delle registrazioni contabili, revisione inserimento righe in sezione quater (#TT04839/24)
> - FI/CO/PR/SH/CRM - move code from Xaml constructor to PostInitialize (#TT04723/24)
> - SH-aggiungere download ID su rapporto sdi - #TT04786/24
> - ARM - fix multi domain Active Directory import
> - PM - risolta casistica di assegnazione categoria attività fatturabile in riga progetto (#TT04718/24)
> - FI - blocco della modifica delle registrazioni automatiche (#TT04692/24)
> - PM - risolto caso di tipo intervento segnalato come duplicato, in realtà dovuto ad una validation rule poi corretta (#TT04733/24)
> - PM - progetti - risolto caso di associazione tipo intervento pianificato nella riga di progetto che non funzionava (#TT04764/24)
> - SCS - Corretto errore nella ricerca degli Ordini di Conto lavoro causato dalla presenza di un oggetto custom (#TT04819/24)
> - WM - L’assenza della Numerazione di magazzino viene ora segnalata in fase di registrazione documento mediante un pop-up con un messaggio di errore (#TT04642/24)
> - SH - autorefresh dashboards (#TT04763/24)
> - CO, CPM, FI, PR - review tabs layout - administrative area (#TT04854/24)
> - Improved writing performance of script editor
> - SH - nella tabella Tipi area ora non è possibile togliere il flag ‘Default’ se il tipo area è già stato associato ad un’area (#TT04847/24)
> - PM - aggiunta possibilità di gestire la data fine 00.00 nelle dichiarazioni attività (#TT04167/24)
> - CO - aggiunto messaggio di avviso utente quando si esegue la procedura del controlling Elaborazione periodi e nella tabella Tipo Area manca una tipologia con flag Set regole attivo (#TT04680/24)

### Patch 707.1-0007 - 08/11/2024
> - SD - Modificata la procedura di Creazione listini avanzata: ora vengono visualizzati nella griglia solo gli articoli che hanno una formula di aggiornamento politiche prezzi/sconti e solo con la formula inserita nell’anagrafica articolo. È stata aggiunta la possibilità di filtrare per la Formula di calcolo e per il Conto a cui è intestato il listino di origine e/o di destinazione. Infine, il Prezzo precedente viene ora ripreso da un listino analogo a quello di destinazione, se presente, in modo da calcolare la percentuale di variazione rispetto al prezzo di vendita in vigore al momento dell’aggiornamento listini. Se l’articolo non è già presente all’interno di un listino analogo a quello di destinazione, il Prezzo precedente sarà 0 e la percentuale di Variazione sarà 100% (#TT03973/24)
> - ARM - Risolto bug inerente l'esportazione dati degli ordini di produzione con webapi nel formato Json (#TT04655/24)
> - FI - nel registro dichiarazioni di intento fornitori è stato disabilitato il test di copertura sui documenti di vendita (#TT04673/24)
> - FI - Payroll calculation (#TT01772/24)
> - PM - Data inizio-fine pianificazione wbs di progetto, gestito incremento data solo se l’unità di misura corrisponde al parametro Unità di misura giorni nei parametri progetto (#TT04433/24)
> - SD - Fix Sales -load Item with big matrix problem (#TT04469/24)
> - Add reference System.Security.Crysptography  to scripts (#TT04721/24)
> - PM - planner e wbs assegnazione risorse, risolto caso di drag&drop appuntamenti in calendari di risorse diverse ed in date diverse (#TT03781/24)
> - QY - ItemControlRef AfterUpdate / ImportItemControlResult optimization
> - WMS - In carico sposta UDC corretto bug che non riportava il focus del cursore nel campo codice barcode dopo aver spostato una UDC (#TT04724/24)
> - PM - introdotto nelle dichiarazioni attività campo articolo, che se valorizzato per una attività fatturabile, verrà utilizzato nel servizio dell'intervento. In corrispondenza di UM il prezzo verrà preso dal progetto, in caso contrario verrà preso dalle logiche presenti nei documenti business (#TT04173/24)
> - Nell’evasione ordini fornitori in bolle e fatture acquisto senza ricalcolo analitica, revisione assegnazione centri su priorità magazzini (#TT01624/24)
> - MS - Corretta traduzione del messaggio di anticipare un ordine nella procedura MRP (#TT04704/24)
> - FI - Blazor - Sdi transition inside Comunicazione liquidazione iva  (#TT04136/24)
> - FI - esclusione visualizzazione Tiles nelle form di “Visualizzazione conti” e “Blocco partite passive” (#TT04659/24)
> - FI - Visualizzazione conti di conto economico (#TT04647/24)
> - SH - Error while creating new Company in General Settings (#TT04702/24)
> - SD - Corretto errore nella ricerca delle Fatture di Vendita collegato alla presenza di fatture inviate allo SDI RSM (#TT04740/24)
> - SD - SalesInvoice-Allow execution from DDT when linked with SDI (#TT04745/24)

### Patch 707.1-0006 - 31/10/2024
> - Create script to report general parameters (#TT03202/24)
> - SD - Revisione calcolo centri di costo in documenti di vendita, per valorizzazione collection FSItemCostCenter (#TT04576/24)
> - WMS - Implementato nel Barcode tokenizer anche la possibilità di gestire le collections e non solo le references (#TT04232/24)
> - SD - Stampa CMR - Corretta stampa del CMR, non riportava sempre i dati del Mittente e i Pesi (#TT04342/24)
> - Updated trigger INSERT for SH_ObjectConfigurationVersions
> - SD - La procedura di Conversione offerta in ordine riporta l'ubicazione collegata alla causale di magazzino collegata al tipo ordine (#TT04504/24)
> - SD - Corretto problema nel calcolo delle provvigioni maturate per agenti con criterio del pagamento avvenuto ed in presenza di pagamenti parziali di partite (#TT03435/24)
> - PM - migliorato controllo presenza tipo fatturato nei servizi nel caso il tipo intervento richieda il dato obbligatoriamente (#TT04371/24)
> - SD - Il ‘Modifica prezzi’ nella procedura ‘Dettaglio righe ordini’ inserisce il flag ‘Prezzo manuale’ alla riga articolo (#TT04620/24)
> - CRM: calendario - resa possibile visualizzazione di più calendari contemporaneamente (#TT04389/24)
> - SH - revisione dei parametri di default della localizzazione hr-HR
> - MS - Corretto bug nel rilascio degli ordini pianificati di conto lavoro nel caso in cui fosse utilizzata la UM utilizzo in un materiale (#TT04603/24)
> - SH : al salvataggio di un nuovo contatto è stato aggiunto un nuovo test che avvisa se la partita iva è già presente nei contatti Crm (#TT04386/24)
> - FI - Accounting closure only one registration exception (#TT04607/24)
> - FI - nella form di aggiornamento Versamenti ritenuta, revisione assegnazione dati delega di pagamento (#TT04529/24)
> - CO - add currency in unique key of CO_ConsolidationListCostCenters and CO_InternalClosureModelListCostCenters (#TT04649/24)
> - FI - Nella contabilizzazione fatture di acquisto, quando c’è uno storno del movimento delle fatture da ricevere è stato aggiunto un messaggio che segnala la squadratura dei centri di costo in questa seconda: la fattura diventa in stato contabilizzata, ma si avvisa del mancato storno del fatture da ricevere (#TT04275/24)
> - PM - corretto caso del calcolo prezzo extratime nel piano di fatturazione degli interventi (#TT04223/24)
> - Nella form dei documenti Sdi in uscita, aggiunto pulsante per sostituire il file Sdi presente in Fluentis ricaricando un file con lo stesso nome. Il pulsante è attivo solo per documenti in stato ‘Generata’) Nel tab di log, nell’ultima operazione di generazione, viene annotato che è stata eseguito un update manuale (#TT03920/24)
> - SCS - Corretto errore nella registrazione di un Rientro di conto lavoro dall’interno del documento (#TT04578/24)
> - WM - Corretto bug in analisi disponibilità nel caso di ordini di produzione con articoli con tipo prelievo con lista e creazione di lista prelievo materiali. Aggiunto anche il dettagli del riferimento all’articolo padre nelle righe dei picking collegati ad un ordine di produzione (#TT04448/24)
> - SD - New changes for Shipping calendar(#TT04449/24)
> - SD - Shipping planner filters(#TT04651/24)
> - SD - L’ordinamento dei valori (Extra Data) nelle righe e nelle colonne di una Matrice in anagrafica articolo, viene mantenuto quando si creano i documenti (#TT04599/24)
> - WM - Apportati una serie di miglioramenti al modulo spedizioni.
> - SCM - Corretto errore che non aggiornava correttamente lo stato evasione dell’Ordine fornitore nel caso in cui una parte fosse evasa in un DDT e la restante in una Fattura (#TT04612/24)
> - QY - ItemControlRefAlgorithm
> - FI - Modificata procedura controlling Valorizzazione area acquisti vendite della chiusura infrannuale. Il rollback della procedura non è più bloccato dalla stampa della liquidazione iva in definitiva per il periodo in questione, accadeva se la causale utilizzata per la valorizzazione era una causale IVA (#TT04436/24)
> - Nei documenti di acquisto, al cambio del magazzino nelle righe, il ricalcolo dei centri di costo viene eseguito ora solo se almeno uno dei due magazzini (iniziale e nuovo assegnato) hanno impostato i centri di costo
> - SH - al salvataggio della nuova società IT, inserimento tabelle/parametri di base fisse (#TT04555/24)
> - PM - corretto caso in cui non veniva letto l'articolo per le attività fuori orari dai parametri progetto (#TT04361/24)
> - PM - interventi - risolto caso in cui ricalcolo ore servizi sovrascriveva orari inseriti dall'utente (#TT04058/24)
> - WM - Al momento della creazione di un Picking da una spedizione viene ora riportata nel picking anche la quantità contenuta nell’ordine cliente (#TT04653/24)
> - FI - la creazione autoamtica intra acquisti da registrazioni ora riporta paese provenienza e provincia destinazione (#TT04600/24)
> - SD Pos- propose Item and ItemVariant from barcode (#TT04517/24)


### Patch 707.1-0005 - 24/10/2024
> - CRM - Nella creazione di un Contatto CRM, viene controllata l’eventuale preesistenza della partita IVA anche tra le Anagrafiche contabili e, nel caso, viene avvisato l’utente con un pop-up (#TT04386/24)
> - PR - Nella creazione del cash flow, valorizzazione banca di riferimento per le righe che sono movimentate dal portafoglio effetti (#TT04224/24)
> - SD - Offerte di Vendita e Ordini di Vendita - Uso del configuratore a matrice per gli articoli (#TT01258/21)
> - ARM - Revisione gestione log di visualizzazione Business Processes (#TT04470/24)
> - WM - Corretto bug in analisi disponibilità (#TT04462/24)
> - SH - Nel fast start, gestione righe di dettaglio nella causale INCO (incasso contanti)
> - SD - Spedizione: aggiungi il numero di tracking per la spedizione in groupage
> - ARM - Aggiungi filtro per il dominio se sono presenti più controller di dominio
> - FI - Nella generazione della fattura d’anticipo da partite d’anticipo, la riga articolo creata viene associata al progetto cliente se inserito nella partita (#TT04474/24)
> - Risolto problema per nascondere la tab per la configurazione di esportazione
> - SD - La creazione delle partite di anticipo da ordine/ddt ora associa il progetto di testata documento alla partita (#TT04473/24)
> - MS - Corretto bug in Generazione commesse di produzione nel tab Previsionale che si verificava nel caso in cui fossero processate molte righe (#TT04485/24)
> - SH - Nell’anagrafica contatti, tab Listini, è stata rimossa la griglia relativa ai Listini di Vendita associati a un listino fornitore (#TT00339/24)
> - FI - Stampa libro cespiti ammortizzabili: risolto errore in fase di stampa in definitivo del libro cespiti ammortizzabili (#TT04500/24)
> - FI - Il rollback della contabilizzazione chiusura conti ora verifica se le registrazioni di riapertura sono state già inserite in scritture di assestamento successive e non consente più il rollback (#TT00896/24)
> - MES - Implementata la possibilità di stampare anche dall'anteprima di stampa (#TT04307/24)
> - MES - Corretto bug nello scarico delle dichiarazioni di produzione inerente al consumo del semilavorato prodotto nella fase precedente nel caso in cui questa fosse la prima ed esterna (#TT03883/24)
> - SH - Anagrafica Agente: corretta la copia delle provvigioni da un agente, vengono copiate tutte le provvigioni di tutte le tipologie provvigione non ancora inserite nell'agente in cui si vuole copiare (#TT04450/24)
> - FI - Apertura commissioni da contabilità fattura di vendita, risolto problema di arrotondamento (#TT02172/24)
> - SD - Nel campo Descrizione del Vettore dei documenti è possibile andare a capo in caso di inserimento vettore non codificato (#TT04369/24)
> - WM - Filtri di aiuto per Unità di Carico/Elemento di Unità di Carico - correzione per personalizzazione
> - QY - Modifiche nel controllo risultati importazione articoli
> - SD - Valorizzazione interventi valorizza correttamente parte analitica nella fattura generata (#TT04540/24)
> - WMS - Implementata nel barcode tokenizer la possibilità di gestire i barcode delle ubicazioni senza l'indicazione del magazzino all'interno del barcode letto (#TT03936/24)
> - MS - Migliorata e ottimizzata la procedura di generazione commesse di produzione da previsionale (#TT04513/24)
> - PM - Assegnazione risorse WBS, risolto caso in cui risorse senza orari predefiniti, nei documenti creati da planner la pausa veniva cancellata (#TT04424/24)
> - CO - Corretto bug nel filtro della classe articolo della procedura Calcolo costi (#TT04512/24)
> - QY - Controlli articolo - Importa articoli da controllare da Dichiarazione di produzione - corretta anomalia che visualizzava anche i lotti di consumo del semilavorato di fase (#TT04382/24)
> - ARM - Invalidazione la cache dopo unione snapshot
> - WMS - Trasformato il widget delle ubicazioni in un widget editabile in modo da velocizzare il funzionamento delle procedure nel caso fossero presenti molte ubicazioni (#TT04399/24)

### Patch 707.1-0004 - 17/10/2024
> - MS - Correzione di bug sulla procedura di schedulazione generale legati al raggruppamento (#TT04026/24)
> - Aggiunti flag agli eventi di supervisore per saltare il log e cancellare automaticamente dopo n giorni
> - PR - Revisione acquisizione effetti dalle fatture (#TT04409/24)
> - FI - Revisione contabilizzazione fatture di vendita nell’automatismo di chiusura scadenza per pagamento diretto (#TT03474/24)
> - Modificata chiave univoca per l’oggetto FSConfigurationVariable
> - FI - Revisione inserimento manuale registrazioni di budget (#TT04225/24)
> - WM - In analisi disponibilità, ora il flag "Solo negativi" presente nell'expander "Visualizza righe senza disponibilità" filtra correttamente solo le righe con disponibilità negativa (#TT04356/24)
> - CRM - Modificato calendario per utente di Fluentis, abilitata possibilità di visualizzare più calendari utente. Aggiunto negli appuntamenti possibilità di collegare contatto CRM o cliente (#TT04389/24)
> - PR - Corretta importazione file movimenti bancari dove le date registrazione e valuta banca risultavano invertite (#TT04435/24)
> - ARM - Restrittività gruppi utente: propaga flag ai figli (#TT04429/24)
> - SH - Documentale - Griglia di anteprima per file Excel resa sola lettura (#TT04151/24)
> - SD - Creazione del Picking dalla Spedizione (#TT03749/24)
> - PM - Attività incluse nel calcolo SAL di progetto, risolto caso per cui se flag con "tempo manuale" attivo venivano escluse dal calcolo (#TT04160/24)
> - Bugfixing configuratore (#TT01197/24)

### Patch 707.1-0003 - 15/10/2024
> - SCS - Nei DDT di Conto lavoro per gli articoli inseriti manualmente vengono considerati il Magazzino e la Causale codificati nel Tipo DDT (#TT04284/24)
> - WM - Corretto bug in mappa delle ubicazioni articolo (#TT04365/24)
> - WM - Corretto bug nella procedura calcolo costo articolo nel caso in cui venisse inserito un movimento di magazzino con causale considera movimenti a zero e con un costo negativo (#TT00305/24)
> - Allineamento tecnico del Servizio Supervisor
> - Allineamento tecnico del Servizio BizLink
> - ARM - Workflow - Aggiunta azione per poter lanciare l'anteprima di stampa di un documento e per la stampa diretta (#TT04176/24)
> - CRM - Web campagne, risolto caso di mancato salvataggio nel caso di inserimento di attività nel workflow del contatto (#TT04319/24)
> - FI - Localizzazione HR, nel report ZP esclusione aliquote IVA legate ai campi I.2, I.6 e I.7 (#TT04407/24)
> - FI - Localizzazione HR, nel report PPO visualizzazione dell’aliquota IVA I.1 (#TT04406/24)
> - FI - Liquidazione IVA HR, modifiche nei campi I.2, I.5, I.10, 2.15, 3.3 (#TT04403/24)
> - SD - Dalla Ricerca ordini, le procedure di evasione DDT e Fatture creano i documenti considerando il Conai (#TT04392/24)
> - PR - Il salvataggio di una distinta fornitore ora avvisa se ci sono partite da compensare per i fornitori presenti nei dettagli dei pagamenti (#TT04122/24)

### Patch 707.1-0002 - 11/10/2024
> - Risolto problema con le icone dei pulsanti nell'editor di script (#TT04300/24)
> - ARM - Implementato formato di risposta per le API web (#TT04301/24)
> - SCS - Corretto errore negli Ordini di Conto Lavoro che talvolta non caricava i materiali per la prima riga articolo inserita (#TT04112/24)

### Patch 707.1-0001 - 10/10/2024
> - SD - Quando viene effettuata la conversione di un’Offerta in Ordine, se il tipo ordine ha il flag di Creazione Progetto Automatico attivo, il numero e il tipo progetto vengono proposti automaticamente al momento del salvataggio dell’ordine (#TT04336/24)
> - SH - Tipo file - Aggiunto tipo file .msg (#TT04182/24)
> - SD - Offerte di Vendita e Ordini di Vendita - Utilizzo del nuovo Configuratore (#TT01258/21)
> - SD - Risolta eccezione che impediva la modifica del prezzo di listino da anagrafica articolo (#TT04237/24)
> - ARM - Aggiunti script di post-migrazione per la versione RO (#TT04302/24)
> - ARM - Risolta eccezione durante l'eliminazione di una riga referenziata dalla griglia dei risultati del filtro (#TT04303/24)
> - Nel cambio stati delle fatture di vendita Sdi, rivisti gli step di firma per i file importati tramite WebApi (#TT04229/24)