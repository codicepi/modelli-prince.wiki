> Vale per: tutte le commissioni, comprese commissioni provinciali e comunali di vigilanza, COSP per manifestazioni pubbliche

```mermaid
flowchart TD

%% colors
classDef verde fill:#ccffcc   %% positivo
classDef giallo fill:#ffffcc  %% dubbio
classDef rosso fill:#ffcccc   %% negativo
classDef bianco fill:#ffffff  %% neutro
classDef viola fill:#e6e6ff   %% altra organizzazione
classDef grigio fill:#e6e6e6  %% neutro

%% boxes
ricevi["OC: Ricevi"]:::verde
verifica["OC: Verifica formale"]:::verde 
assegna["RC: Assegna AC"]:::verde
chiedi_regolariz["OC: [1] Chiedi regolariz.\nCV10_REG,\nse CCV LPS CV11_REG,\nse CVV sport CV12_REG,\nse CPOSP manif pubbl CV13_REG"]:::giallo
annulla["OC: Annulla"]:::rosso

%% links
subgraph formale[ ]
ricevi --> verifica
verifica -- "Ok" ---> assegna
verifica -- "Non\ncompetenti" --> chiedi_regolariz
verifica -- "Soggetta\nsenza SCIA" --> chiedi_regolariz
verifica -- "Irregolare" --> chiedi_regolariz
chiedi_regolariz -- "Regolariz. ≤10gg" --> assegna
chiedi_regolariz -- "Non regolariz." --> annulla
end

%%boxes
valuta["AC: Valuta e partecipa"]:::verde
esprimi_ndo["AC: Esprimi parere non dovuto\n(in commissione)"]:::bianco
esprimi_favorevole["AC: Esprimi parere fav.\n(in commissione)"]:::verde
esprimi_contrario["AC: Esprimi parere contr.\n(in commissione)"]:::rosso
rinvio["AC: Rinvio\nCV15_RIN"]:::bianco

%%links
subgraph valutazione[ ]
assegna --> valuta
valuta -- "Non competenti" ---> esprimi_ndo
valuta -- "Rinvio" ---> rinvio
valuta -- "Ok" ---> esprimi_favorevole
valuta -- "Negativo" ---> esprimi_contrario
end
```

| Sigla | Nome |
| :--- | :--- |
| OC | Operatore Comando |
| RC | Responsabile ufficio Comando |
| AC | Addetto Comando |
| OR | Operatore Direzione regionale |
| RR | Responsabile ufficio Direzione regionale |
| AR | Addetto Direzione regionale |
| [1] | Ammesso una sola volta |

Le commissioni cui partecipiamo sono:

| Nome | Descrizione | Legge | Link |
| :--- | :--- | :--- | :--- |
| CPV, CCV | Commissione provinciale e comunale di vigilanza pubblico spettacolo | TULPS e suo regolamento attuativo | [TULPS](http://www.normattiva.it/uri-res/N2Ls?urn:nir:stato:regio.decreto:1931-06-18;773!vig=2023-02-21), [Regolamento TULPS](http://www.normattiva.it/uri-res/N2Ls?urn:nir:stato:regio.decreto:1940-05-06;635) |
| COSP per MP | Comitato provinciale ordine e sicurezza pubblica per manifestazioni pubbliche | Circolare MI n.11001/1/110/(10) cd. Piantedosi | [Link](https://www.interno.gov.it/sites/default/files/circolare_safety_security_septiescon_linee.pdf), [Appunti manif. pubbliche](Appunti-MP) e vedi [CV13_REG.docx](https://github.com/codicepi/modelli-prince/tree/main/modelli/CV_commissioni) |
| CTTSE    | Commissione tecnica territoriale in materia di sostanze esplodenti | DLgs 119/2014 | [Link](https://www.poliziadistato.it/statics/24/2022.02.15_linee-guida-concernenti-il-funzionamento-della-commissione-tecnica-territoriale-in-materia-di-sostanze-esplodenti.pdf) |
| Carburanti | Commissione comunale collaudo impianti carburante | Leggi regionali | |
| Depositi costieri | Commissione collaudo stabilimenti, distributori e depositi costieri carburanti | Regolamento esecuzione codice navigazione art. 48 e 49 | [link](http://www.normattiva.it/uri-res/N2Ls?urn:nir:stato:decreto.del.presidente.della.repubblica:1952-02-15;328) |
| Radiogene | | | |
| Gas tossici | | | |
| GOS | Gruppi operativi speciali stadio | | Art. 19-ter [DM 18.3.96](https://www.vigilfuoco.it/allegati/pi/regoletecnichexattivita/coord_dm_18_03_1996.pdf) |
| Veicoli sequestrati | | | |