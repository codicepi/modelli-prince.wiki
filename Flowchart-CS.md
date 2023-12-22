> Vale per: conferenza di servizi.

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
rinvio["AC: Rinvio\nCS15_RIN"]:::bianco
verifica["OC: Verifica formale"]:::verde 
assegna["RC: Assegna AC"]:::verde
chiedi_regolariz["OC: [1] Chiedi regolariz.\nCS10_REG"]:::giallo
annulla["OC: Annulla"]:::rosso

%% links
subgraph formale[ ]
ricevi --> verifica
verifica -- "Indisponibili" --> rinvio
verifica -- "Ok" ---> assegna
verifica -- "Irregolare" --> chiedi_regolariz
chiedi_regolariz -- "Non regolariz." --> annulla
chiedi_regolariz -- "Regolariz. ≤10gg" --> assegna
end

%%boxes
valuta["AC: Valuta"]:::verde
chiedi_integrazioni["AC: [1] Chiedi integrazioni\nCS30_INT"]:::giallo
esprimi_ndo["AC: Esprimi parere non dovuto\nCS60_NDO"]:::bianco
esprimi_favorevole["AC: Esprimi parere fav.\nCS70_FAV"]:::verde
esprimi_contrario["AC: Esprimi parere contr.\nCS90_CON"]:::rosso

%%links
subgraph valutazione[ ]
assegna --> valuta
valuta -- "Non dovuto\n(cat. A, non soggetta, ...)" ---> esprimi_ndo
valuta -- "Già parere favorevole" ---> esprimi_favorevole
valuta -- "Già parere contrario" ---> esprimi_contrario
valuta -- "Incompleto" --> chiedi_integrazioni
chiedi_integrazioni -- "Integraz. ≤30gg" --> valuta
chiedi_integrazioni -- "Non controd." --> esprimi_contrario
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