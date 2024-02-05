Questa pagina wiki guida l'amministratore locale per inserire
i modelli di lettera contenuti in questo repository nell'applicativo Prince.
Per ogni gruppo di modelli c'è una procedura che spiega in quali condizioni
impiegare ogni tipo di lettera durante la prevenzione incendi o la polizia giudiziaria.

* [Introduzione](#Introduzione)
* [Scarica i files](#Scarica-i-files)
* [Configura i modelli](#Configura-i-modelli)
* [Modelli](#modelli-VP)


## Introduzione

In questo repository trovi tutti i files dei modelli di lettera per l'applicativo Prince.
Sono organizzati in cartelle che si riferiscono ai tipi di procedure cui sono applicabili.

Affinché le procedure funzionino correttamente, l'amministratore locale dell'applicativo Prince
deve inserire tutti i modelli di lettera [qui proposti](https://github.com/codicepi/modelli-prince/tree/main/modelli)
e collegarli alle singole procedure di Prince.

> :warning: Solo l'**amministratore locale** di Prince può inserire e modificare i modelli lettera di Prince.

I modelli sono pensati per essere impiegati secondo le procedure di prevenzione incendi e di polizia giudiziaria.
Poiché la documentazione di Prince è molto carente, nel menu a destra sono elencati tutti i diagrammi di flusso delle procedure.
Per ogni passo del diagramma di flusso è specificato il modello di lettera che deve essere impiegato.

Nei prossimi paragrafi ti spiego come scaricare i modelli ed installarli in Prince.

## Scarica i files

Prima di tutto devi scaricare tutti i modelli sul tuo computer locale.
Fai [click qui](https://github.com/codicepi/modelli-prince/archive/refs/heads/main.zip) per scaricare un archivio zip
di tutti i files aggiornati.

Estrai l'archivio zip e troverai i files in formato `docx` dei modelli lettera nella cartella `modelli`.
I files sono organizzati per procedura, ad esempio in `VP` trovi i modelli che si riferiscono alla
valutazione progetto di prevenzione incendi. 

## Configura i modelli

I modelli di lettera devono essere inseriti e configurati nel menu `Amministrazione > Modelli lettere` di Prince.

> :warning: Come dicevo, solo l'**amministratore locale** di Prince ha accesso a questo menu.

![](p/prince-aggiungi.png)

Per aggiungere un nuovo modello di lettera si seleziona il bottone `+ Aggiungi` e compare una maschera di inserimento.
In questa maschera devono essere compilati i seguenti campi:

| Campo | | Esempio
| :---: | :--- | :--- |
| `Sigla` | Identifica univocamente il modello. Deve corrispondere al nome del file del modello lettera senza l'estensione _.docx_ | VP10_REG |
| `Descrizione` | Descrive sinteticamente il modello, compare nei menu di PRINCE, consente di ordinare i modelli in ordine alfabetico. Il testo da inserire è riportato nelle tabelle seguenti. | VP10 Regolarizzazione |
| `Modulo` | Specifica il modulo dell'applicativo Prince cui è collegato il modello. Il valore da inserire è riportato nelle tabelle seguenti. | Prevenzione |
| `Tipo di richiesta` | Associa il modello di lettera alle relative procedure dell'applicativo Prince. Il valore da inserire è riportato nelle tabelle seguenti. | Valutazione progetto |
| `Documento` | Serve per caricare il file del modello lettera in formato `docx` o `rtf` | VP10_REG.docx |

> :warning: Se si sbaglia ad inserire la `sigla`, non è possibile modificarla!
> È possibile cancellare un modello sbagliato, ma non viene eliminato, solo marcato inattivo.
> Non si può riutilizzare la `sigla` sbagliata, resa inattiva.
> Ad oggi, solo l'amministratore centrale può cancellare i modelli lettera inattivi.

![](p/prince-scegli.png)

Nei seguenti paragrafi si riporta la descrizione di dettaglio di tutti i modelli
ed i valori da inserire nei campi della maschera di inserimento.

> :information_source: I nomi dei files, le relative sigle e descrizioni sono pensati per
> facilitare la gestione ed ordinare correttamente i modelli nei menu di Prince,
> secondo l'ordine previsto nella procedura.


## Modelli VP

La procedura prevista per la **valutazione progetto** è la seguente: [procedura VP](flowchart-VP).

Per questi modelli devono essere inserite le seguenti informazioni nella maschera di Prince mostrata sopra:

| Sigla | Descrizione | Modulo | Tipi di richiesta |
| :---  | :--- | :--- | :--- |
| VP10_REG | VP10 Regolarizzazione | Prevenzione | Valutazione progetto, verifica in corso d’opera, nulla osta fattibilità, parere art. 33 L191/74, valutaz. elettrodotti |
| VP20_AVV | VP20 Avvio del procedimento | Prevenzione | Valutazione progetto, verifica in corso d’opera, nulla osta fattibilità, parere art. 33 L191/74, valutaz. elettrodotti |
| VP30_INT | VP30 Richiesta integrazioni | Prevenzione | Valutazione progetto, verifica in corso d’opera, nulla osta fattibilità, parere art. 33 L191/74, valutaz. elettrodotti |
| VP70_FAV | VP70 Parere favorevole | Prevenzione | Valutazione progetto, verifica in corso d’opera, nulla osta fattibilità, parere art. 33 L191/74, valutaz. elettrodotti |
| VP80_PRE | VP80 Preavviso parere contrario | Prevenzione | Valutazione progetto, verifica in corso d’opera, nulla osta fattibilità, parere art. 33 L191/74, valutaz. elettrodotti |
| VP90_CON | VP90 Parere contrario | Prevenzione | Valutazione progetto, verifica in corso d’opera, nulla osta fattibilità, parere art. 33 L191/74, valutaz. elettrodotti |

Ad esempio, per il modello VP10_REG:

![maschera-inserimento-VP](p/prince-maschera-inserimento-VP.png)

Per questi modelli esiste anche la variante SUAP, che deve essere inserita allo stesso modo, con i seguenti dati.

Per ciascun file alla `sigla` ed alla `descrizione` va aggiunto il prefisso `SUAP`, ad esempio:
* `VP10_REG` diventa `VP10_REG_SUAP`,
* `VP10 Regolarizzazione` diventa `VP10 SUAP Regolarizzazione`.

Alla fine dell'inserimento, questa è la lista dei modelli lettera di tipo VP nell'applicativo Prince:

![](p/prince-lista.png)


## Modelli DC e DR

La procedura prevista per la **deroga** è la seguente: [procedura deroga](flowchart-DC-e-DR).

Per questi modelli devono essere inserite le seguenti informazioni in Prince del Comando:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| DC10_REG | DC10 Regolarizzazione | Prevenzione | Deroga |
| DC20_AVV | DC20 Avvio procedimento | Prevenzione | Deroga |
| DC30_INT | DC30 Integrazione | Prevenzione | Deroga |
| DC40_PFAV | DC40 Proposta parere favorevole | Prevenzione | Deroga |
| DC50_PCON | DC50 Proposta parere contrario | Prevenzione | Deroga |
| DC60_NDO | DC60 Parere non dovuto | Prevenzione | Deroga |
| DC70_FAV | DC70 Parere favorevole | Prevenzione | Deroga |
| DC80_PRE | DC80 Preavviso parere contrario | Prevenzione | Deroga |
| DC90_CON | DC90 Parere contrario | Prevenzione | Deroga |

Per questi modelli, tranne DC40_PFAV e DC50_PCON, esiste anche la variante SUAP, che deve essere inserita come specificato [sopra](#Modelli-VP).

> :warning: Per i modelli di lettera della Direzione regionale il lavoro è ancora in corso

## Modelli SC

La procedura prevista per la **SCIA** è la seguente: [procedura SCIA](flowchart-SC).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| SC10_REG | SC10 Regolarizzazione | Prevenzione | SCIA, SCIA GPL, controllo a campione a seguito di rinnovo, rinnovo GPL, rinnovo periodico |
| SC20_VFF | SC20 Verifica formale favorevole | Prevenzione | SCIA, SCIA GPL, controllo a campione a seguito di rinnovo, rinnovo GPL, rinnovo periodico |
| SC70_VVT | SC70 VVT/CPI | Prevenzione | SCIA, SCIA GPL, controllo a campione a seguito di rinnovo, rinnovo GPL, rinnovo periodico |
| SC80_ADE | SC80 Adeguamento | Prevenzione | SCIA, SCIA GPL, controllo a campione a seguito di rinnovo, rinnovo GPL, rinnovo periodico |
| SC90_INE | SC90 Inefficace e misure urgenti | Prevenzione | SCIA, SCIA GPL, controllo a campione a seguito di rinnovo, rinnovo GPL, rinnovo periodico |
| SC95_CES | SC95 Cessata | Prevenzione | SCIA, SCIA GPL, controllo a campione a seguito di rinnovo, rinnovo GPL, rinnovo periodico |

Per questi modelli esiste anche la variante SUAP, che deve essere inserita come specificato [sopra](#Modelli-VP).


## Modelli AA

La procedura prevista per l'**accesso agli atti** è la seguente: [procedura AA](flowchart-AA).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| AA00_RIC | AA00 Richiesta accesso atti | Prevenzione | Accesso agli atti, accesso alla pratica |
| AA10_REG | AA10 Regolarizzazione | Prevenzione | Accesso agli atti, accesso alla pratica |
| AA70_FAV | AA70 Accesso consentito | Prevenzione | Accesso agli atti, accesso alla pratica |
| AA80_PRE | AA80 Notifica controinteressati | Prevenzione | Accesso agli atti, accesso alla pratica |
| AA90_CON | AA90 Accesso non consentito | Prevenzione | Accesso agli atti, accesso alla pratica |


## Modelli VO

La procedura prevista è per la **voltura** delle pratiche è la seguente: [procedura VO](flowchart-VO).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| VO10_REG | VO10 Regolarizzazione | Prevenzione | Voltura |
| VO70_FAV | VO70 Voltura effettuata | Prevenzione | Voltura |
| VO90_CON | VO90 Voltura non effettuata | Prevenzione | Voltura |

Questi modelli sono dotati anche della variante SUAP, che deve essere inserita come specificato [sopra](#Modelli-VP).


## Modelli AR

La procedura prevista è per l'**archiviazione** delle pratiche è la seguente: [procedura AR](flowchart-AR).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| AR10_REG | AR10 Regolarizzazione | Prevenzione | Archiviazione attività pratica, archiviazione pratica |
| AR70_FAV | AR70 Archiviazione effettuata | Prevenzione | Archiviazione attività pratica, archiviazione pratica |
| AR90_CON | AR90 Archiviazione non effettuata | Prevenzione | Archiviazione attività pratica, archiviazione pratica |

Questi modelli sono dotati anche della variante SUAP, che deve essere inserita come specificato [sopra](#Modelli-VP).


## Modelli VA

La procedura prevista è per la **valutazione atti** è la seguente: [procedura VA](flowchart-VA).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| VA60_NDO | VA60 Non dovuto | Prevenzione | Valutazione atti |


## Modelli CS

La procedura prevista è per la **conferenza dei servizi** è la seguente: [procedura CS](flowchart-CS).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| CS10_REG | CS10 Regolarizzazione | Prevenzione | Conferenze dei servizi |	
| CS15_RIN | CS15 Rinvio | Prevenzione | Conferenze dei servizi |
| CS30_INT | CS30 Integrazione | Prevenzione | Conferenze dei servizi |
| CS60_NDO | CS60 Parere non dovuto | Prevenzione | Conferenze dei servizi |
| CS70_FAV | CS70 Parere favorevole già espresso | Prevenzione | Conferenze dei servizi |
| CS90_CON | CS90 Parere contrario già espresso | Prevenzione | Conferenze dei servizi |


## Modelli CV

La procedura prevista è per le **commissioni** di qualsiasi tipo è la seguente: [procedura CV](flowchart-CV).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| CV10_REG | CV10 Regolarizzazione | Prevenzione | Tutte le commissioni tranne pubblico spett. e radiogene |
| CV11_REG | CV11 Regolarizzazione CCV pubblico spettacolo | Prevenzione | Commissione pubblico spettacolo |
| CV12_REG | CV12 Regolarizzazione CCV impianti sportivi | Prevenzione | Commissione pubblico spettacolo |
| CV13_REG | CV13 Regolarizzazione CPOSP manifestazioni pubbliche | Prevenzione | Commissione di altro tipo  |
| CV15_RIN | CV15 Rinvio | Prevenzione | Tutte le commissioni |


## Modelli NR

La procedura prevista è per le attività con **sorgenti radiogene** è la seguente: [procedura NR](flowchart-NR).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| NR60_NDO | NR60 Parere non dovuto | PREVENZIONE | Commissione radiogeni |
| NR70_FAV | NR70 Parere favorevole | PREVENZIONE | Commissione radiogeni |
| NR90_CON | NR90 Parere contrario | PREVENZIONE | Commissione radiogeni |


## Modelli FI 

> :warning: Non esiste ancora la procedura in Prince :wrench:

La procedura prevista per i **pareri uso di fiamma in porto** è la seguente: [procedura FI](flowchart-FI).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| FI10_REG | FI10 Regolarizzazione fiamma a bordo | | |
| FI30_INT | FI30 Integrazione fiamma a bordo | | |  
| FI70_FAV | FI70 Parere favorevole fiamma a bordo | | |  
| FI90_CON | FI90 Parere contrario fiamma a bordo | | |


### Modelli ES

La procedura prevista per gli **esposti** e i **controlli art. 19** è la seguente: [procedura ES](flowchart-ES).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| ES60_NDO | ES60 Sopralluogo non dovuto | Prevenzione | Controllo a campione, controllo a seguito di intervento, esposto |
| ES70_NDS | ES70 Nulla da segnalare | Prevenzione | Controllo a campione, controllo a seguito di intervento, esposto |
| ES90_INE | ES90 Misure urgenti | Prevenzione | Controllo a campione, controllo a seguito di intervento, esposto |

## Modelli RC e RD

> :warning: Lavoro in corso per modelli e diagramma di flusso per le procedure **rischi rilevanti**.

## Modelli 758

La procedura prevista per i **758** ed altre attività di PG è la seguente: [procedura PG](flowchart-PG).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| 758_1PG   | 1PG00 Verbale sopralluogo | Proced. giudiziari | Tutti i contravventori |
| 758_1PG10 | 1PG10 Richiesta documentazione | Proced. giudiziari | Tutti i contravventori |
| 758_1PG20 | 1PG20 Identificazione indagato | Proced. giudiziari | Per contravventore |
| 758_2PG | 2PG Comunicazione notizia di reato | Proced. giudiziari | Per contravventore |
| 758_3PG | 3PG Verbale di prescrizione | Proced. giudiziari | Per contravventore |
| 758_4PG | 4PG Proroga termine adempimento | Proced. giudiziari | Per contravventore |
| 758_5PG | 5PG Verbale sopralluogo di verifica | Proced. giudiziari | Per contravventore |
| 758_6aPG | 6aPG Ammissione al pagamento ammenda | Proced. giudiziari | Per contravventore |
| 758_6bPG | 6bPG Ammissione diretta al pagamento ammenda | Proced. giudiziari | Per contravventore |
| 758_7aPG | 7aPG Adempimento prescrizioni e pagamento ammenda | Proced. giudiziari | Per contravventore |
| 758_7bPG | 7bPG Pagamento ammenda in ammissione diretta | Proced. giudiziari | Per contravventore |
| 758_8PG   | 8PG00 Comunicazione mancato adempimento | Proced. giudiziari | Per contravventore |
| 758_8PG10 | 8PG10 Misure urgenti | Proced. giudiziari | Per contravventore |


## Modelli test campi

Questi modelli servono per testare i campi di PRINCE.

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| TEST_CAMPI | Test campi | Prevenzione | Tutti |  
| TEST_CAMPI_PG1 | Test campi per contrav.| Proced. giudiziari | Per contravventore |  
| TEST_CAMPI_PG2 | Test campi tutti contrav. | Proced. giudiziari | Tutti i contravventori |



