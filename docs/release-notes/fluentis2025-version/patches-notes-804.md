---
title: Patch Notes v804
sidebar_label: 🔧 Patch Notes v804
sidebar_position: 1.1
---

### Patch 804.0036 - 17/12/2026

> -	Arm - Implementation for export document (#TT04787/26)
> -	BZ - Schemi importazione Excel: Riallineamento e aggiunta dei nuovi schemi “WarehousePosting (Batch&SN)” e “ItemLocation”.
> -	FI - Contabilizzazione pagamenti fornitori: rivista la logica di gestione e ripartizione della quota INPS in fase di generazione della registrazione contabile (TT04809/26)
> -	FI - Corretta anomalia gestione flag "Operazioni incrementali" ed "Escludi" nella procedura di Ammortamento cespiti (#TT05319/26)
> -	FI - Correzione calcolo Interessi Trimestrali nella Liquidazione IVA periodica (Pro-Rata) (#TT05154/26)
> -	FI - Migliorata la gestione delle registrazioni contabili contenenti cespiti (#TT05081/26, TT05252/26)
> -	FI - revisione controllo data ricezione SDI per formato data (#TT05383/26)
> -	FI - tipi ritenuta professionisti, escluso il filtro per divisione attiva (#TT05424/26)
> -	Fixed a script compilation bug in a cluster configuration
> -	MES - Registrazioni dichiarazioni di produzione: corretta anomalia che non faceva registrare una dichiarazione di produzione in presenza di quantità da consumare e da produrre espresse in un’unità di misura che prevede zero decimali (#TT04825/26)
> -	MS - MRP: corretta anomalia su visualizzazione elaborazione MRP versione WEB, che non permetteva di selezionare in modo corretto i filtri della griglia degli articoli e la presenza della barra di scorrimento (#TT05348/26)
> -	PR - Modificata la procedura di contabilizzazione degli incassi anticipi per evitare errori nel controllo del Rif. doc. partita (8) quando il campo “Dettaglio movimento” della causale contabile non è valorizzato (#TT05313/26)
> -	SCM - Anomalia in funzione "Duplica e Manutenzione Listini Fornitori" (TT05282/26)
> -	SCM-SCS-SD-Gestione tasse nei documenti di acquisto/vendita, il TaxAmount viene ora salvato a zero invece che NULL nel caso in cui non siano state individuate tasse da applicare. Modifications inside object forms SalesDeliveryNote, SalesInvoice, SalesOrder, SalesOffer, Pos, SubcontractorDeliveryNote, Projects, WorkReports, PurchaseJobOrder, Nir, PurchaseDeliveryNotes, PurchaseInvoices,PurchaseOffersRequests,
> -	SCS - Rientri: corretta l'anomalia che, se attivata la gestione dei "Movimenti per fase standard", non proponeva la Fase lavorata nei lotti di carico (#TT05208/26)
> -	SD - Esplosione distinta base in ordine cliente: Ottimizzata formula di numerazione in caso di esplosione del primo livello di distinta (#TT05391/26)
> -	SD - Ordini clienti: Esteso layout campo “Annotazioni cliente” per scrivere su più righe come nelle offerte di vendita. Modifications inside object forms SalesOrder can have impact on profiles (#TT05225/26)
> -	SD - Testata DDT: estesa visibilità di codice destinazione in testata DDT con la possibilità di modifica direttamente dal menù a tendina.Modifications inside object forms SalesDeliveryNote can have impact on profiles (#TT05302/26)
> -	SD - Allineamento logica report Stampa Liquidazione provvigioni che presentava dati non allineati alla maschera della liquidazione in presenza contemporaneamente di fatture tutte comprese nella liquidazione e fatture comprese in più liquidazioni diverse (#TT05378/26)
> -	SH - nei contatti, ora anche in uscita dal campo ‘codice fiscale’ viene verificato se il valore inserito è già presente in altro contatto (#TT05400/26)
> -	WM - Analisi Disponibilità: nella versione web, corretta anomalia che non permetteva l'apertura del menu contestuale tramite tasto destro in alcuni contesti (#TT05228/26)
> -	WMS - Spunta picking: Aggiunta funzione e parametro picking “Abilita tokenizer ubicazione di carico in spunta WMS”. Modifications inside form Parameters Picking can have impact on profiles (#TT05265/26)
> -	PurchaseOrders, SubcontractorOrders, SubcontractorReturns can have impact on profiles (#TT05333/26)

### Patch 804.0035 - 11/12/2026

> - BZ - Aggiornata la cartella di compilazione degli script per Linux
> - BZ - Duplicazione Schema Importazione - Extension (#TT04829/26)
> - CRM- Visit report - corretto caso di mancato salvataggio di eventuali modifiche applicate dall’utente nel template selezionato (#TT05140/26)
> - FI - Contabilizzazione Fatture di acquisto: ottimizzazione codice per incremento performance nella procedura di contabilizzazione (#TT05237/26)
> - FI - corretto problema che non rendeva operativo il parametro generale di blocco della contabilizzazione fatture di acquisto SDI in data precedente alla data di ricezione SDI. Corretto, inoltre, bug in fase di selezione anagrafica per la contabilizzazione se il tipo conto selezionato è diverso da quello nella causale contabile, ripristinato messaggio utente (#TT02319/26)
> - FI - Rimosso il messaggio di errore «Il totale dei pagamenti non può essere superiore al valore della partita» durante la modifica della descrizione dettaglio nella registrazione del pagamento percipiente (#TT04559/26)
> - MES- Dichiarazioni di produzione: corretta anomalia su versione web che, all’inserimento di un ordine di produzione nella form di dichiarazione, non filtrava la relativa corretta fase da dichiarare (#TT05129/26)
> - MES- Ordini di Produzione: all'interno della form di un singolo ordine, ampliata la dimensione del campo che contiene il numero ordine per evitare il troncamento del numero ordine al raggiungimento delle 5 cifre (#TT04929/26)
> - MES- Registrazione dichiarazioni di produzione: corretta anomalia su versione Web che, all’inserimento di una seconda riga di dichiarazione, mandava il sistema in errore (#TT05176/26)
> - MES- Registrazioni Dichiarazione di Produzione: ottimizzata la procedura di registrazione delle dichiarazioni di produzione per ridurre i timeout occasionali del sistema (#TT04856/26, #TT05202/26)
> - PM - stampa Gestione fatture di anticipo da progetto, corretti casi per cui alcuni valori venivano ripetuti nella sezione "Non fatturato" (#TT04919/26)
> - PR - “Import movimenti Conto corrente, valorizzazione campo dei riferimenti “Rimessa non strutturata” (tag `<Ustrd>`) (#TT04591/26)
> - SCM- Portafoglio ordini a quantità: ottimizzato risultato stampa con “Ordinamento Articolo” (#TT05223/26).
> - SCM- L'allocazione delle fatture fornitore su fatture/bolle di consegna si fa esclusivamente sui documenti con data dopo ultima chiusura conti contabilizzata (#TT05257/26)
> - SCS- Stampa rientri di lavoro: ottimizzata visualizzazione documentale su tipo e numero rientro (#TT05115/26)
> - SD - Conai in DDT: ottimizzato calcolo Conai all’evasione ordine cliente da nuovo DDT di vendita (#TT05262/26).
> - SD - Fatturazione elettronica: per supportare la fatturazione interna RSM implementato il tag `<IdCodice>` del gruppo `<IdTrasmittente>` in modo che risulti fisso (Ufficio Tributario) se il cliente ha nazione diversa da SM e pari al Codice Operatore Economico della società per clienti SM. Modifications inside form nomenclature can have impact on profiles ( #TT05028/26)
> - SH - Solved bug to compile Script with long code with Net Sdk project
> - WM - anagrafica serial numbers: ottimizzata visualizzazione per considerare i movimenti attivi (#TT04939/26)
> - WM - Escluso il caricamento del magazzino 2D/3D nella parte Web (#TT05234/26)
> - WM - Liste Trasferimento UDC: Corretto errore in cancellazione in presenza di extension su PickingItems (#TT04926/26)
> - WMS- Gestione Spunta: corretto ricalcolo quantità impostando la quantità alternativa da tokenizer (#TT04897/26)
> - WMS- Ricevimento merce: allargato codice articolo riducendo la classe e riorganizzando il layout (#TT04830/26)
> - WMS- Visualizza Giacenza: implementata la ricerca sul campo articolo (#TT04556/25)

### Patch 804.034 - 27/11/2026

> -	FI - Webapi di import/export partite, per l’importazione è stata aggiunta la logica di ricercare la partita da aggiornare ricercando i soli riferimenti del documento (società, divisione, tipo documento, numero documento, data documento, scadenza).
> -	MES- Registrazioni dichiarazioni di produzione: corretta anomalia su rollaback registrazione dichiarazione con stessa UDC di altra dichiarazione (#TT04941/26).
> -	MS - Sequenza fasi - TopDown grid: è stata invertita la posizione delle quantità visualizzate nell’expander posto nella parte inferiore della form. In particolare:
>> - la Quantità impegno, precedentemente visualizzata nell’intestazione dell’expander e corrispondente alla somma delle Quantità impegno (Quantità alternativa) delle righe fase selezionate, è stata spostata all’interno dell’expander;
>> - la Quantità, precedentemente visualizzata all’interno dell’expander e corrispondente alla somma delle Quantità (Quantità principale) delle righe fase selezionate, è stata spostata nella sua intestazione. (#TT04931/26) 
> -	SD - San Marino Fatturazione Elettronica - Note nel file XML: le righe di tipo Nota vengono riportate nel file XML senza il tag AltriDatiGestionale per il Tipo Merce (#TT05159/26)
> -	SD - Visualizzazione decimali nel campo quantità dei riepiloghi valori per singolo articolo: quando si attiva il flag "Prezzo per unità di misura alternativa" il campo Quantità riporta il numero di cifre decimali definite per l'unità di misura alternativa. Modifications inside object forms DDT, Invoice, Offer and Order can have impact on profiles (#TT04722/25)
> -	SH - Modificata la ricerca nell'Anagrafica contatti per i filtri Conto e Sotto Conto. Ora è possibile effettuare la ricerca utilizzando il codice conto/sottoconto esatto, limitando i risultati al tipo conto selezionato. Modifications inside form nomenclature filter can have impact on profiles (#TT04639/26)
> -	WM - Analisi disponibilità: corretta nomenclatura magazzini di riferimento per la disponibilità articoli in versione web (#TT05120/26)
> -	WM - Piani di carico: Modificata gestione delle extension ordine cliente davano errore alla rigenerazione del picking e successivo salvataggio del piano (#TT05079/26)

### Patch 804.033 - 23/11/2026

> -	BZ - Item_SalesPriceList: tolta l’obbligatorietà di campi non necessari e impostato il valore di default “None” sulla colonna “Tipo scaglione” (#TT04829/26).
> -	CO - elaborazione periodi e procedura ‘Storico ammortamenti’ revisione calcolo residui e revisioni casi di vendita totale. (#TT04824/26)
> -	CRM- invio e-mail da CRM, in caso di errore in invio causa indirizzo destinatario errato e simili, nel log di bizlink verrà visualizzata una riga con i dati del contatto-campagna da cui è stata inviata la e-mail, per facilitare i controlli (TT04881/26)
> -	FI - Corretta la stampa dei modelli Intrastat vendite e acquisti: i dati relativi alla Provincia di origine e al Paese di origine (colonne 14 e 15) vengono ora riportati nel report INTRA1 Bis. (#TT05049/26)
> -	FI - Corretta la stampa Lista Partite: attivando il raggruppamento per scadenza, le partite vengono ora ordinate correttamente in ordine cronologico crescente (#TT05021/26)
> -	FI - Movimenti contabili: migliorata la gestione dei filtri nella griglia dei risultati della ricerca dei movimenti contabili. Modifications inside form can have impact on profiles. (#TT05038/26).
> -	FI - revisione assegnazione centro di costo negli ammortamenti cespiti (#TT04876/26)
> -	FI - Ottimizzazione filtri di estrazione dati nella web api ExportLedgerAccounts (#TT03430/26)
> -	MES- Manufacturing Execution System: Risolta anomalia che impediva il corretto rollback parziale di un singolo articolo quando più articoli venivano raggruppati in un unico ordine di conto lavoro. (#TT04660/26)
> -	MES- MES Solution: nell’elenco delle “Fasi in lavorazione” e nell’elenco delle “Dichiarazioni precedenti” è stata aggiunta la colonna del riferimento del “Lotto articolo” prenotabile nell’Ordine di produzione associato. (#TT04973/26)
> -	MS - Generazione calendario capacità produttive: corretta l’anomalia che non considerava la Priorità per il calcolo disponibilità calendario tra Numero macchine e Numero operai. (#TT05000/26)
> -	PM - corretto e migliorato funzionamento extradata nelle griglie di ricerca dell’area progetti, relativo a visualizzazione colonne con importi in valuta ed applicazione filtri (#TT01900/26)
> -	PR - Corretto Cash Flow ordini clienti in Split Payment. Il calcolo considera ora il solo imponibile, senza includere l’imposta. (#TT04761/26)
> -	Risolvere problema di valorizzazione bolle d'acquisto in fatture d’acquisto con lotti: il caso dei documenti di storno (TT04968/26)
> -	SCM- Gestione serial number: ottimizzata procedura di salvataggio, carico e relativa valorizzazione documentale con lotti e serial number garantendo univocità nelle registrazioni di magazzino e nella relativa anagrafica evitando dupplicati (#TT04939/26).
> -	SCM- Risolvere problema di valorizzazione bolle d'acquisto in fatture d’acquisto con lotti: il caso dei documenti di storno: #TT04968/26
> -	SCS- Listini di conto lavoro: Ottimizzata procedura di aggiornamento listini fornitore per fase (#TT04697/26).
> -	SH - corretto e migliorato funzionamento extradata nelle griglie di ricerca dell’area progetti, relativo a visualizzazione colonne con importi in valuta ed applicazione filtri (#TT01900/26)
> -	SH - Solved problem for missing Blockly resource media
> -	WM - Calcolo pesi tab confezioni: ottimizzato calcolo peso totale considerando peso lordo, quantità e peso UDC anche in caso di variazioni di riga (#TT04795/26).

### Patch 804.032 - 16/11/2026

:::danger Adeguamento normativo IVA 2027
Questa release include le attività preparatorie per l'entrata in vigore del nuovo Testo Unico IVA dal 01/01/2027. Verranno generati automaticamente i nuovi codici IVA interessati dalle variazioni dei riferimenti normativi. I codici resteranno disattivati fino alla loro effettiva adozione. Fino al 31/12/2026 è necessario continuare a utilizzare i codici IVA attualmente in vigore.
:::

> - FI - **Rilasciata lista di nuovi codici iva, da attivare tramite gestione data fine validità. I nuovi codici sono conformi alla riforma del Testo Unico IVA 2027**.
> -	BI - Switchboards: Fix ‘Select Available’ selection when more tiles displayed in the view;
> -	CO - l’elaborazione del consuntivo di progetto del controlling ora valorizza le quantità anche per le righe con origine ‘produzione’ (#TT04799/26)
> -	FI - Bloccata l’esecuzione del rollback della contabilizzazione accredito, distinta di presentazione ed effetti se la fattura corrispondente è già inclusa in una liquidazione provvigioni agente (#TT04610/26)
> -	FI - Modello F24: corretta la descrizione del campo da "Spese bancarie" a "Banca di pagamento" in fase di contabilizzazione (#TT04880/26)
> -	FI - Transformation per invio solleciti (#TT04485/26)
> -	FI, PR - la data chiusura partita ora è impostata sulla base dell’ultima data registrazione dei pagamenti che hanno chiuso la partita, tranne che per le partite legate al giro del portafoglio effetti dove la data chiusura è impostata uguale alla data scadenza (#TT04623/26)
> -	MES- Manufacturing Execution System: Corretta anomalia che causava l'errata evasione totale di una commessa di produzione a seguito della dichiarazione di produzione di un singolo semilavorato (#TT4807/26)
> -	MS - AFCS: Affinato logica di deduzione lavorazioni attive quando viene importato lo stato della fabbrica (#TT04530/26)
> -	MS - Dichiarazioni di produzione: Corretto calcolo pesi in creazione UDC (#TT04760/26)
> -	MS - Schedulazione a capacità finita: corretta l’anomalia per cui il valore zero della “% di minimo livello occupazionale” veniva erroneamente interpretato come 100%. Questo comportamento determinava l’avvio della fase successiva di lavorazione, per il Centro di lavoro interessato, soltanto a partire dal primo giorno disponibile successivo, senza sfruttare la disponibilità di tempo residua nella giornata in cui si concludeva la fase precedente (#TT04637/26)
> -	PM - corretto calcolo automatico della quota spesa cumulativa, in modo che nel caso di arrotondamenti, la somma dei singoli importi risulti sempre coincidente con l'importo spesa originario (#TT04884/26)
> -	SCM- Corretto un problema nel caricamento dei valori di inerenti al cliente nei DDT di acquisto (#TT04866/26)
> -	SCM- Creazione automatica OF da RDA: ottimizzata procedura in presenza di anagrafica con dichiarazione d’intento (#TT04626/26).
> -	SCM- Suddivisione quantità in più date consegna per ordini fornitori: allineato calcolo di quantità alternativa sulla base della quantità e del relativo fattore di conversione (#TT04781/26).
> -	SD - Articoli fittizi: ottimizzato scarico di articoli fittizi su DDT e fatture di vendita, (#TT04887/26)
> -	SD - Evasione ordini clienti: ottimizzato schema di visualizzazione griglia evasione (#TT04838/26)
> -	SD - Gestione Serial number: ottimizzata procedura di salvataggio e scarico serial number su DDT, picking e fatture di vendita in cui viene inserito manualmente il seriale (#TT04939/26).
> -	SD - Abilitata modifica-sincronizzazione dati tra ordine cliente e progetto anche in presenza di commessa di produzione collegata all’ordine cliente (#TT04822/26)
> -	SH - Risolto problema creazione nuovo script di tipo Algoritmico
> -	SH - Fix BI module loading for PivotGrid entry point commands (#TT04319/26)
> -	SH - Ottimizzazione ricalcolo tasse nei documenti di business quando la società ha la gestione tasse attiva (#TT04818/26)
> -	SH - rilascio nuove aliquote iva con riferimenti normativi al DLgs 10 / 2026. La lista ha data fine validità 31/12/2000 per non essere subito visibile nei documenti, sarà quindi da attivare nel 2027 bloccando contestualmente le vecchie codifiche.
> -	SH - webapi di import/export dell’oggetto FSLedgerAccount, revisione cancellazione sottoconto legato ad anagrafiche clienti/fornitori per cancellazione riga FSContactCustomerSupplierAccount collegata (#TT04603/26)
> -	WM - Analisi Disponibilità: Esclusi lotti chiusi in Giacenza Operativa della griglia e nel calcolo giacenza della scheda di dettaglio (#TT04393/26)
> -	WM - Nuova UDC: Corretto mancato arrotondamento quantità alternativa ai decimali dell’unità di misura (#TT04611/26)
> -	WM - Picking, Creazione DDT/fattura: Valorizzazione volume in dati articolo del DDT/della fattura anche per picking spuntati (#TT04605/26)
> -	WM - Ottimizzata valorizzazione dell’utente di creazione da importazione WebApi in Warehouse Posting (#TT04860/26)
> -	WMS- Gestione Spunta: Corretto algoritmo di spunta UDC completa in presenza di più righe con stesso articolo (#TT04708/26)
> -	WMS- Ricevimento Merce: Corretto lock sporadico su tabella parametri DDT che bloccava la chiusura della form (#TT04928/26)
> -	WMS- Ricevimento Merci - Valore in quantità automaticamente selezionato in entrata per agevolarne la sovrascrittura (#TT04714/26)

### Patch 804.031 - 06/11/2026

> -	BZ - Allineamento tecnico per Editor Documento BizLink
> -	BZ - Solved bug with Blockly Widget
> -	BZ - Updated default values for BizLink Folder Monitor
> -	CO - Registrazioni extracontabili di chiusura: miglioramento della gestione dei filtri nella griglia dei risultati della ricerca delle registrazioni extracontabili (#TT04576/26)
> -	FI - ammortamento automatico all’interno del singolo cespite, risolto problema di ‘merge reference’ (#TT04833/26)
> -	FI - stampa libro cespiti ammortizzabili, revisione gestione flag ‘Cessato’ (#TT04672/26)
> -	Framework - Ottimizzate le funzionalità della chat relative ad “Allega documento”, “Snapshot” e “Invia Snapshot”, introducendo la possibilità di selezionare tramite la finestra di dialogo di Windows il percorso in cui salvare i file scaricati (#TT04291/26)
> -	Framework - Refactor Build Process for Linux Enviroment
> -	MS - Cicli di produzione: gestita l’eccezione che si verificava durante la memorizzazione delle informazioni relative al ciclo di lavorazione, a seguito della modifica dei valori di Fase e Sottofase nella medesima sessione di lavoro. L’anomalia si manifestava quando, dopo aver aperto il ciclo di lavorazione e modificato le informazioni, si procedeva alla memorizzazione indicando valori di Fase e Sottofase già presenti (#TT04663/26)
> -	PM - gestito correttamente aggiornamento flag "allegato" nei documenti di interventi-attività-note spese nel caso di inserimento allegati (#TT04562/26)
> -	PM - Nota spese - corretto caso per cui il flag "allegato" non era aggiornato correttamente in base alla situazione reale (#TT04543/26)
> -	PR - Corretta la gestione dell'IVA Reverse Charge nel Cash Flow degli ordini di conto lavoro, evitando l'inclusione dell' IVA nelle scadenze (#TT02377/26)
> -	SCM- Importazione Prezzi Fornitore: Aggiunti filtri di ricerca per intervallo di data importazione, codice classe e codice articolo. Aggiunte le colonne: id per filtri specifichi sui record della tabella, un flag per ricercare tutti gli articoli già codificati in anagrafica articoli (#TT01969/26)
> - SCM- Tipi R.d.A: ottimizzato cambio tipo R.d.A. a seguito di cambio dati nel documento (#TT04713/26).
> -	SCS- Registrazione rientri conto lavoro: corretto il comportamento della registrazione di magazzino. In presenza della fase standard nel documento di rientro, la fase non viene più riportata nel movimento di magazzino quando il parametro generale "Giacenza per fase" non è abilitato (#TT04720/26)
> -	SD - Valorizzazione DDT di vendita: ottimizzata procedura di generazione fatture con molteplici righe aventi dichiarazione d’intento (#TT04715/26)
> -	SD - Creazione fatture elettroniche, inserito blocco alla creazione quando l'aliquota iva non è valida alla data fattura (#TT004356/26)
> -	SD - Fattura di vendita con flag scaricata attiva, la griglia di analitica ora è modificabile quando il movimento di magazzino collegato (via ddt/picking o fattura stessa) non ha una causale con flag di gestione Cdc impostato (#TT00045/26)
> -	SH - Corretto problema relativo alla ricerca delle anagrafiche contatti tramite filtro per agente (#TT04230/26)
> -	SH - WorkFlow: corretto l’allineamento dello stato corrente del workflow, che ora viene determinato leggendo la tabella degli stati ed è sempre coerente con l’ultima registrazione presente nel log del workflow, ordinato per data (#TT04729/26)
> -	SH - WorkFlow: Order first by date when reading from workflow logs.
> -	WM - Inventario LIFO: Corretta anomalia su scatti annuali che non stampava correttamente gli strati (#TT04518/26)
> -	WM - Liste prelievo UDC - bug fix per cancellazione liste prelievo UDC vuote nel contesto custom (#TT004716/26)
> -	WM - UM alternative in UDC: ottimizzato calcolo dei decimali su unità di misura alternativa nella gestione UDC (#TT04611/26).
> -	WMS- Inventario: Corretto perdita focus su barcode in Conferma (#TT04598/26)
> -	WMS- Widget ubicazioni: Corretto posizionamento lista di selezione che in alcuni formati di schermo finiva sopra il campo in input (#TT04693/26)
> -	WMS- Ricevimento Merce: Corretto quantità errata caricata su modifica della quantità inserita per articoli gestiti a lotti (#TT04724/26)


### Patch 804.030 - 29/10/2026

> -	BI - Cruscotti: Fixed checkbox selection in BI dashboard details after a grid refresh (#TT4104/26)
> -	BZ - aggiornati range di dati e descrizioni per una migliore comprensione delle colonne - Items (#TT04537/26)
> -	CO - Ripresa dati da produzione, algoritmo di ripresa costi di progetto, revisione priorità di assegnazione conto e centro di costo (#TT04665/26)
> -	FI - Gestione compensi: correzione del ricalcolo della quota Enasarco in fase di inserimento del compenso. Modifications inside Compenso form can have impact on profiles. ( TT04187/26).
> -	FI - Migliorata la gestione dei tassi di cambio nella generazione automatica della partita di anticipo dagli ordini clienti, con corretto funzionamento dell'incasso e della fattura di acconto generati successivamente. ( TT01656/26)
> -	FI - revisione Visualizzazione bilancio (F2023) /Visualizzazione bilancio di verifica (F2025) per conti sintetici mancanti e totalizzazioni di gruppo. Modifications inside Visualizzazione bilancio form can have impact on profiles (#TT04535/26)
> -	FI - export intrastat, risolto caso di errore per importo null (notification 289652/2026, TT04688/26)
> -	MS - AFCS. È ora possibile assegnare ad una risorsa AFCS un tempo di riposo dopo utilizzo. Lo schedulatore non potrà utilizzare tale risorsa prima che sia trascorso il tempo indicato (es. pulizia, raffreddamento, etc.) (#TT04100/26)
> -	MS - Capacità centri di lavoro: corretta l’anomalia che, alla selezione di una fase, nell’istogramma di capacità l’eventuale indicazione di sovraccarico non veniva più rappresentata e la somma dei valori di dettaglio non corrispondeva al totale del carico giornaliero (#TT04501/26)
> -	MS - Commesse di produzione - Costificazione: corretto il calcolo del costo di un articolo in conto lavoro, che non teneva correttamente conto dei costi derivanti dai materiali e dalle lavorazioni. È stato inoltre inibito il calcolo in presenza di più commesse pianificate, qualora venga utilizzato il “Raggruppamento degli ordini pianificati”, disponibile nei parametri della “Pianificazione generale” (#TT03691/26)
> -	MS - M.R.P.: la proposta del Reintegro scorta ora viene considerato solamente se l’articolo, nei propri Parametri MRP, ha una Politica di gestione a Scorta e il flag di Reintegro scorta minima è indicato (#TT04430/26)
> -	MS - Pianificazione generale, M.R.P. e Completamento dati ordine: in presenza dello stesso materiale utilizzato in diverse fasi di lavorazione e riportato in più voci della Distinta Base, nell’Ordine pianificato e nell’Ordine di produzione il materiale veniva riportato una sola volta, con la quantità totale risultante dalla somma dei consumi, perdendo così il riferimento alle singole fasi di lavorazione (#TT04399/26)
> -	PR - Risolto un problema nella procedura di contabilizzazione degli anticipi incassi che impediva il corretto riporto delle descrizioni dei movimenti contabili (#TT04632/26)
> -	SCM- Supply Chain Management: corretta anomalia che permetteva di cancellare una riga lotto da un ricevimento merci già caricato a magazzino (#TT04295/26)
> -	SCM- Ottimizzazione pulsante Anteprima di Stampa in Documenti Acquisto in Entrata, corretta anomalia inserimento “Data di Stampa, Utente di Stampa” (#TT04470/26 #TT04593/26)
> -	SD - Evasione forzata ordini clienti: allineati lo stato delle righe allo stato della testata in caso di modifica manuale (#TT04656/26)
> -	SD - SalesOrder: corretta anomalia che non faceva creare un picking da un ordine cliente con almeno un tipo riga 2 “Articolo non codificato” (#TT04563/26)
> -	SH - DocManager: Reduce barcode false positives with fallback decoding
> -	SH - Porto: esteso collegamento alla relativa tab cliccando sul campo con tasto destro > Apri form o CTRL+F9 (#TT04684/26).


### Patch 804.029 - 26/10/2026

> -	BZ - Solved problem to Create session for BizLink BinaryDocument
> -	CRM- Offerte: Nell’help articoli abilitati i tab listini e documenti. Modifications inside SalesOffer object form and Item help can have impact on profiles(#TT03623/26)
> -	PM - Nota spese: corretto caso per cui attività ed interventi non erano apribili da pulsanti in ribbon bar se la nota spese era appena stata generate (#TT04560/26)
> -	Risolto problema ovveride functions async
> -	SCM- Fattura di acquisto da Valorizzazione DDT di acquisto: la modifica del prezzo sulla fattura aggiorna correttamente i documenti collegati e la struttura costi dei movimenti di magazzino generate (#TT03828/26)
> -	SCM- Valorizzazione DDT di acquisto e di rientro: estesa possibilità di inserimento dei riferimenti a numero e data fattura (#TT04205/26).
> -	SCS- Campi giacenza e disponibilità in evasione materiale su DDT: i dati presenti sono riferiti al magazzino da cui i materiali verranno scaricati. Tendenzialmente, il magazzino interno (#TT03693/26).
> -	SCS- Dettaglio righe ordini conto lavoro, ripristinato il corretto aggiornamento delle date riga della funzione "Modifica consegna"(866/26)
> -	SCS- Evasione Ordini: corretta un'anomalia nella procedura di selezione massiva e nella selezione delle righe evidenziate che, in determinate circostanze, non includeva correttamente tutti gli elementi previsti (#TT04544/26)

### Patch 804.028 - 23/10/2026

> - MES- Dichiarazioni di produzione: API operation “Crea UDC”: è stata implementata la API operation CreateLoadingUnits che simula la pressione del pulsante “Crea UDC” presente nelle Dichiarazioni di produzione (#TT04338/26)
> - MES- Dichiarazioni di produzione: tabulatore Scarti: attivata la gestione della dichiarazione multipla di Scarti con diverso magazzino e causale di destinazione (#TT03897/26)
> - MES- Manufacturing Execution System: Corretta anomalia che non permetteva, in dichiarazione di produzione, la selezione multipla di lotti e serial number all’interno del tab materiali (#TT03999/26)
> - MS - Eliminazione degli ordini pianificati: correzione di un bug tecnico relativo alla conversione tra oggetti standard e custom (#TT4505/26, #TT4506/26, #TT4509/26)
> - MS - Pianificazione generale: se si settavano i giorni di anticipo per i materiali nei parametri di pianificazione, sui pianificati di livello superiore al primo la data fine era errata (#TT04541/26)
> - PM/MAUI - Nota spese: corrette diverse casistiche relative al layout form (#TT03599/26)
> - SDI- Documenti di acquisto in entrata: Creazione fattura di acquisto: Per le righe di spesa, sconto e abbuono (tipologie AC, AB e SC) presenti nel file XML, il sistema crea automaticamente delle righe di tipo 3 - Spese. Tali righe vengono generate utilizzando gli stessi parametri previsti per le righe articolo; in particolare, viene adottato il comportamento delle righe di tipo 2 oppure delle righe di tipo 1 qualora l'articolo risulti codificato e correttamente riconosciuto (#TT04047/26)
> - SH - Fixed a bug affecting the opening of Flows and Flow Operations, as well as the updating of Flows.
> - WM - Registrazioni di magazzino: Corretta anomalia che permetteva erroneamente di modificare una variante di un articolo dopo aver effettuato la registrazione di magazzino (#TT04425/26)
> - WMS- Gestione Spunta: Corretta sovrapposizione lista lotti a messaggio errore del barcode (#TT04556/26)


### Patch 804.027 - 20/10/2026

> -	BZ - Parser METEL: Rilasciato il supporto al nuovo tracciato METEL versione 022 per l'importazione dei listini. Questa versione mantiene la stessa struttura informativa già disponibile nel tracciato della versione 021, inclusa la gestione della famiglia sconti a 18 caratteri e non a 30 come da nuove specifiche della versione 022.  
Sono ora disponibili tre parser distinti per l'importazione dei file listino METEL, in funzione della versione del tracciato e dei file con nomenclatura LSP e LSG. L'importazione può essere effettuata utilizzando la stessa cartella di input per tutte le versioni dei listini. Il parser corretto viene selezionato automaticamente in base al nome del file, tramite il riconoscimento della versione riportata prima dell'estensione .txt (ad esempio tramite il pattern (?i).*LS.*022\.txt$). È possibile personalizzare il nome del file, purché venga mantenuta l'indicazione della versione immediatamente prima dell'estensione. Ad esempio:
>> - NomeFile021.txt → utilizza il parser METEL versione 021
>> - NomeFile022.txt → utilizza il parser METEL versione 022
Per garantire una corretta elaborazione del listino, il suffisso della versione (021, 022, ecc.) deve essere sempre presente prima dell'estensione .txt (#TT01271/26)  
> -	CO - Corretta la visualizzazione dei DDT di acquisto forzatamente valorizzati nella procedura “Valorizzazione area acquisti e vendite” (#TT03933/26)
> -	CO - Errore cancellazione centri aziendali: Sistemato errore che bloccava il programma quando veniva cancellato un centro aziendale utilizzato. Aggiunto messaggio di errore per avvertire l’utente che il centro aziendale è stato utilizzato (#TT04134/26)
> -	CO - Risolto un problema durante la creazione del bilancio infrannuale che causava la visualizzazione del messaggio di errore "L'operazione è stata annullata dall'utente" (#TT04479/26)
> -	FI - Corretta un’anomalia nel filtro Anno Report della stampa Schede Cespiti. La stampa riporta ora esclusivamente le operazioni patrimoniali relative all’anno selezionato e agli anni precedenti (#TT04427/26)
> -	Gestione degli allegati per le fatture elettroniche per le nazioni HR e RO”(#TT04410/26)
> -	MS - Centri di lavoro - Orari Macchina/operai: è stata data la possibilità di inserire le 24:00 ore (#TT04404/26)
> -	MS - M.R.P.: analizzati anche gli articoli gestiti a scorta che non hanno documenti per la loro domanda o offerta (#TT04500/26)
> -	PM - MAUI - conferma ferie e permessi, proposta wbs corrispondente alla causale inserita nella richiesta (#TT04384/26)
> -	PM - MAUI - risolti diversi casi relativi all'inserimento, conferma e rollback richieste ferie e permessi (#TT03604/26)
> -	PM - nelle attività generate da intervento, le spese sostenute nella attività sono proposte uguali alle spese sostenute nell'intervento (#TT04382/26)
> -	PR - importazione movimenti conto corrente da xml Sepa, gestione del tag ValDt mancante (#TT04491/26)
> -	PR - nel file riba gli effetti ora vengono inseriti in ordine di debitore, data scadenza, anno e numero effetto (#TT04435/26)
> -	SCM- Stato evasione ordine fornitore: ottimizzata gestione di un ordine forzatamente evaso che viene annullato (#TT04415/26).
> -	SCM- Valorizzazione DDT di acquisto e di rientro: Ottimizzata gestione colonna “Tipo fattura” non valorizzata nei Tipi DDT di acquisto (#TT04400/26).
> -	SCS- Scarico Automatico: implementato il parametro di carico scarico automatico che esegue lo scarico automatico per i DDT di consegna (#TT0610/26)
> -	SD - Fatture di vendita: Nel diagramma di evasione viene riportato anche il riferimento all’oggetto Intervento se la fattura nasce da una valorizzazione interventi (#TT02524/25)
> -	SD - Duplica offerta - resa possibile variazione intestazione prima del salvataggio, i campi cliente e contatto crm saranno abilitati fino al salvataggio (#TT03140/26)
> -	SD - WEB - inserimenti righe non codificate nelle offerte, risolto caso per cui nella modalità popup form non sempre si abilitava il campo UM (#TT04232/26)
> -	SH - incrementato a 100 caratteri il campo Descrizione nella tabella Aliquote/ Modalità IVA (#TT04528/26)
> -	WM - Registrazioni di magazzino: Corretta cancellazione extension movimenti in cancellazione righe (#TT04337/26)
> -	WMS- Gestione Spunta: Corretto movimenti per lotti doppi su carico UDC in determinati contesti (#TT04523/26)
> -	WMS- Widget ubicazioni: Corretta lista ubicazioni che non veniva caricata e widget che coprivano i messaggi di errore del barcode (#TT04496/26)

### Patch 804.026 - 16/10/2026

> -	ARM- fix unexpected shutdown when creating dictionary entries (TT04157/26)
> -	BZ - METEL Parser: Sono stati adeguati i parser di bizlink per la versione METEL 020 (file a 178 caratteri) e 021 (file a 234 caratteri) per importare la famiglia di sconto a 18 caratteri interamente nella categoria di sconto fornitore-acquisto-vendita (#TT1270/26)
> -	BZ - Solved bug to add missing usings on script editor
> -	BZ - Solved problem to show invalid methods name on Blockly widgets
> -	BZ - Updated logic for updating the 'release' field; fixed bug regarding source updates from Blockly.
> -	BZ - Risolto bug Form Designer per localizzazione colonne ComboBox
> -	CO - Scritture di integrazione, revisione gestione FSPostingProfitCenter per valori int/smallint (#TT04455/26)
> -	CPQ- Configuratore: Aggiunto il filtro per le risposte, aggiunto il supporto alla quantità ed ottimizzata la gestione dei valori consentiti.
> -	FI - Automatic closing - show erros on creating registrations (#TT04397/26, TT00585/26)
> -	FI - contabilizzazione accrediti, revisione rollback con pulsante ‘rollback registrazione’ (#TT04068/26)
> -	FI - Ottimizzata la gestione e migliorata la fluidità delle mappe nell’anagrafica contatti (#TT04293/26)
> -	FI - Ricerca compensi: corretta la gestione del filtro “Data pagamento” nella ricerca dei compensi. Modifications inside professional filter form can have impact on profiles (#TT03733/26).
> -	FI - Stampa schede cespiti: corretta la stampa in presenza del filtro “Ubicazione” (#TT04471/26).
> -	MS & MES - Controlli coerenza Centro di lavoro / Macchina: sono stati implementati i controlli di coerenza della Macchina selezionata rispetto al Centro di Lavoro indicato. Tali controlli, non bloccanti, vengono effettuati nelle gestioni: Centro di Lavoro, Fasi standard, Fasi Ciclo di lavoro, Fasi ordini pianificati, Sequenza fasi, Capacità Centri di lavoro, Generazione manuale tasks, Fasi ordini di produzione, in tutte le Dichiarazioni di produzione; nelle elaborazioni: Completamento dati ordine degli ordini pianificati e in quelli di produzione (#TT03486/26)  
> -	PR - creazione file Sepa, revisione gestione del tag `<SvcLvl>` (service level) (#TT04464/26)
> -	PR - pagamenti fornitori nella localizzazione USA, nascoste le colonne Cin-Abi-Iban. Modifications inside form vendor payment detail can have impact on profiles (#TT04401/26)
> -	SCM- Modifica cambio, divisa, importo in fattura di acquisto: ottimizzata procedura che consente allineamento documentale su DDT e registrazione di magazzino (#TT04414/26).
> -	SCM- Valorizzazione DDT di acquisto: ottimizzato calcolo del totale valorizzazione sulla base delle righe documento selezionate (#TT03788/26).
> -	SCM- SD - Categorie di sconto: Ampliato il codice categoria di sconto a 20 caratteri e adeguate tutte le procedure che utilizzano il codice categoria di sconto (prezzi fornitore e importazione prezzi fornitore, abbinamento categorie sconto di acquisto e vendita con categoria di sconto fornitore) (#TT1270/26)
> -	SD - Stampa ordine cliente: ottimizzato calcolo calcolato Totale merce (#TT04449/26)
> -	SH - gestione contatti, aggiunto campo “email pec” nell’anagrafica principale, indirizzi alternativi e dati storici. Modifications inside form contact can have impact on profiles (#TT03973/26)
> -	SH - Profili - Corretto bug di visualizzazione nei profili sulle grigle di ricerca (#TT02827/26)
> -	SH - Workflow: activation conditions on extended (Custom) objects (TT04324/26)
> -	WM - Distinta Base: Apertura da Menu contestuale con versione di default della distinta Pharma (#TT00931/26)
> -	WM - LoadPlan: Risolta anomalia che, nei piani di carico, tab preparazione piani di carico, non permetteva di salvare correttamente modifiche sulla quantità nella colonna articoli (#TT04102/26)
> -	WMS- Ricevimento merce: Cancellazione del DDT da oggetti bloccati in annullamento salvataggio (#TT04475/26)
> -	WMS- Ricevimento Merce: Corretta gestione non coerente dei campi quantità alternativa (#TT04434/26)

### Patch 804.025 - 13/10/2026

> -	ARM - Gestione Cicli: Errore chiave duplicata in workflow con script (#TT04246/26)
> -	ARM - modifiche Workflow (#TT04103/26)
> -	BZ/SD: configurata nuova importazione da Excel per i DDT di vendita - SalesDeliveryNote (#TT04950/26)
> -	Fast start IT: soluzione errori di fk su causali e tipi fatture di vendita in società successive alla prima
> -	FI - contabilizzazione assestamenti con singola registrazione impostata, revisione gestione link tra movimenti analitica e giornale (#TT02507/26, #TT04169/26 )
> -	FI - il salvataggio compensi professionisti con flag di calcolo manuale non aggiorna più erroneamente l’importo della ritenuta appena modificata (#TT04123/26)
> -	FI - Importazione da DocFinance, revisione gestione riferimento al numero documento nel caso di apertura di una nuova partita (#TT04247/26)
> -	FI - Importazione registrazioni da DocFinance, la data scadenza inserita nel pagamento importato ora corrisponde alla data scadenza della partita di riferimento (#TT04071/26)
> -	FI - modello 123 per la localizzazione spagnola, revisione (#TT03706/26)
> -	FI - modello iva 303 per localizzazione spagnola, revisione gestione importi negativi e riferimenti bancari vuoti (#TT03688/26)
> -	FI - nella LIPE, quando si imposta il codice fiscale intermediario ora Fluentis avvisa se si è dimenticato di impostare la data impegno (#TT04153/26)
> -	MES - Dichiarazioni di produzione - WEBAPI Import: correzione anomalia all'indicazione della macchina non facente parte del centro di lavoro previsto (#TT03454/26, #TT03666/26)
> -	MES - Manufacturing Execution System: Corretta anomalia che creava erroneamente ordini pianificati di produzione nonostante giacenza sufficiente (#TT03659/26)
> -	MES - Manufacturing Execution System: Corretta anomalia che non permetteva la stampa definitiva di un foglio di lavoro di una fase esterna (#TT04040/26)
> -	MS - AFCS. Se nei parametri MRP il flag "Escludi da pianificazione" è attivo, per l'articolo non vengono importati ne ordini ne fabbisogni pur se esistenti (#TT03480/26)
> -	MS - Costificazione Commesse di Produzione:
>> - gestito il costo dei materiali non previsti;
>> - considerazione del costo effettivo della lavorazione esterna nel totale costo effettivo di lavorazione del documento.
> -	MS - AFCS: nel tab dei tasks è stata aggiunta la colonna "ore inattive" (#TT03918/26)
> -	MS - Gestione Cicli e Fasi di lavoro: sono state aggiunte le nuove colonne di Macchina, Gruppo manodopera e Piano di controllo per agevolare la manutenzione delle informazioni di fase (#TT04251/26)
> -	MS - Gestione Cicli e Fasi di lavoro: sono stati aggiunti i nuovi filtri di ricerca per Macchina, Gruppo manodopera e Visualizza anche articoli archiviati per agevolare la ricerca delle fasi da manutenere (#TT04252/26)
> -	PM - MAUI - introdotto blocco che impedisce di aggiungere allegati a righe non salvate di spese e servizi negli interventi (#TT03601/26)
> -	PM - MAUI - ricerca attività, risolto caso per cui la colonna totale riportava tutti valori a 0 (#TT04243/26)
> -	SH - Risolto problema concorrenza esecuzione eventi da schedulatore e da UI (#TT04184/26)
> -	SCM - Fatture di Acquisto - Articoli - Aggiornamento listini: nelle fatture di acquisto generate da righe provenienti da DDT di acquisto e da Rientri conto lavoro, il pulsante Aggiornamento listini viene ora correttamente abilitato sia per l'aggiornamento dei listini di acquisto sia dei listini di conto lavoro (#TT04082/26)
> -	SCM -  Calcolo CONAI: ottimizzato calcolo nella procedura di valorizzazione DDT di Acquisto (#TT04208/26)
> -	SCM - Ottimizzata chiamata WebApi di importazione DDT di acquisto nella sezione MaturityDate all’interno dei Lotti (#TT04294/26)
> -	SCS - Rientro Conto Lavoro: È ora possibile rimuovere il flag “Caricato” esclusivamente quando questo è stato impostato manualmente dall’utente. La rimozione non è consentita nel caso in cui il carico sia supportato da una registrazione di magazzino, al fine di garantire la coerenza e l’integrità dei dati di movimentazione (#TT04119/26)
> -	SD - Stampa situazione acconti: revisione della proposta dei totali in presenza di valori negativi (#TT04253/26)
> -	SH - Tax Engine, revisione gestione arrotondamenti quando il tipo tassa ha l’impostazione ‘Is rounded by item’ = 0 (#TT04277/26)
> -	WM - Ottimizzata anteprima stampa di Inventario Quantità Valorizzato (#TT04234/26)
> -	WMS - Carico, Scarico, Sposta and Rettifica articolo: modificata lettura del tokenizer per evitare lo sbiancamento del lotto(#TT04112/26)
> -	WMS - Ricevimento merci: Corretto riposizionamento in inserimento dopo cancellazione di una UDC di carico (#TT03487/26)

### Patch 804.024 - 05/10/2026

> -	ARM- Gestione Cicli: Errore chiave duplicata in workflow con script (#TT04246/26)
> -	BZ - Solved problem with enum list in excel import
> -	CO - creazione budget per centri di costo, (#TT040760/26)
> -	CO - nella procedura di Contabilizzazione rimanenze all’interno delle chiusure infrannuali sono stati aggiunti i parametri di ripresa da anagrafica articolo, storicizzazione inventario, da Storicizzazione. **Attenzione! Questa modifica può impattare sui profili** (#TT04214/26)
> -	FI - Corretti i parametri di contabilizzazione relativi ai pagamenti dei compensi (#TT04081/26)
> -	MES - Dichiarazioni di produzione: corretta l’anomalia che non permetteva la forzatura manuale di fine attività di un dipendente (#TT04201/26)
> -	MS - AFCS: le qualifiche indicate sulle macchine prevalgono su quelle dei rispettivi centri di lavoro (#TT04203/26)
> -	MS - Sequenza fasi: risolta l’anomalia relativa ai filtri avanzati delle griglie che non riportavano tutti i valori presenti (#TT03816/26)
> -	SCM - Progetto in DDT di acquisto: esclusa compilazione manuale del riferimento al progetto se questo risulta chiuso alla data del documento (#TT04091/26)
> -	SCS - DDT di Consegna: corretta l’anomalia che proponeva, nei materiali da consegnare, la fase standard prevista per il rientro e non quella per la consegna (#TT03434/25)
> -	SH - Calcolo numero colli: ottimizzata procedura di calcolo su numero articoli per unità di carico, numero colli (articoli presenti in un collo/colli per formare l’articolo), tipo UDC in Confezionamento (#TT04239/26)
> -	SH - Solved bug to load script for some forms (#TT04146/26)
> -	SUP - Solved problem with Supervisor widget localization
> -	WMS - Ricevimento Merce: Corretto aggiornamento quantità alternativa in sovraccarico da UDC (#TT04132/26)
> -	WMS - Ricevimento Merce: Visualizzazione data carico in form (#TT04249/26)

### Patch 804.023 - 01/10/2026

> -	Aggiornata la configurazione di default del connettore IMAP
> -	ARM - Use Google translate if no translation agent configured (#TT03424/26)
> -	CO - comparazione riclassificazioni con dati del controlling, revisione calcolo formule quando si visualizzano i dettagli dei periodi (#TT04180/26)
> -	FI - Comunicazione liquidazione periodica IVA: revisione della proposta trimestre in caso di IVA trimestrale (#TT04188/26)
> -	FI - contabilizzazione chiusura automatica conti, revisione gestione centri di costo in riapertura assestamenti (#TT04227/26)
> -	FI - corretto bug che generava un errore caricando un cespite completamente ammortizzato. Rimossa obbligatorietà del tipo deducibilità ( #TT04019/26)
> -	FI - Nella form di ricerca Partite è stato aggiunto il pulsante di gestione dei ‘Livelli autorizzativi’, inoltre è stato aggiunto il filtro di ricerca per il livello autorizzativo. **Attenzione! Questa modifica può impattare sui profili** (#TT03822/26)
> -	FI - Stampa lettere di sollecito - Risolta l’anomalia di arrotondamento sui valori monetari (#TT00361/25)
> -	Maui - risolto caso per cui all’apertura dell’applicazione mobile si verificava un’eccezione di tipo Company ID mismatch, dovuto a delle start up forms impostate per l’utente (#TT04080/26)
> -	MAUI: Exception on Company ID mismatch (#TT04080/26)
> -	MES - Manufacturing Execution System: corretta anomalia che, in una commessa multiprodotto, non permetteva la modifica di una commessa non esaminata se nella stessa commessa multiprodotto fosse presente una commessa esecutiva (#TT03664/26)
> -	MES Solution - Risorse di produzione di tipo Centro di lavoro: è stato implementato un nuovo flag “Gestione UDC”: se attivato propone automaticamente, nel tabulatore Etichette, le Unità di Carico necessarie per contenere gli articoli prodotti sulla base dei parametri inseriti nell’anagrafica dell’articolo prodotto tabulatore Approvvigionamento o nel tabulatore Pesi/Dimensioni sezione Tipo UDC (#TT03783/26)
> -	MS - AFCS. Eliminato messaggio errore per segnalazioni in setup su centri semi automatici (#TT04207/26)
> -	MS - Costificazione commesse - dettaglio costi modificato il nome della colonna “Quantità” in “Quantità prevista” e aggiunta nuova colonna “Quantità effettiva” (#TT03663/26)
> -	MS - Dichiarazioni di produzione: corretta l’anomalia che non permetteva il consumo di materiali gestiti a Numeri seriali a fronte di Giacenza disponibile (#TT03997/26)
> -	MS - Generazione commesse di produzione: è possibile generare nuove Commesse di produzione di Articoli archiviati, inseriti forzatamente o antecedentemente all’archiviazione, in Ordini cliente (#TT03792/26)
> -	MS - M.R.P.: corretta anomalia che generava ordini pianificati non necessari sulla base di disponibilità sufficienti a coprirne il fabbisogno (#TT03908/26)
> -	MS - M.R.P.: la proposta del Reintegro scorta ora viene considerato solamente se l’articolo, nei propri Parametri MRP, ha una Politica di gestione a Scorta e il flag di Reintegro scorta minima è indicato (#TT03942/26)
> -	MS - Pianificazione generale - Corretta anomalia che considerava errate, negli ordini pianificati di produzione, le quantità impiego di materiali alternativi presenti in distinta base (#TT03631/26)
> -	MS - WebAPI importo ordini pianificati - corretto bug che non importava correttamente il tipo approvvigionamento del ordine (#TT04128/26)
> -	MS - Costificazione Commesse di Produzione:
>> - corretto il valore del costo unitario preventivo di ogni singolo livello calcolato come divisione tra il costo totale preventivo e quantità prevista;
>> - non viene più visualizzato il costo unitario consuntivo:
>>> - degli ordini di produzione fintanto che non viene dichiarata una quantità di semilavorato o prodotto finito da ultima fase movimentabile;
>>> - dell’articolo della commessa di produzione fintanto che non viene dichiarata una quantità del documento di primo livello;
>>> - della Commessa di produzione;
>> - apportate le suddette modifiche anche nel report “Costificazione commessa” (#TT03662/26)
> -	PM - MAUI - widget progetti - ricerca progetti, corretta casistica per cui non sempre era visibile tutta la struttura gerarchica del progetto (#TT03789/26)
> -	PM - WEB - dichiarazione attività, risolto caso per cui il flag Fatturabile nelle Spese sostenute, una volta abilitato, non si riusciva a disabilitare (#TT03853/26)
> -	SCS - Cambio fornitore ordine conto lavoro: ottimizzata procedura di cambio fornitore se eseguita in riga articoli (#TT04127/26)
> -	SCS - Valorizzazione Rientro di conto lavoro: ottimizzata procedura di valorizzazione con flag attivo "movimenti per fasi standard" nei parametri iniziali di magazzino (#TT03941/26)
> -	SD - Flag prezzo manuale: ottimizzata procedura che riporta flag di prezzo manuale da ordine cliente - picking - DDT (#TT04001/26)
> -	SD - Pagamenti in fattura: a seguito della valorizzazione del DDT di vendita, ottimizzate modifica e inserimento di righe in tab pagamenti. **Attenzione! Questa modifica può impattare sui profili** (#TT04046/26)
> -	SD/SCM - Valore colli: ottimizzato calcolo colli nel ciclo attivo e passivo (#TT03987/26)
> -	SH - Chart of Accounts fix when FSLedgerAccount object is extended (#TT03465/26, #TT03996/26)
> -	SH - Proponi dati: ottimizzato il caricamento automatico dei dati anagrafici all’inserimento della Partita IVA (#TT03935/26)
> -	SH - MAUI - corretta possibilità di filtrare per cliente nelle varie form di ricerca (#TT03983/26)
> -	Solved problem to refactor script for private functions
> -	WF - in caso di attività obbligatorie nello stato del workflow, l’avanzamento di stato viene bloccato se non sono completate tutte le attività previste (#TT03615/26)
> -	WM - Inventario quantità valorizzato - aggiunta possibilità di storicizzare a costo medio/ultimo da anagrafica articoli (#TT04014/26)
> -	WM - Liste di trasferimento UDC: Corretta mancata movimentazione in ubicazione di partenza per UDC aggiunte successivamente (#TT04161/26)
> -	WM - WebApi ImportWarehousePosting: Corretta importazione movimenti di scario con lotti a prelievo manuale come se fossero fifo (#TT03888/26)
> -	WMS - Spunta Picking: Corretta visualizzazione giacenze disponibili per articoli senza giacenza (#TT03995/26)
> -	WMS - Gestione Spunta: Corretto prelievo incrementale in UDC con articolo presente su più righe (#TT04099/26)
> -	WMS - Spunta Picking: Inibito cambio riga se lettura barcode restituisce un valore non valido (#TT02639/26)
> -	WMS - Spunta Picking: In lettura barcode dell'ubicazione non viene impostata l'ubicazione di carico se coincide con quella di scarico (#TT04105/26)

### Patch 804.022 - 21/09/2026

> -	ARM- Corretta visualizzazione degli stati di workflow se soggetti a personalizzazioni (#TT03985/26)
> -	BZ - Ottimizzazione del salvataggio degli schemi di importazione Excel customizzati (#TT03944/26 / #TT03784/26)
> -	CO - revisione calcolo comparazione riclassificazioni su dati del controlling con modelli che hanno nodi di tipo ‘somma dei figli’ con formula null (#TT03629/26)
> -	CPM- conto in marginalità di vendita prodotto (#TT03252/26)
> -	CPQ- Corretto problema di duplicazione distinte nella configurazione anche quando non richiesto. Corretto problema di duplicazione di alcuni tipi di Extra Data. Risolto problema di generazione Ri. Ba. per prototipi figli in configurazione.
> -	FI - corretto bug nel calcolo utilizzo fidi che non rappresentava correttamente le partite nate da registrazioni contabili provvisorie successivamente convertite in registrazioni definitive ( Fluentis.FluentisErp.Core.PM.Projects.ReadWrite.Algorithms TT03522/26)
> -	FI - creazione registrazioni da file Sdi, revisione gestione segni per note di credito che nel file Sdi sono negatiFluentis.FluentisErp.Core.PM.Projects. ReadWrite.AlgorithmsTTporto della data nella procedura “Calcola piano di ammortamento” (#TT03990/26)
> -	FI - Giroconto partite: Revisionata la procedura di giroconto partite per gestire correttamente i casi in cui viene inserita direttamente la data di scadenza nella partita, anziché la soluzione di pagamento (#TT03729/26)
> -	FI - Registrazioni Contabili: revisione della procedura di compensazione delle partite all’interno della registrazione contabile (#TT03839/26)
> -	FI - Risolto un errore nella gestione F24 che impediva la contabilizzazione quando il tipo di ritenuta non aveva associato il corretto conto Erario e andava a reperirlo da un'altra società (#TT03955/26)
> -	FI - Risolto un problema nella creazione automatica del riepilogo Intrastat Vendite che causava un errore dopo la selezione di una fattura di vendita (#TT04004/26)
> -	PM - calcolo SAL di progetto - codici PRCC006/ PRCC008/ SLSP006/ SLSP007 relativi alle spese o sconti finali nelle fatture di acquisto e vendita. Corretto caso per cui i valori venivano moltiplicati per ogni riga fattura invece di essere ripartiti in base al valore economico della riga fattura/wbs (#TT03943/26)
> -	PM - progetti - corretto caso in cui nella tab riepiloghi i campi Totale imponibile attivo, totale IVA attivo, Totale attivo non si aggiornavano (#TT03589/26)
> -	SCM- Storno DDT e relativa valorizzazione: modificata logica di storno DDT con quantità negative considerando anche disponibilità di lotti e serial number (#TT03277/26)
> -	SCS- Valorizzazione rientro c/lavoro: ottimizzata procedura di creazione fattura da rientro con lotti e serial number (#TT03926/26)
> -	SD - Pesi e volumi: ottimizzato allineamento dati tra tab Articoli e tab Trasorto per i campi pesi e volumi in DDT, fatture di vendita ed ordini clienti. **Attenzione! Questa modifica può impattare sui profili** (#TT03961/26)
> -	SD - Stampa bilancino di fatturazione: revisione del report con visualizzazione delle spese di incasso associate alle scadenze delle fatture (#TT03671/26)
> -	SD - Implementati serial number nelle chiamate WebApi DDT e SalesInvoice (#TT03919/26)
> -	SD - Implementato lo scarico automatico da WebApi per DDT e Fatture di Vendita (#TT03821/26)
> -	SH - rilascio prima versione fast start per localizzazione FR. Allineamento tecnico fast start IT, SM, CH, US, ES (#TT03941/26)
> -	WM - Spedizioni: Valorizzazione destinatario e destinazione da Ordini Cliente (#TT04186/25)
> -	WMS- Ricevimento Merce: Aggiunto nuovo algoritmo customizzabile AfterPrintFormIsClosed (#TT03721/26)
> -	WMS- Ricevimento Merce: Ricalcolo totali nel caso di aggiornamento riga DDT da quantità cumulativa UDC (#TT03725/26)
> -	WMS Maui - Spunta Picking: Migliorata gestione del layout in form di ricerca (#TT03762/26)

### Patch 804.0021 - 11/09/2026

> -	ARM- Ensure Role Rights cleanup before Role deletion
> -	BZ - Corretto il recupero del file XML da inviare a Bizlink nei casi di rigenerazione del tracciato.
> -	BZ - Quando, per lo stesso documento (fattura di vendita o integrazione fattura di acquisto), viene generato più volte il file XML destinato a Bizlink, il sistema ora utilizza il file presente nella DocumentAttachment anziché quello registrato nel log, garantendo l'invio della versione più aggiornata del documento (#TT03858/26)
> -	MES- Manufacturing Execution System: corretta anomalia in dichiarazione di produzione che, inserito un Serial Number nel tab materiali, non riportava in automatico il Lotto associato (#TT03616/26)
> -	MS - AFCS. Il prelievo parziale di un componente è inibito se non c'è almeno un ordine di produzione attivo per lo stesso (#TT03865/26)
> -	MS - AFCS. Il tab degli errori e warnings in importazione ha ora delle colonne che permettono di filtrare in base al tipo di messaggio (#TT03473/26)
> -	MS - AFCS. Ora sono possibili i prelievi parziali anche da magazzini alternativi (#TT03786/26)
> -	MS - Parametri MRP articolo: corretta la visualizzazione di alcune informazioni nell’elenco presente nel tabulatore Parametri di Acquisto/Conto lavoro (#TT03755/26)
> -	PM - WEB - planner, risolto caso per cui veniva mostrato nel calendario delle risorse anche la root per l'intera durata configurata nella tab Pianificazione servizio (#TT03735/26)
> -	PM - webapi importazione/update interventi - risolto caso per cui impostando una riga di progetto in testata intervento, veniva importato solo il progetto ma non la riga di progetto. In update intervento, risolto caso per cui dava messaggio di riga ID servizio non trovato nel caso di riga servizi con sconti (#TT03351/26)
> -	QY - Reclami e Non conformità: sono stati creati i reports per elencare i soggetti coinvolti nei rispettivi documenti.
> -	Risolto problema per Fiscalizzazione Croata per certificato non valido e estrazione info da FormattedNumber
> -	SCS- Gestione conto logistico: Estesa possibilità di inserire le proprietà legate al Conto (Account) da object navigator su form “evasione da ordini” (#TT03752/26)
> -	SD - Modifica della logica di esportazione fatture elettroniche xml Localizzazione San Marino. Non viene più letto, nella tabella Aliquote e modalità IVA, il flag Repubblica di S. Marino (obsoleto) Per la gestione dell’IVA monofase verrà letto unicamente l’ISO code della nazione connessa ai codici iva (SM) e nel caso di IVA monofase a valore fisso il campo Valore fisso.(#TT03814/26)
> -	SD - In sales invoice for croatian localization, removed POS register field requirement when using Fiscalization button. Now data is taken from the formatted number, that must be structured like invoiceN/N/N or invoiceN-N-N (#TT03751/26)
> -	SH - MAUI - calendario generale, reso maggiormente evidente il mese su cui si sta lavorando, in modalità schermo verticale ed orizzontale (#TT03600/26)
> -	WM - Duplicazione Articoli: Ottimizzata procedura su tab Pesi/dimensioni - sezione Volume (#TT03768/26)
> -	WM - Lista Prelievo/Trasferimento UDC: Disabilitato controllo su UDC scaricate in Spunta ed escluse le righe UDC con quantità zero (#TT03898/26)
> -	WM - Picking - Generazione DDT/Fattura: Inibita creazione DDT/Fattura nel caso in cui tutte le righe spuntate siano già state spedite mentre le rimanenti non sono state ancora state spuntate (#TT03862/26)
> -	WM - Struttura Costi Movimenti: considerato anche il caso di passaggio per il picking nell'attribuzione dei costi acquisto nello scarico dei documenti di vendita (#TT02058/26)
> -	WMS - Conferma Trasferimento UDC: Abilitata conferma trasferimento di Liste già in DDT (#TT03490/26)
> -	WMS - Spunta Picking: Corretta visualizzazione delle righe di spunta nel comando Dettaglio della scheda Articoli (#TT03836/26)
> -	WMS - Rettifica UDC: Corretto errore in presenza di extension sull’oggetto dettaglio UDC (#TT03806/26)
> -	WMS - Ricevimento Merce: corretta valorizzazione costi per articoli senza listino (#TT03725/26)

### Patch 804.0020 - 07/09/2026

> -	ARM- Ensure user form is read-only for non-admins
> -	BZ - Possibilità di modificare un documento di BizLink (#TT05240/25)
> -	CPM- per la solution CPM, modifiche agli elementi di margine per aggiungere la ‘item nature’ e i link a query, datasource e script. Revisione della procedura di calcolo e della form di visualizzazione dei risultati dei margini (nuovi filtri, nuove colonne, griglia con i dettagli) (#TT03252/26)
> -	CPQ- Importazioni Di.Ba. Nelle configurazioni principali. Aperura Di-Ba. Al termine di una configurazione.
> -	FI - causali di contabilità, aggiunto flag di esclusione della Lipe (campo imponibile VP2) Il flag è attivo solo per causali con tipo movimento vendita (codici 11, 12, 13, 15, 18, 21, 29) **Attenzione! Questa modifica può impattare sui profili** (#TT03515/26)
> -	FI - nuove api di contabilizzazione fatture di acquisto e vendita (#TT01389/26)
> -	MES- Rilascio Ordini di produzione: sono state create le API operations per eseguire le procedure di Rilascio Ordini di produzione (ReleaseProductionOrders) e relativo Ripristino (RollbackProductionOrder) (#TT03613/26)
> -	SD - Assegnazione Agenti: Aggiornamento massivo della "Data di fine validità" per clienti con lo stesso agente (#TT03724/26)
> -	MS - M.R.P.: risolta l’eccezione che si verificava durante l’elaborazione di specifici articoli gestiti per Sito di produzione, in presenza di Siti produttivi non gestiti (#TT03673/26)
> -	PM - Descrizione data storno fattura di acconto: aggiornata la descrizione della riga di storno, con data nel formato GG/MM/AAAA (#TT03667/26)
> -	PR - corretto il calcolo delle scadenze nel cashflow per purchase demand, purchase order, sales order, subcontractor order, subcontractor return quando le condizioni di pagamento prevedono più righe con percentuale.(#TT03739/26)
> -	Risolto problema di lettura della configurazione per HubSanMarino
> -	SCM- Object navigator: estesa proprietà a standard per visualizzare anno e numero di commessa per gli articoli in conto lavoro (#TT03702/26)
> -	SD - Ordini clienti: ottimizzata procedura creazione nuovo ordine cliente da ribbon menù (#TT03758/26)
> -	SD - DDT e Fatture di Vendita: Migliorata gestione del campo colli: reimpostando il valore in riga a 0 viene ricalcolato al salvataggio mentre se messo a blank o a qualunque altro valore rimane tale (#TT03759/26)
> -	SH - Pannelli contestuali: apertura delle form ora considera la verticalizzazione (#TT00931/26)
> -	WM - Gestione UDC - Rollback carico: Corretto controllo su segnalazione di produzione (#TT03503/26)
> -	WM - Picking - Generazione DDT/Fattura: Rivisti controlli e relativi messaggi di errore pre-esecuzione (#TT03620/26)
> -	WM - Valorizzazione distinta base: modificato riferimento dell’articolo includendo la classe (#TT03722/26)
> -	WMS - Spunta Picking: Corretto aggiornamento stato in cancellazione di una riga spunta (#TT03749/26)
> -	WMS - UDC: Nuova funzione “Aggiungi/Togli articoli” su UDC (#TT03655/26)

### Patch 804.0019 - 31/08/2026

> -	ARM - Cambio Stato Workflow da Task Supervisor: Nessuna transazione trovata (#TT03549/26)
> -	PR - le contabilizzazioni del modulo Pagamenti fornitori ora prevedono l’opzione di contabilizzazione provvisoria. **Attenzione! Questa modifica può impattare sui profili** (#TT03577/26)
> -	SCM - Purchase Orders: risolta anomalia che non riportava il conto logistico nel DDT Acquisto generato a partire dal ricevimento merci (#TT03570/26)
> -	SD - Ottimizzata l’apertura degli ordini clienti per garantirne un corretto funzionamento (#TT03696/26)
> -	SD - Revisione della procedura di acquisizione delle scadenze fatture (#TT03548/26)
> -	SD - Tassi di cambio: nella creazione documentale tramite procedura, il sistema erediterà il tasso di cambio disponibile più recente rispetto alla data del documento (#TT03520/26)
> -	WM - Analisi disponibilità: corretta visualizzazione in alcuni casi di componenti scaduti (#TT03047/26)
> -	WM - Gestione UDC: Inibito carico e rollback del carico se UDC generata da spunta picking (#TT01628/26)
> -	WM - Liste di Trasferimento UDC: Corretto controllo UDC già presente quando inserita prima della riapertura della form (#TT03680/26)
> -	WM - Liste Trasferimento UDC: Codici terzista proposti filtrati per tipo fornitore (#TT03675/26)
> -	WM - Piani di Carico: Risolta anomalia in form Piani di Carico che invertiva i valori di volume e portata massima ricavati dall’automezzo utilizzato (#TT03621/26)
> -	WMS - Giacenza UDC: impossibilità di scorrere i risultati (#TT03650/26)
> -	WMS Maui - Rettifica UDC: Reso editabile il campo quantità (#TT03656/26)

### Patch 804.0018 - 28/08/2026

> -	Fatturazione elettronica San Marino - Documenti di acquisto in entrata: Implementato un controllo sul codice COE ricevuto tramite HUB o provider esterni per garantirne il formato a 5 caratteri utilizzato nella generazione del file XML (#TT03676/26)  
Regole applicate:  
>> -	**5 caratteri**: nessuna modifica.
>> -	**Meno di 5 caratteri**: aggiunta di zeri a sinistra.
>> -	**Più di 5 caratteri**: utilizzo degli ultimi 5 caratteri a destra.
>> -	L'intervento garantisce una gestione uniforme dei codici COE ricevuti con formattazioni non conformi o privi degli zeri iniziali.  
> - WMS - Gestione Spunta: abilitata la selezione di ubicazioni di prelievo con giacenza negativa (#TT03674/26)  
> - WMS - Liste di Traferimento: la finestra di terzisti proposti taglia il primo elemento (#TT03677/26)

### Patch 804.0017 - 27/08/2026

> -	PM - progetti - corrette alcune casistiche che incidevano sul conteggio giorni assegnati, previsti, pianificati, eseguiti nella testata progetto (#TT03192/26)  
> -	SCM - Corretta visualizzazione delle righe di chiusura tabelle in Documenti Acquisto in entrata (#TT02657/26)  
> -	SCM - Corretta anomalia chiamata Web Api ImportPurchaseDeliveryNotes (#TT02653/26)  
> -	SCS - Corretta anomalia importazione Web Api ImportSubcontractorReturns (#TT03441/26)
> -	WMS maui - Corretto visualizzazione contatti proposti durante la digitazione che tagliava il primo elemento in alcune circostanze (#TT03677/26) 

### Patch 804.0016 - 26/08/2026

> -	WMS - Giacenza UDC: impossibilità di scorrere i risultati nel dettaglio UDC (#TT03650/26)  
> -	WMS - Gestione Spunta: Implementato lo spostamento dell'UDC quando spuntata interamente (#TT03438/26)

### Patch 804.0015 - 25/08/2026

> -	WMS - Fix WMS Confirm Picking focus (#TT3438/26)

### Patch 804.0014 - 25/08/2026

> -	WMS - Gestione Spunta: Implementata la spunta dell'UDC intera su una nuova registrazione di carico (#TT03438/26)  
> -	WMS - Giacenze UDC: Aprendo il dettaglio UDC al ritorno la form non risponde più (#TT03646/26)

### Patch 804.0013 - 25/08/2026

> -	CO - Risolto un bug nella stampa "Bilancio infrannuale a sezioni contrapposte" che non visualizzava correttamente i saldi dei conti con il flag "Mostra anagrafiche" disattivato (#TT03308/26)
> -	CO - Valorizzazione acquisti e vendite, soluzione errore su collection partite/pagamenti e flag iva sospesa (#TT03007/26)
> -	FI - Ammortamento cespiti: revisione della logica di proposta dei dati nel filtro “Materiale/Immateriale” della form di ammortamento cespiti. **Attenzione! Questa modifica può impattare sui profili** (#TT03341/26)
> -	FI - Correggi nella procedura di Scritture assestamento (#TT03632/26)
> -	FI - Corretto bug nella contabilizzazione fatture di vendita, che generava un falso avviso di squadratura tra partite e saldo contabile, quando contenevano partite di anticipo già incassate (fattura di acconto con partite da mantenere chiuse) e nella fattura era contenuta più di una partita di anticipo (#TT03396/26)
> -	FI - Creazione automatica Intrastat: revisione della procedura di creazione Intrastat da fatture (#TT03355/26)
> -	FI - Load 0 value SCM Invoice in Intrastat, rewrite logic from SP (#TT05318/24)
> -	FI - ottimizzazione ammortamento cespiti e procedura di rollback (#TT03362/26)
> -	FI - per la dichiarazione iva della localizzazione spagnola, modifiche alla cancellazione del modello (#TT03385/26)
> -	FI - Risolto un bug nella fatture di acquisto che non riportava nel riepilogo scadenze la "Posizione partita" impostata sulla relativa scadenza di partita (#TT03411/26)
> -	FI - Risolto un bug nella procedura "generazione solleciti" che assegnava lo stesso numero ai solleciti (#TT03519/26)
> -	FI - Corretta anomalia anteprima stampa Lettere di sollecito (#TT03432/26)
> -	Framework-Corretta anomalia profili (#TT03499/26)
> -	Impostato filtro automatico su form Implosione component se aperta tramite context panel. Filtra per l’articolo selezionato (#TT03435/26)
> -	MS - M.R.P.: corretta la logica di calcolo della proposta di creazione dell’Ordine pianificato di copertura del fabbisogno, che non considerava correttamente la giacenza e la domanda dei documenti (#TT03574/26)
> -	MS - AFCS. Eliminato warning per centri di lavoro da schedulare a capacità infinita se ci sono macchine ad essi associate (#TT03416/26)
> -	MS - AFCS. In caso di tempi attrezzaggio su fasi in centri di lavoro senza macchine, sebbene siano impropri, non generano blocchi di schedulazione (#TT03415/26)
> -	PM - interventi - resa disponibile stampa rapportino che può essere firmata da applicazione mobile ed inviata via email, utilizzando un testo predefinito.
> -	PM - duplica interventi da planner e da pianifica risorse - collegati al nuovo diritto utente che gestisce la duplica anche dalla griglia di ricerca interventi (#TT03516/26)
> -	PM - Interventi - Piano di fatturazione. Con l'opzione "Includi ore di viaggio nei servizi" attiva, corretto il criterio di ricerca dell'articolo fuori orario per le ore di viaggio. L'articolo viene ora individuato a partire dall'articolo di servizio che include le ore di viaggio, anziché dall'articolo spesa "Ore viaggio" (#TT03498/26)
> -	PM - interventi - risolto caso per cui le spese sostenute marcate come spese da fatturare, riportavano i valori corretti ma non veniva calcolata la colonna Totale fatturabile (#TT03114/26)
> -	PR - generazione automatica Cash flow, revisione attivazione pulsante di creazione (#TT03370/26)
> -	QY - Piani di controllo: risolto il problema di timeout che si verificava in presenza di un elevato numero di righe di articoli associate alla visualizzazione del relativo tabulatore (#TT03551/26)
> -	SCM - Duplica Manutenzione Listini: Ottimizzata la procedura di ricerca e anche l'applicazione degli arrotondamenti nelle procedure di aggiornamento dei prezzi (#TT03431/26)
> -	SCM - Valorizzazione DDT di Acquisto/Rientro: Aggiunto messaggio di blocco in multi-selezione se uno dei documenti è aperto da un altro utente (#TT03028/26)
> -	SCM - Corretta visualizzazione stampa registro SDI (#TT02657/26)
> -	SCM - Corretta anomalia nella selezione documenti nella form di ricerca Documenti Acquisto In Entrata (#TT03497/26)
> -	SCS - Duplica Manutenzione Listini: Ottimizzata la procedura di ricerca e anche l'applicazione degli arrotondamenti nelle procedure di aggiornamento dei prezzi (#TT03431/26)
> -	SD - Duplica Manutenzione Listini: Ottimizzata la procedura di ricerca e anche l'applicazione degli arrotondamenti nelle procedure di aggiornamento dei prezzi (#TT03431/26)
> -	SD - Fix WebApi Sales documents-AreComputedFieldsUpToDate problem (#TT1258/21)
> -	WM - Web API GetItemsStock: Ripristinato funzionamento del filtro per descrizione (#TT03056/26)
> -	WMS - Gestione Spunta: Implementata la spunta dell'UDC intera su una nuova registrazione di carico (#TT03438/26)
> -	WMS - Giacenza UDC: Corretto numero UDC e filtro ubicazione in dettaglio (#TT03407/26)
> -	WMS - Spunta Picking: Aggiunta in form e al barcode l'Ubicazione di carico della spunta, viene proposta quella della causale di carico (#TT03580/26)
> -	WMS - Rettifica UDC: Aggiunta nota giustificativa da riportare sul movimento di magazzino (#TT03405/26)
> -	WMS - Ricevimento merce: Corretto calcolo del numero UDC su ordini di anni precedenti (#TT00077/26)

### Patch 804.0012 - 07/08/2026

> -	Framework- corretta anomalia stato di transizione workflow (#TT03512/26)  
> -	WMS- Fix Maui WMS Confirm Picking focus (#TT1258/21)

### Patch 804.0011 - 06/08/2026

> -	ARM - Fix JSON schema generation for one-to-one import/export node(#TT03295/26)
> -	ARM - Handle null SQL query parameters (#TT03191/26)
> -	CRM - campagne marketing, rese visibili colonne relative a Data promemoria, Note promemoria, data creazione lead, marketer referente, prossimo utente (#TT03250/26)
> -	Crm - fix sending additional information to api
> -	CRM - inserimento appuntamento a calendario da Visit report, risolto caso specifico in cui si verificava un’eccezione in presenza di un calendario senza nome e date inizio-fine (#TT03484/26)
> -	FI - Tabella 'Fornitori di servizi di pagamento', modifica codici standard di Stripe
> -	MS - AFCS - i DDT aperti non venivano importati. Nel tab ordini fornitori è stata aggiunta una colonna che indica il tipo documento (Rda, Ddt, ordine effettivo, ordine pianificato) (#TT02985/26)
> -	MS - Eccezioni di calendario: è stato disabilitato il filtro sulla Categoria presente nella riga filtro dell’elenco, in quanto la funzionalità non è supportata per il relativo tipo di dato (enum) e il suo utilizzo generava un errore. Il filtro sulla Categoria è stato pertanto spostato e reso disponibile nel filtro dati (#TT03422/26)
> -	MS - M.R.P.: corretta la logica di calcolo che non considerava l’impiego dei materiali in una fase di lavoro specifica creando un doppio impegno di tali materiali se tale fase aveva una data inizio diversa da quella dell’ordine pianificato (#TT03502/26)
> -	MS e MES - Ordini pianificati e di produzione: ora, il pulsante [Completamento dati ordine] riporta i materiali anche se la quantità da produrre è zero. I materiali inseriti avranno la quantità totale da impiegare pari a zero (#TT03412/26)
> -	MS e MES - Pianificazione, Rilascio Ordini pianificati e Completamento dati ordine: corretta l’errata proposta del magazzino e della causale di versamento se specificato il Sito produttivo associato alla Macchina utilizzata nell’ultima fase movimentabile o associato alla Commessa di produzione (#TT03350/26)
> -	PM - progetti - corrette alcune casistiche che incidevano sul conteggio giorni assegnati, previsti, pianificati, eseguiti nella testata progetto (#TT03192/26)
> -	QY - Non conformità: nell’elenco del filtro di ricerca ora è possibile aggiungere anche il riferimento alla macchina utilizzata nella lavorazione di produzione dove è stata riscontrata la non conformità (#TT03429/26)
> -	SCM- Correzione della scadenza della fattura nella procedura di valorizzazione delle bolle di consegna acquisti.(#TT03445/26)
> -	SCM\SD: PriceManagementPurchaseDiscountCategory and PriceManagementSalesDiscountCategory -increase Code dimension. **Attenzione! Questa modifica può impattare sui profili** (#TT01270/26)
> -	SD - FE SM modification for Vat registration code logic(#TT03493/26)
> -	SD - Ordini clienti: ottimizzata esplosione Distinta Base su riga articoli (#TT02610/26)
> -	SD - Scarichi di magazzino, revisione valorizzazione tabella della struttura costi (#TT02058/26)
> -	SD - Scarico mazzino: Implementata scarico DDT di lotti e serial number a posteriori rispetto all'emissione Fattura di vendita (#TT03462/26)
> -	SD - Storno DDT e relativa valorizzazione: modificata logica di storno DDT con quantità negative considerando anche disponibilità di lotti e serial number (#TT03298/26)
> -	SD - evasione progetti nelle offerte, corretto ordinamento righe progetto nell’help di evasione in modo che rispetti l’ordine delle wbs (#TT03318/26)
> -	SH - Automatic refresh of dashboards/pivots (#TT04763/24)
> -	WM - Correzione della logica di filtraggio per codice articolo nel report Inventario Fisico Valutato in presenza del check Lotti (#TT03401/26)
> -	WM - Piani di Carico: Corretta unità di misura del volume incoerente in preparazione piano di carico (#TT03386/26)
> -	WM - Piani di Carico: Corretto filtro Zona Consegna nel tab Ordini Clienti. **Attenzione! Questa modifica può impattare sui profili** (#TT03387/26)
> -	WM - Piani di Carico: modificando la quantità articoli nella scheda ordini clienti ora riporta la modifica nella scheda Preparazione (#TT03384/26)
> -	WM - Registrazioni di Magazzino: Corretto messaggio di Serial Number scaricato anziché non disponibile (#TT03410/26)
> -	WM - Stampa Inventario Valorizzato: Corretta impossibilità a stampare periodi antecedenti all’ultima valorizzazione (#TT02525/26)
> -	WMS Maui - Aggiunto widget per FSProductionOrderPhase (#TT03373/26)

### Patch 804.0010 - 30/07/2026

> -	ARM - gestione BPMN, revisione cancellazione script e salvataggio modifica (#TT03241/26)
> -	CPM - Calculation of margins inside CPM (#TT03252/26)
> -	CPM - Rilascio stampa standard per form "Marginalità di vendita prodotto" nel CPM
> -	CPQ - Modificata la generazione delle distinte in prototipi nel configuratore con apertura distinta generata. Aggiunta la possibilità di importare distinte nelle configurazioni principali. Aggiunta la duplicazione delle distinte per gli articoli (#TT03290/26, #TT03349/26)
> -	FI - Amministrazione Ricerca Conto per descrizione (#TT03281/26)
> -	FI - corretto bug nella stampa Verifica dichiarazione i intento con dettagli relativamente ai compensi percipienti: Non venivano valorizzate correttamente le colonne Fatturato e Registrato, sommando i valori (#TT02312/26)
> -	FI - correzione ai codici riferiti al campo Riga dichiarazione fiscale, nella sezione Specifiche per Dichiarazione, della tabella Aliquote e modalità iva. In precedenza i codici erano errati e non permettevano la corretta esecuzione della stampa di riferimento (#TT02906/26)
> -	FI - Gestione data fine validità delle Nomenclature Combinate (#TT03142/26)
> -	FI - nelle righe di dettaglio dei compensi la modifica delle date competenza ora va ad aggiornare la riga collegata dell’analitica (#TT03150/26)
> -	FI - Registrazioni contabili: revisione della logica di proposta automatica del campo "Materiale/Immateriale" durante la contabilizzazione automatica delle fatture di acquisto cespiti. **Attenzione! Questa modifica può impattare sui profili** (#TT03017/26)
> -	FI - Revisione label utile/perdita di fine sezione nel caso di comparazione con risultati opposti (#TT03315/26)
> -	FI - webapi su oggetto FSPosting, tolto vincolo di compilazione della proprietà FSPosting.Account (#TT02929/26)
> -	MS/WM - Pianificazione generale e Analisi disponibilità: gestione domande e offerte per le Attrezzature in Pianificazione generale.(#TT01328/26)
> -	SCM - Corretto l’allineamento degli indirizzi inseriti nel tab Destinazione della testata dell’ordine fornitore (#TT03325/26)
> -	SCS - Ordini di conto lavoro: ottimizzata apertura documentale (#TT03342/26)
> - SCS - Corretto registrazione di magazzino errata per Rientro di C/L con quantità lotti parziale (#TT02559/26).
> -	SD - La cancellazione della fattura di vendita ora elimina eventuali calcoli margini prodotto presenti nella soluzione CPM (#TT03393/26)
> -	SH - Corretta anomalia nel salvataggio del flag "Fatturazione elettronica" in anagrafica contatti (#TT03344/26) Modificato metodo di verifica firma dei pagamenti STRIPE
> -	SH - Risolto bug per generare un namaspace valido per gli script
> -	SH - Fix DepartmentId type for account widget (#TT03414/26)
> -	SH - Fix stable sorting for grid export (#TT02877/25)
> -	WM - Analisi disponibilità: corretto errore di timeout in caricamento dettagli per articoli aventi distinte con numerosi componenti fittizi (#TT03051/26)
> -	WM - Differenze inventariali: Aggiunti flag nella sezione filtro per l'attivazione in griglia delle colonne con i costi dell’articolo (#TT01224/26)
> -	WMS - Ricevimento Merce: Allineate label in griglia UDC su Maui e WPF (#TT02777/26)

### Patch 804.009 - 24/07/2026

> -	BZ - Import Excel Movimenti Contabili: corretto il tracciato di import Excel per il riporto delle date di competenza economica (#TT03076/26)
> -	Add configuration for Office365 two factor autentication
> -	Aggiunta sezione Class Context negli script del configuratore
> -	CO - nella procedura Valorizzazione acquisti e vendite dentro le Chiusure infrannuali, modifica della gestione analitica per la dimensione progetti (#TT03218/26)
> -	CPM - New features inside CPM (#TT02549/26)
> -	FI - Compensi: revisione della gestione del campo "Descrizione Movimento" all'interno dei compensi (#TT03004/26)
> -	FI - inserito nuovo parametro generale “FS-PR-DocFinancePostingDelete”, se impostato a true allora le registrazioni create da DocFinance sono cancellabili dalla ricerca registrazioni/movimenti contabili (#TT02000/26)
> -	FI - Risolto bug nei campi di filtro Da Data Pagamento A Data pagamento, nella form del report Ritenuta d'acconto, i quali non filtravano correttamente i dati (#TT02731/26)
> -	Inoltre, se in fase di dichiarazione di produzione viene dichiarato un parziale, è possibile nell’ordine di produzione ridurre la quantità del lotto del materiale fino a pareggiare la quantità consumata in dichiarazione (#TT03016/26)
> -	MES - All’interno dei tab lotti dei materiali dell’ordine di produzione, nel caso venga inserito un primo lotto e si indichi una quantità parziale, nel momento in cui si inserisce il secondo lotto viene proposta la quantità residua e non più quella totale.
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
> -	Rilascio import excel standard per la procedura del Budget
> -	SCS - Ordini conto Lavoro: La ripresa dei prezzi dai listini di conto lavoro avviene considerando i prezzi in unità di misura alternativa e la priorità di ricerca standard di prezzi e sconti (#TT1847/26)
> -	SD - DDT di Vendita: consentita possibilità di cambio vettore dopo aver effettuato lo scarico del documento (#TT03289/26)
> -	SD - Griglia pagamenti dentro liquidazione agenti, in caso di pagamento avvenuto o scadenza maturata, la griglia non è più editabile nei valori e mostra correttamente la quota parte maturata nella liquidazione in us. **Attenzione! Questa modifica può impattare sui profili** (#TT04671/24)
> -	SD - Listini di vendita: allineata la struttura grafica agli altri listini presenti per garantire uniformità dell'interfaccia e maggiore coerenza nella consultazione.(#TT03070/26)
> -	SD - Listini di Vendita: Corretta configurazione campo SDSPLIED_ExtraDataValue in ExtraData presenti su articolo (#TT03220/26)
> -	SD - Modificato il comportamento della stampa Provvigioni maturate che non gestiva correttamente alcune casistiche di scadenze derivanti da fatture e note di accredito raggruppate negli effetti attivi e modifica della logica per la maturazione della provvigione sulle partite pagate; se inserite in un effetto attivo la maturazione segue la data scadenza effetto (#TT02018/26)
> -	SD - Offerte con struttura gerarchica - corretto calcolo totali nei livelli intermedi nel caso di applicazione di sconti nel riepilogo (#TT03244/26)
> -	SD - Proporre la data di trasporto con la data odierna durante la creazione della Nota di Credito di Vendita tramite il pulsante Nota di Credito (#TT03251/26)
> -	WM - Consider also simple and group by datasources for Extradata item class generator (#TT03152/26)
> -	WM - Dettaglio movimento: corretto filtro classe articolo non funzionante con valori multipli (#TT02212/26)
> -	WM - Dettaglio UDC: Corretto errore in customizzazione della form (#TT03287/26)
> -	WM - Picking: Nel filtro sono state cambiate le label da: “Evaso” a “Spedito” e da “Non evaso” a “Non spedito”, dato che quel filtro va a verificare se per il picking è stato creato o meno il DDT o la fattura. **Attenzione! Questa modifica può impattare sui profili** (#TT03127/26)
> -	WMS - Carico/Sposta UDC Multiplo: Corretta visualizzazione ubicazione parziale (#TT02947/26)
> -	WMS - Liste Trasferimento UDC: Aggiunta gestione del flag “Da unità di carico ad Articoli” presente nel Tipo picking, aggiunta l’ubicazione di partenza in testata con relativa gestione e valorizzazione del conto nel movimento di carico con il terzista indicato in lista (#TT00857/26)
> -	WMS - Ricevimento Merce: Richiesta di aggiornamento della quantità di riga se diversa da quella delle UDC inserite (#TT05147/25)
> -	WMS - Spunta Picking: Disabilitata doppia pressione su tasto conferma (#TT02234/26)
> -	WMS - Carico/Sposta UDC Multiplo - Corretto perdita causale in selezione seconda UDC (#TT02944/26)
> -	WMS - Gestione Spunta -abilitato spunta UDC già create, sia mantenendo il codice UDC che in creazione di nuova UDC (#TT00858/26)
> -	XtraReport - implementato nuove funzionalità nella stampa lista fatture (#TT02859/26)

### Patch 804.008 - 17/07/2026

> -	ARM - Display Advanced user configuration section considering Fluentis.Arm.Mvvm.SH.ViewModels.ShowAdvancedUserConfiguration parameter
> -	CO - aggiunto messaggio di conferma esecuzione scritture per cost driver. Esecuzione da procedura Elaborazione periodi, Elaborazione Chiusura infrannuale (#TT02740/26)
> -	CO - creazione nuova chiusura infrannuale, revisione gestione dei sottoconti non utilizzati in controlling (#TT03146/26)
> -	CRM - WEB gestita visibilità su più righe della descrizione attività nei log attività dei workflow (#TT03099/26)
> -	FI - Comunicazione liquidazioni periodiche IVA: adeguamento della procedura di elaborazione del calcolo trimestre (#TT03137/26, TT03120/26)
> -	FI - il salvataggio delle registrazioni di contabilità generale verificano ora che tutti i conti inseriti siano della società della registrazione contabile (#TT03012/26)
> -	FI - la contabilizzazione enasarco e pagamento dei percipienti non verifica più il parametro “FS-FI-Posting-BlockPostingBeforeReceiveDate” (#TT02720/26)
> -	FI - Libro Inventari: revisione della procedura di inserimento dei dati di testata (#TT02929/26)
> -	FI - modificata contabilizzazione automatica fatture di acquisto. Allineamento dei campi totale in valuta, iva indetraibile nel caso in cui l’iva venga modificata manualmente dal riepilogo della fattura di acquisto (#TT03027/26)
> -	FI - Registrazioni Contabili: revisione proposta del menù rapido nella ricerca registrazioni con gestione della riga di dettaglio espansa (#TT02813/26)
> -	FI - revisione contabilizzazione fatture di vendita con ritenute al lordo, per righe registrazione (#TT03097/26)
> -	FI - revisione stampa liquidazione agenti, revisione campo della provvigione maturata (#TT02338/25)
> -	FI - ulteriore revisione/ottimizzazione della procedura di ‘Acquisizione da registrazioni’ nell’intrastat (#TT02699/26)
> -	Framework - Corretta la gestione della riga filtro durante l’inserimento di un’aggiunta di calcolo della somma nel totale imponibile (#TT02143/26)
> -	MES - Corretto bug nell’import webapi delle dichiarazioni di produzione inerente al serial number del materiale impiegato (#TT02465/26)
> -	MES - Manufacturing Execution System: risolta anomalia che non allineava il calcolo costi con il movimento di produzione quando il centro di costo di riferimento aveva un’unità di misura indicata ma senza fattore di conversione (#TT02837/26)
> -	MES - Ordini di produzione - Verticalizzazione Pharma - E’ stata corretta l’anomalia che non permetteva la memorizzazione di un profilo (#TT00943/26)
> -	MS - AFCS. Corretto un bug per cui per alcuni ordini cliente non veniva indicata la data di consegna schedulata (#TT02957/26)
> -	Note di rilascio: revisione verifica società/divisione quando sono attive maschere di società differenti (#TT03094/26)
> -	PM - dichiarazione attività - spese , gestito caso per cui il flag spesa “fatturabile” per cui una volta attivato, non si riusciva a disabilitare (#TT03058/26)
> -	PM - servizi intervento - corretto caso in cui se l'orario inizio servizio e l'orario di inizio della fascia oraria coincidevano, veniva rilevato un fuori orario nel piano di fatturazione non corretto (#TT02997/26)
> -	PM - WEB - richieste ferie e permessi - corretto caso per cui in fase di conferma ferie e permessi, nella videata di conferma non venivano proposti gli orari indicati nella richiesta (#TT03105/26)
> -	PR - acquisizione effetti dalle fatture, gestione progress bar e ottimizzazione (#TT02852/26)
> -	QY - Controllo articoli: corretta l’anomalia che non permetteva la memorizzazione di un profilo successivamente alla modifica della form di Filtro Controlli articolo (#TT03077/26)
> -	QY - Taratura strumenti: parametrizzazione delle Incertezze (-) e (+) espresse in Valore o Percentuale. Nei “Parametri Taratura strumenti” è stata aggiunta una nuova informazione “Tipo tolleranza espressa in” per dare la possibilità di scegliere se le Incertezze vengano espresse in Valore o Percentuale. Il dato parametrizzato si applica al calcolo dell’Esito nei “Valori rilevati” durante la Taratura interna di uno strumento.(#TT03111/26)
> -	WEBAPI - Importazione DDT/Fatture Acquisto con Serial Number: Corretta l’importazione dei Serial Number con codice predefinito (#TT2589/26)
> -	SCM - Creazione automatica Ordini Fornitori da Ordini Clienti: ottimizzata gestione tipo fatturato acquisti quando non presente in anagrafica articolo (#TT03043/26)
> -	SCS - Duplica e Manutenzione Listini Conto Lavoro: Adeguato l’aggiornamento degli scaglioni utilizzando i codici di arrotondamento predefiniti (#TT2841/26)
> -	SCS - Rientri di conto lavoro: Modificando il costo dell’articolo di un rientro già caricato l’aggiornamento viene effettuato anche nel costo del movimento di magazzino (#TT2182/26)
> -	SD - Duplica e Manutenzione Listini vendita: Adeguato l’aggiornamento degli scaglioni utilizzando i codici di arrotondamento predefiniti (#TT2841/26)
> -	SD - Listini di vendita: allineata la struttura grafica agli altri listini presenti per garantire uniformità dell'interfaccia e maggiore coerenza nella consultazione.(#TT03070/26)
> -	SD - Sdi - implementazione HR - Fina Reporting (#TT03138/26)
> -	SH - Clear Extradata filter and display grid when profile change in filter form (#TT02223/26)
> -	SH - WEB - risolto caso per cui non era possibile codificare un nuovo fornitore dalle fatture di acquisto elettroniche (#TT03134/26)
> -	WM - Analisi disponibilità: Corretto filtro Codice Articolo in griglia, che non funzionava correttamente se abilitato il flag “Dettaglio distinta base” (#TT02928/26)
> -	WM - Calendario Spedizioni: Corretta destinazione in riquadro rimuovendo informazioni duplicate e provincia errata (#TT02254/26)
> -	WM - Dettaglio UDC: Allineata lettura causali di carico/scarico a Gestione UDC (#TT00852/26)
> -	WM - Duplica articolo: attivata duplicazione anche del flag Default WMS (#TT02277/26)
> -	WM - Stampa Scheda Costi Prototipi: Corretto costo totale unitario tenendo conto della quantità (#TT02300/26)
> -	WMS - Gestione Spunta: abilitato spunta UDC già create, sia mantenendo il codice UDC che in creazione di nuova UDC (#TT00858/26)
> -	WMS - Gestione UDC: Sistemata griglia risultati nella form di ricerca parzialmente fuori schermo e pulisci tutto che non cancellava l’articolo (#TT02949/26)
> -	WMS - Giacenza UDC: Disattivato raggruppamento per lotto (#TT02615/26)
> -	WMS - Inventario UDC: Aggiunta possibilità di ripresa dell’inventario precedente (#TT00860/26)
> -	WMS - Liste di trasferimento: Sistemato layout in sovrapposizione su griglia dettaglio (#TT02456/26)
> -	WMS - Liste UDC: Corretto errore “Inserire il Tipo” (#TT02948/26)
> -	WMS - Ricevimento Merce: Ripristinato focus sul numero in apertura form di ricerca (#TT02946/26)

### Patch 804.007 - 10/07/2026

> -	CRM - WEB campagne - corretta visibilità dati contatto in una campagna (#TT02921/26)
> -	CRM - WEB corretta visualizzazione descrizione attività nei workflow (#TT02920/26)
> -	FI - fix giroconto partite - null reference - aliniamento con SP fluentis2015 (#TT03018/26)
> -	FI - Partial unaccounting invoice due to Maturity Reservation (#TT02798/26)
> -	FI - revisione calcolo scadenze nei compensi professionisti, verifica del tipo calcolo partite (#TT02866/26)
> -	MES - Produzione: corretta anomalia nel filtro della Stampa del Foglio di Lavoro, dove il filtro per Macchina non veniva applicato correttamente (#TT02936/26)
> -	PM - WEB Planner risorse e Planner generale - ripristinata scroll bar nel caso di selezione di più calendari e ripristinato bottone per cancellare riga risorsa (#TT02988/26)
> -	PM - generazione fatture da progetto ripristinato filtro di ricerca per date (#TT03003/26)  
> -	PM - wpf/web ripristinata possibilità di aggiungere allegati tramite drag&drop nell'apposita area legata alle spese intervento (#TT03009/26)  
> -	corretto tracciato import offerte da Bizlink, nel caso di più società con diversi dipartimenti
> -	PR - acquisizione effetti dalle partite, revisione assegnazione divisione attiva (#TT02530/26 )
> -	SCM - Nella procedura di creazione automatica ordini fornitore è possibile aggiungere in griglia, tramite l’object navigator i dati relativi all’utente di creazione (#TT02218/26)
> -	SCM - Ottimizzazione procedura importazione Ordini Fornitori Excel tramite BizLink per sconti di riga e sconti finali.
> -	SD - Categoria commerciale: ottimizzata possibilità di inserimento campo da object navigator (#TT02925/26)
> -	SD - Fatture di vendita: aggiornamento logica calcolo colli, che viene calcolato sulla base dei dati presenti in anagrafica articolo (confezionamento, tipo UDC, articoli per collo / colli per articolo) e viene sempre arrotondato per eccesso all'unità intera superiore. Il valore viene invece azzerato se il tipo di fatturazione non è immediata (#TT01041/26, #TT02987/26)
> -	SD - Ottimizzazione procedura importazione offerte Excel tramite BizLink per sconti di riga e sconti finali (#TT02696/26)
> -	SD - Ottimizzazione procedura importazione offerte Excel tramite BizLink (#TT02577/26)
> -	SH - Destinazioni/destinatari in anagrafica: impossibilità di salvare nuova destinazione senza avvalorare Ragione Sociale(#TT02766/26)
> -	WM - Picking: Rivisti e corretti i controlli in cancellazione Spunta (#TT02742/26)
> -	WM - Prototipi - Corretto il calcolo del Totale costo ricaricato. L’applicazione del “Ricarico”, in “Percentuale”, ora viene applicato o sul “Costo industriale” oppure sul “Costo industriale + costi diretti” sulla base di quanto indicato nei “Parametri prototipi” alla voce “Calcolo Totale costo ricaricato con ricarico su” (#TT02850/26)

### Patch 804.006 - 03/07/2026

> - Crm - Campaign - create new and insert contacts - close and reopen required to refresh list(#TT02919/26)
> - Crm - Campaign - FL Browser: crm campaing read only field - in the wpf are ok (#TT02921/26)
> - MES - Dichiarazioni di produzione: corretta anomalia su mancata indicazione di magazzino, causale e ubicazione di consumo nelle dichiarazioni di fasi successive alla prima (#TT02455/26)
> - MS - Pianificazione Generale: risolto bug che causava un errore nell’utilizzo del filtro in griglia nella colonna “Codice Articolo” (#TT02876/26)
> - SCM - Risolta anomalia in fase di apertura tramite il RibbonReportDesigner nel report PurchaseOrderHoldingValue(#TT00634/26)
> - SD - File sdi XML: corretta formattazione dell'indirizzo nel file xml da inviare allo sdi (#TT01857/26)
> - SH - WEB - risolto caso di eccezione in fase di creazione nuovi documenti in presenza di workflow e con un utente con ruoli con restrizioni (#TT02918/26)

### Patch 804.005 - 01/07/2026

> - ARM - fix Right Form Save button enabled when form opened (#TT02002/26)
> - FI - Aggiunto supporto per società diverse e sandbox di test per i pagamenti elettronici
> - MS - Capacità Centri di lavoro: risolta anomalia relativa ai tempi di lavorazione indicati nella fase di lavorazione, rispetto a quelli visualizzati graficamente nell’istogramma delle capacità, quando il numero delle macchine e/o degli operai è maggiore di uno (#TT02624/26)
> - SD - L'invio delle Offerte per email prende l'Indirizzo alternativo inserito in Anagrafica cliente relativo alle offerte (#TT02862/26)
> - WM - GetItemStockSummary: corretto filtro per fase standard in lettura giacenze (#TT02857/26)
> - WMS - Spunta Picking: Aggiunto filtro per fase standard su giacenza per ubicazione della scheda Conferma (#TT02857/26)

### Patch 804.004 - 30/06/2026

> - ARM - Consider Connection Public Url when publish from Working Unit;
> - CPQ - Aggiunto supporto a nodi ereditati nella configurazione della distinta base all’interno della configurazione principale
> - FI - Aggiunto supporto alle società nei pagamenti elettronici versione 1.0 per retro-compatibilità. Aggiunta anche gestione Sandbox per i test.
> - MS - AFCS. Risolto un bug relativo ad una indicazione errata del codice di magazzino nella scheda dei fabbisogni dipendenti.(#TT02834/26)

### Patch 804.003 - 29/06/2026

> -	MES - Generazione commesse di produzione: corretta anomalia che generava dei prototipi commesse di produzione diversi rispetto a quelli richiesti dal tab ordini clienti (#TT02682/26)
> -	MS - M.R.P. - Ora, se si attiva o disattiva il parametro “Controllo fabbisogni con generazione ordini pianificati” viene memorizzato e, alla successiva riapertura della form, il parametro rimane impostato all’esecuzione precedente (#TT02664/26)
> -	PM - FL Browser: planner and resource planner don't show filters column (#TT02819/26)
> -	SCS - Rientri di conto lavoro: Modificando il costo dell’articolo di un rientro già caricato l’aggiornamento viene effettuato anche nel costo del movimento di magazzino (#TT2182/26)

### Patch 804.002 - 26/06/2026

> -	FI - creazione intrastat da registrazioni, revisione per visualizzazione pop up di 'Elaborazione...' in corso, ottimizzazione, esecuzione arrrotondamento all'unità della massa netta tramite pulsante di raggruppamento anche quando non c'è nulla da raggruppare (#TT02749/26, #TT02699/26)
> -	PR - Anomalia acquisizione effetti attivi - procedura apparentemente conclusa ma schermata in attesa (#TT02530/26)
> -	SH- Nella griglia di ricerca - tab workflow, verranno mostrati solo i documenti per cui c’è un workflow attivo, gli altri documenti saranno esclusi e rimarranno visibili nella griglia principale di ricerca (#TT01839/26)
> -	WM - Scarico documenti per fase standard: Corretto controllo giacenza non per fase standard (#TT02843/26)

### Patch 804.001 - 26/06/2026

> -	Add QuickActions script editor to Blazor App
> -	Arm - Regole di accettazione su transizione workflow (#TT02593/26)
> -	FI - Import estratto conto, revisione selezione partite non collegate a registrazioni (#TT02842/26)
> -	MES - Ora vengono proposte correttamente i magazzini e le causali di consumo dei semi lavorati (#TT02743/26)
> -	MES - Ordini di produzione: Magazzino e Causale di versamento dell’articolo da produrre, presenti in testata al documento, sono stati disabilitati in quanto copia del Magazzino e Causale di versamento indicati nell’ultima fase di lavorazione produttiva e movimentabile (#TT02416/26)
> -	PR - file ACH in vendor payments (#TT02848/26)
> -	PR - rilascio parser di gestione riferimento creditore in file bonifici Sepa (#TT02844/26)
> -	Rilascio import excel per estratto conto banche Usa (Wise, United, Truist, Piemonte)
> -	SD - Ordine cliente: ottimizzazione gestione ExtraData nelle righe articoli (#TT02750/26)
> -	SD - Offerte gerarchiche tab materiali - corretta casistica di gestione valuta diversa tra offerta cliente ed ordine fornitore/fattura fornitore da cui sono presi i costi dei materiali (#TT02791/26)
> -	Update DevExpress Components for BizLink SpreadsheetSchems