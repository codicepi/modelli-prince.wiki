> Vale per: accesso agli atti.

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
ricevi["OC: Ricevi\nAA00_RIC"]:::verde
verifica["OC: Verifica formale"]:::verde 
assegna["RC: Assegna AC/OC"]:::verde
chiedi_regolariz["OC: [1] Chiedi regolariz.\nAA10_REG"]:::giallo
annulla["OC: Annulla"]:::rosso

%% links
subgraph formale[ ]
ricevi --> verifica
verifica -- "Ok" ---> assegna
verifica -- "Irregolare" --> chiedi_regolariz
chiedi_regolariz -- "Regolariz. ≤10gg" --> assegna
chiedi_regolariz -- "Non regolariz." --> annulla
end

%%boxes
valuta["AC: Valuta"]:::verde
esprimi_favorevole["AC: Esprimi parere fav. ≤30gg\nAA70_FAV"]:::verde
chiedi_integrazioni["AC: [1] Chiedi integrazioni\nAA30_INT"]:::giallo
chiedi_controinteressati["AC: [1] Notifica controinteressati\nAA80_PRE"]:::giallo
esprimi_contrario["AC: Esprimi parere contr. ≤30gg\nAA90_CON"]:::rosso

%%links
subgraph valutazione[ ]
assegna --> valuta
valuta -- "Ok" ---> esprimi_favorevole
valuta -- "Incompleto" --> chiedi_integrazioni
valuta -- "Controinteressati" --> chiedi_controinteressati
valuta -- "Negativo" ---> esprimi_contrario
chiedi_integrazioni -- "Integrata ≤30gg" --> valuta
chiedi_integrazioni -- "Non integrata" --> esprimi_contrario
chiedi_controinteressati -- "Opposizione ≤10gg" --> valuta
chiedi_controinteressati -- "Ok" --> esprimi_favorevole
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