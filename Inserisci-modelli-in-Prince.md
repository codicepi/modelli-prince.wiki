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

La procedura prevista per la **valutazione progetto** è la seguente: [procedura VP](flowchart-VP).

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

![maschera-inserimento-VP](p/prince-maschera-inserimento-VP.png)

Per questi modelli esiste anche la variante SUAP, che deve essere inserita allo stesso modo, con i seguenti dati.

Per ciascun file alla `sigla` ed alla `descrizione` va aggiunto il prefisso `SUAP`, ad esempio:
* `VP10_REG` diventa `VP10_REG_SUAP`,
* `VP10 Regolarizzazione` diventa `VP10 SUAP Regolarizzazione`.

Alla fine dell'inserimento, questa è la lista dei modelli lettera di tipo VP nell'applicativo Prince:

![](p/prince-lista.png)

### Modelli DC

[DC: Valutazione progetto in deroga](flowchart-DC)

### Modelli SC

La procedura prevista per la **SCIA** è la seguente: [procedura SCIA](flowchart-SC).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| SC10_REG | SC10 Regolarizzazione | Prevenzione | SCIA, SCIA GPL, controllo a campione a seguito di rinnovo, rinnovo GPL, rinnovo periodico |
| SC20_VVF | SC20 Verifica formale favorevole | Prevenzione | SCIA, SCIA GPL, controllo a campione a seguito di rinnovo, rinnovo GPL, rinnovo periodico |
| SC70_VVT | SC70 VVT/CPI | Prevenzione | SCIA, SCIA GPL, controllo a campione a seguito di rinnovo, rinnovo GPL, rinnovo periodico |
| SC80_ADE | SC80 Adeguamento | Prevenzione | SCIA, SCIA GPL, controllo a campione a seguito di rinnovo, rinnovo GPL, rinnovo periodico |
| SC90_INE | SC90 Inefficace | Prevenzione | SCIA, SCIA GPL, controllo a campione a seguito di rinnovo, rinnovo GPL, rinnovo periodico |

Per questi modelli esiste anche la variante SUAP, che deve essere inserita come specificato [sopra](#Modelli-VP).

### Modelli AA

La procedura prevista per l'**accesso agli atti** è la seguente: [procedura AA](flowchart-AA).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| AA10_REG | AA10 Regolarizzazione | Prevenzione | Accesso agli atti, accesso alla pratica |
| AA70_FAV | AA70 Accesso consentito | Prevenzione | Accesso agli atti, accesso alla pratica |
| AA80_PRE | AA80 Notifica controinteressati | Prevenzione | Accesso agli atti, accesso alla pratica |
| AA90_CON | AA90 Accesso non consentito | Prevenzione | Accesso agli atti, accesso alla pratica |

Questi modelli non hanno la variante SUAP.

### Modelli VO

La procedura prevista è per la **voltura** delle pratiche è la seguente: [procedura VO](flowchart-VO).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| VO10_REG | VO10 Regolarizzazione | Prevenzione | Voltura |
| VO70_FAV | VO70 Voltura effettuata | Prevenzione | Voltura |
| VO90_CON | VO90 Voltura non effettuata | Prevenzione | Voltura |

Questi modelli sono dotati anche della variante SUAP, che deve essere inserita come specificato [sopra](#Modelli-VP).

### Modelli AR

**FIXME archiviazione pratica**

La procedura prevista è per l'**archiviazione** delle pratiche è la seguente: [procedura AR](flowchart-AR).

Per questi modelli devono essere inserite le seguenti informazioni:

| Sigla | Descrizione | Modulo | Associa tipi di richiesta |
| :---  | :--- | :--- | :--- |
| AR10_REG | AR10 Regolarizzazione | Prevenzione | Archiviazione attività pratica, archiviazione pratica |
| AR70_FAV | AR70 Archiviazione effettuata | Prevenzione | Archiviazione attività pratica, archiviazione pratica |
| AR90_CON | AR90 Archiviazione non effettuata | Prevenzione | Archiviazione attività pratica, archiviazione pratica |

Questi modelli sono dotati anche della variante SUAP, che deve essere inserita come specificato [sopra](#Modelli-VP).

### Modelli VA

[VA: Valutazione atti](flowchart-VA)

### Modelli CS

[CS: Conferenza di servizi](flowchart-CS)

### Modelli CV

[CV: Commissione, CPV, CCV](flowchart-CV)

### Modelli NR

[NR: Parere radiogene](flowchart-NR) :wrench:

### Modelli FI

[FI: Parere fiamma in porto](flowchart-FI) :wrench:

### Modelli ES

[ES: Esposto, controllo art. 19](flowchart-ES)

### Modelli 758

[PG: 758 e CNR](flowchart-PG)
