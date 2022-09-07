> Vale per: tutte le commissioni, compresa CPV e CCV

Manca modello CV30_INT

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
chiedi_regolariz["OC: [1] Chiedi regolariz.\nCV10_REG, se LPS CV11_REG"]:::giallo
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
valuta["AC: Valuta e partecipa"]:::verde
chiedi_integrazioni["AC: [1] Chiedi integrazioni\nCV30_INT"]:::giallo
esprimi_ndo["AC: Esprimi parere non dovuto\n(in commissione)"]:::bianco
esprimi_favorevole["AC: Esprimi parere fav.\n(in commissione)"]:::verde
esprimi_contrario["AC: Esprimi parere contr.\n(in commissione)"]:::rosso
rinvio["AC: Rinvio"]:::bianco

%%links
subgraph valutazione[ ]
assegna --> valuta
valuta -- "Non competenti" ---> esprimi_ndo
valuta -- "Rinvio" ---> rinvio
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