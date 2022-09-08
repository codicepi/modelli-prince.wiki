## Introduzione

Nella cartella `modelli` trovi tutti i modelli di lettera in formato `docx` per l'applicativo Prince.
Sono organizzati in cartelle che si riferiscono ai tipi di procedure cui sono applicabili.

In questo wiki trovi le descrizioni delle procedure (flowcharts) di prevenzione incendi e polizia giudiziaria.
Per ogni passo della procedura è specificato il modello di lettera che deve essere impiegato.

Affinché le procedure funzionino correttamente, l'amministratore locale dell'applicativo Prince
deve inserire tutti i modelli di lettera [qui proposti](https://github.com/codicepi/modelli-prince/tree/main/modelli)
e collegarli alle singole procedure di Prince.

## Configura i modelli

I modelli di lettera sono inseriti e configurati nel menu `Amministrazione > Modelli lettere`.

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

![](p/prince-scegli.png)

Nei seguenti paragrafi si riporta la descrizione di dettaglio di tutti i modelli
ed i valori da inserire nei campi della maschera di inserimento.

### Modelli VP

La procedura prevista per l'impiego di questi modelli di lettera è la seguente: [procedura VP](flowchart-VP).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Tipi di richiesta |
| :---  | :--- | :--- | :--- |
| VP10_REG | VP10 Regolarizzazione | Prevenzione | Valutazione progetto, verifica in corso d’opera, nulla osta fattibilità |
| VP20_AVV | VP20 Avvio del procedimento | Prevenzione | Valutazione progetto, verifica in corso d’opera, nulla osta fattibilità |
| VP30_INT | VP30 Richiesta integrazioni | Prevenzione | Valutazione progetto, verifica in corso d’opera, nulla osta fattibilità |
| VP70_FAV | VP70 Parere favorevole | Prevenzione | Valutazione progetto, verifica in corso d’opera, nulla osta fattibilità |
| VP80_PRE | VP80 Preavviso parere contrario | Prevenzione | Valutazione progetto, verifica in corso d’opera, nulla osta fattibilità |
| VP90_CON | VP90 Parere contrario | Prevenzione | Valutazione progetto, verifica in corso d’opera, nulla osta fattibilità |

Ad esempio, per il modello VP10_REG:

![](p/prince-maschera-inserimento-VP.png)

Questi modelli sono dotati anche della variante SUAP, che deve essere inserita allo stesso modo.
Per ciascun file alla `sigla` ed alla `descrizione` va aggiunto il prefisso `SUAP`, ad esempio:
* `VP10_REG` diventa `VP10_REG_SUAP`,
* `VP10 Regolarizzazione` diventa `VP10 SUAP Regolarizzazione`.

Alla fine dell'inserimento, questa è la lista dei modelli lettera di tipo VP nell'applicativo Prince:

![](p/prince-lista.png)

### Modelli DC

* [DC: Valutazione progetto in deroga](flowchart-DC)

### Modelli SC

* [SC: SCIA, rinnovo SCIA](flowchart-SC)

### Modelli AA: accesso agli atti

La procedura prevista è: [procedura AA](flowchart-AA).

| Sigla | Descrizione | Modulo | Documento | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- | :--- |
| AA10_REG | AA10 Regolarizzazione | Prevenzione | AA10_REG.docx | Accesso agli atti, accesso alla pratica |
| AA70_FAV | AA70 Accesso consentito | Prevenzione | AA70_FAV.docx | Accesso agli atti, accesso alla pratica |
| AA80_PRE | AA80 Notifica controinteressati | Prevenzione | AA80_PRE.docx | Accesso agli atti, accesso alla pratica |
| AA90_CON | AA90 Accesso negato | Prevenzione | AA90_CON.docx | Accesso agli atti, accesso alla pratica |



* [VO: Voltura pratica](flowchart-VO)
* [AR: Archiviazione pratica](flowchart-AR)
* [VA: Valutazione atti](flowchart-VA)

* [CS: Conferenza di servizi](flowchart-CS)
* [CV: Commissione, CPV, CCV](flowchart-CV)
* [NR: Parere radiogene](flowchart-NR) :wrench:
* [FI: Parere fiamma in porto](flowchart-FI) :wrench:

#### Polizia giudiziaria

* [ES: Esposto, controllo art. 19](flowchart-ES)
* [PG: 758 e CNR](flowchart-PG)