---
title: Stampa massiva registri iva
sidebar_position: 11
---

L’obiettivo di questa funzionalità è semplificare e velocizzare la stampa periodica di tutti i registri iva: per ogni registro/periodo viene elaborato in background un report che viene trasformato in pdf, concatenando tutti i report in un unico file che è possibile lanciare in stampa piuttosto che memorizzare nel documentale di Fluentis.

Per la gestione della procedura massiva, sono stati aggiunti, nella [**tabella dei Registri iva**](/docs/configurations/tables/finance/vat-books):

-	Nel campo  **Tipo registro** è stata aggiunta la tipologia **Riepilogativo** al fine di identificare il sezionale sul quale si stampa la Liquidazione iva periodica, in modo da poterlo escludere dalla procedura di stampa massiva dei sezionali iva ordinari (che accolgono i movimenti di acquisto e vendita).
-	Il campo **Stampa**, non obbligatorio, per associare un tabulato di stampa specifico per ogni registro iva.


**Anno**: l’anno di riferimento della stampa, proposto con l’anno attuale

## PARAMETRI DI STAMPA:

- Definitiva: allo stesso modo di come avviene per le stampe singole blocca la modifica dei sezionali coinvolti per il periodo interessato.
- La scelta tra aprire il Pdf risultante piuttosto che salvarlo nel documentale.
- Nel caso si scelga di salvarlo nel documentale si abilitano i campi per impostare il **Tipo di documento** di archiviazione (la combo box è riferita alla tabella generale del documentale *Tipi Documento*) e il **Nome del file**.

## GRIGLIE DI SELEZIONE

Sulla sinistra si trova la griglia per la selezione dei sezionali da includere nella stampa massiva , tramite il flag **Selezionato**.

Selezionando (anche prima di attivare il flag) un sezionale, si attiva, sulla **griglia di destra**, la possibilità di selezionare (sempre tramite attivazione dle flag) il **periodo** (mese o trimestre) **da stampare**.

Subito al disopra della griglia sono presenti i due campi **Periodo da** – **Periodo a**, valorizzati con *Gennaio* e ‘*periodo precedente alla data odierna*’ (esempio novembre se eseguiamo la maschera in dicembre): se volessimo stampare solo il primo trimestre di tutti i registri, ad esempio, si consiglia di impostare subito il ‘*Periodo a*’ con ‘Marzo’. 

Al di sotto ci saranno tutti i periodi, a seconda del registro selezionato nella griglia di sinistra: in caso di stampa ‘Definitiva’ Fluentis mostrerà quindi per ogni registro solo i periodi non ancora stampati in definitivo.

Il Flag Spunta tutto permette di selezionare tutti i periodi (non ancora stampati in definitivo fino a quello filtrato dal campo *Periodo A*).


:::danger[Attenzione]
Nella sezione di sinistra Fluentis non visualizza, volutamente, il registro di tipo **riepilogativo**, che non va stampato da questa procedura, bensì attraverso la procedura [**Liquidazione IVA periodica**](/docs/finance-area/ledger-records/fiscal-report/period-vat-settlement).

Nella colonna **Stampa** è riportato il tabulato di stampa predefinito nella tabella [**Registri iva**](/docs/configurations/tables/finance/vat-books) (piuttosto che il report di default Registri IVA dove non impostato). Il report può essere cambiato anche manualmente da questa posizione, mentre gli altri campi della griglia sono informativi.
:::


:::tip[Procedura consigliata]
Una volta aperta la maschera, quindi, si consiglia, nell’ordine, di:
-	Cambiare l’anno, se necessario
-	Scegliere se eseguire una stampa definitiva o meno
-	Scegliere se aprire il file o salvarlo nel documentale
-	Impostare il range di periodi che si vuole stampare
-	Selezionare lo **Spunta tutto** della sezione di sinistra, che restituirà all’utente questo messaggio: "Impostare come *controllato* (leggasi selezionato) anche nel periodo di riferimento (leggasi nella sezione di destra)?" con il quale Fluentis richiede la conferma della spunta di tutti i periodi (del range impostato) per tutti i registri spuntati. Questa strada è chiaramente più comoda che eseguire lo *Spunta tutto* di destra selezionando di volta in volta ogni registro a sinistra.

:::

## ESECUZIONE DELLA STAMPA

Per la gestione della stampa sono presenti nella ribbon bar due pulsanti:

**Esegui**: lancia la creazione del pdf che contiene tutti i registri selezionati, in un unico file

**Documenti**: permette di visualizzare la lista dei pdf già archiviati (sull’oggetto FSVatRegister)

:::note[Nota]
L’esecuzione, come detto, lancia in ordine ogni registro/periodo richiesto, come se fossimo nella stampa **Registri Iva** già presente in Fluentis: avremo quindi potenzialmente N messaggi relativi a periodi con eventuali protocolli mancanti piuttosto che loro ordinamento non corretto (il test viene effettuato se per il singolo registro è stato impostato in tabella **Registri IVA** il flag *Controllo protocolli*). Per questo motivo, si consiglia di eseguire innanzi tutto una stampa provvisoria e, solo successivamente, una stampa definitiva.

ATTENZIONE: quando si imposta il flag **Definitiva** Fluentis rilegge i periodi da stampare per i vari registri e quindi resetta i flag di selezione sui periodi.
:::

Il risultato dell’esecuzione sarà differente a seconda che sia stato scelta la strada dell’anteprima piuttosto che del salvataggio: nel primo caso apparirà una form di preview impostata sulla stampante di default del sistema, dalla quale poter lanciare il vero e proprio processo di stampa. 

**ATTENZIONE**: in caso di esecuzione *Definitiva* solo il lancio del processo fisico (o generazione pdf) di stampa andrà a bloccare le registrazioni e memorizzare tutti i vari periodi stampati in tabella.

Nel caso invece di archiviazione nel documentale, Fluentis restituirà semplicemente un messaggio di esecuzione completata.
Se era stato impostato il flag *Definitiva* avremo quindi già eseguito anche il blocco e l’archiviazione dei dati stampati in tabella: potremo a questo punto aprire la lista dei file allegati e aprire il file appena creato per lanciare la stampa fisica, se necessario.