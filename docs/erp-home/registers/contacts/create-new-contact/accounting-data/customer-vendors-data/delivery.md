---
title: Consegna
sidebar_position: 4
---

Questa form consente di definire la lista delle destinazioni merce e le caratteristiche standard delle clausole commerciali relative.

**Elenco destinatari**: nella griglia si possono indicare differenti destinatari merce, tra i quali uno di default da proporre nei documenti. Se la sede indicata nei ‘Dati comuni' dell'anagrafica è la sede di spedizione merce, non è necessario indicare nulla in queste sezioni di destinatari/destinazioni.

Per ogni destinatario si può collegare la **Zona** e la **Zona consegna** di riferimento.

**Elenco destinazioni**:  nella griglia si inseriscono le N possibili destinazioni in capo a quel destinatario, che a loro volta possono avere un valore di *default* da proporre, un *automezzo* di default, un *tipo di UDC* (unità di carico), una *zona consegna* e un *vettore*. Si può quindi creare una *triangolazione*: vendo al soggetto dell'anagrafica e consegno ad un magazzino particolare di un destinatario terzo.

**Pulsante Nuovo Destinatario/Nuova destinazione:** 

In questa sezione è possibile inserire un nuovo destinatario, un nuovo destinatario che corrisponde alla destinazione o una nuova destinazione per l’anagrafica di riferimento. 
A seconda del flag vengono richiesti i Dati anagrafici, i Dati fiscali, i Dati di recapito e altri dati della sezione Varie. 

A seconda del flag iniziale ci possono essere 3 casi: 

-Inserimento nuovo destinatario: è possibile inserire i dati di riferimento e, al salvataggio, il flag si sposta su Destinazione. A quel punto per quel destinatario è possibile impostare una destinazione che può essere uguale o diversa (l’importante è che il campo Destinatario sulla destra abbia il riferimento corretto).  

-Inserimento nuovo destinatario e destinazione: è possibile inserire lo stesso riferimento a destinatario e destinazione allo stesso momento. Al salvataggio il flag si sposta su Destinazione per inserire un’altra destinazione (l’importante è che il campo Destinatario sulla destra abbia il riferimento corretto).  

-Inserimento nuova destinazione: è possibile inserire i dati di riferimento (dovendo scegliere obbligatoriamente il Destinatario) e, al salvataggio, il flag si sposta su Destinazione per provare ad inserirne una aggiuntiva. 

:::danger[Attenzione]
Se si ha terminato il processo di inserimento, e si sono già salvati i dati con il relativo pulsante “Salva”, per uscire dalla form è necessario chiudere la tab e cliccare su “no” alla conferma del salvataggio. Se invece si clicca si, il sistema creerà una destinazione con i dati attualmente presenti per il destinatario di riferimento. 
:::

Nella sezione inferiore si possono definire il **Tipo di spedizione** (via terra/mare/tir ecc.) ed eventuali note, il tipo di *imballaggio* ed eventuali *note*, e le condizioni di resa nel campo *porto* ed eventuali *note* (tutti i campi note se compilati verranno riportati nei documenti di spedizione);

Nella sezione **Zone Consegna**  ci sono elementi di default validi per il cliente quali:

- **Zona consegna generale**: in cui si indica la zona di consegna generale e l'indirizzo;

- **Esclusione Giorno/Giorno di consegna**: in questo caso si va ad indicare il giorno di consegna di default per quella zona; nel caso sia attivo il flag Esclusione giorno il giorno indicato sarà invece l'unico giorno in cui non si dovranno effettuare mai consegne in quella zona;

- **Esclusione ora/Ora di consegna**: in questo campo si va ad indicare il range orario entro cui deve essere effettuata la consegna; nel caso in cui sia attivo il flag esclusione Ora di consegna il range orario indicato sarà invece il range in cui non saranno accettare consegne.

- **Numero addetti** necessari per la consegna;

- **Automezzo** dedicato alla consegna;

- **Tipo di UDC** (pallet, europallet etc.);

Si può anche specificare se il trasporto è normalmente a cura del **Mittente**, **Destinatario** o del **Vettore**.

Nella griglia accanto invece sarà possibile indicare una **Lista di vettori** autorizzati per quel soggetto, indicandone uno di default.

*Pulsanti specifici*:
> **Salva**: per salvare le modifiche all'anagrafica in uso.  
> **Nuovo Destinatario/Nuova Destinazione**: per gestire la creazione di una nuova anagrafica non contabile da associare automaticamente all'anagrafica in uso come destinatario, come destinazione o entrambe (se è selezionata un destinatario, sarà proposta la creazione di una destinazione; negli altri casi, sarà proposta la creazione di un nuovo destinatario). La maschera che si apre consente, oltre che a definire come associare l'anagrafica che si sta creando a quella attiva, di definire tutte le caratteristiche di un nuovo contatto. È possibile salvare la creazione e continuare l'inserimento di nuovi destinatari/destinazioni, oppure premere sul salvataggio con chiusura della maschera per ritornare all'anagrafica in uso.  
> **Cancella destinatario**: per cancellare il destinatario selezionato.  
> **Cancella destinazione**: per cancellare la destinazione selezionata.  
> **Cancella vettore**: per cancellare il vettore selezionato.  
