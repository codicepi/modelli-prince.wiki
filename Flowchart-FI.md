> Vale per: parere uso fiamma a bordo in ambito portuale.

Ancora non esiste questa procedura su PRINCE.
Manca modello FI60_NDO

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
chiedi_regolariz["OC: [1] Chiedi regolariz.\nFI10_REG"]:::giallo
annulla["OC: Annulla"]:::rosso

%% links
subgraph formale[ ]
ricevi --> verifica
verifica -- "Ok" ---> assegna
verifica -- "Irregolare" --> chiedi_regolariz
chiedi_regolariz -- "Regolariz. ≤10gg" --> assegna
chiedi_regolariz -- "No" --> annulla
end

%%boxes
valuta["AC: Valuta"]:::verde
chiedi_integrazioni["AC: [1] Chiedi integrazioni\nFI30_INT"]:::giallo
esprimi_ndo["AC: Esprimi parere non dovuto\nFI60_NDO"]:::bianco
esprimi_favorevole["AC: Esprimi parere fav.\nFI70_FAV"]:::verde
esprimi_contrario["AC: Esprimi parere contr.\nFI90_CON"]:::rosso

%%links
subgraph valutazione[ ]
assegna --> valuta
valuta -- "Non competenti" ---> esprimi_ndo
valuta -- "Ok" ---> esprimi_favorevole
valuta -- "No" ---> esprimi_contrario
valuta -- "Incompleto" --> chiedi_integrazioni
chiedi_integrazioni -- "Integraz. ≤30gg" --> valuta
chiedi_integrazioni -- "No" --> esprimi_contrario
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