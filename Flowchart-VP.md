> :information_source: Vale per: valutazione progetto, nulla osta di fattibilità, verifiche in corso d'opera.

> :information_source: Questi sono i modelli da impiegare: [link](inserisci-modelli-in-prince#modelli-vp)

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
avvia["AC/OC: Avvia procedimento\nVP20_AVV"]:::verde
chiedi_regolariz["OC: [1] Chiedi regolariz.\nVP10_REG"]:::giallo
annulla["OC: Annulla"]:::rosso

%% links
subgraph formale[ ]
ricevi --> verifica
verifica -- "Ok" ---> assegna
assegna --> avvia
verifica -- "Irregolare" --> chiedi_regolariz
chiedi_regolariz -- "Regolariz. ≤10gg" --> assegna
chiedi_regolariz -- "No" --> annulla
end

%%boxes
valuta["AC: Valuta"]:::verde
esprimi_favorevole["OC: Esprimi parere fav. ≤60gg\nVP70_FAV"]:::verde
chiedi_integrazioni["OC: [1] Chiedi integrazioni ≤30gg\nVP30_INT"]:::giallo
preavvisa["OC: Invia preavviso\nVP80_PRE"]:::giallo
valuta_contro["AC: Valuta controdeduzioni"]:::giallo
esprimi_contrario["OC: Esprimi parere contr. ≤60gg\nVP90_CON"]:::rosso

%%links
subgraph valutazione[ ]
avvia --> valuta
valuta -- "Ok" --> esprimi_favorevole
valuta -- "Incompleto" --> chiedi_integrazioni
valuta -- "No" --> preavvisa
chiedi_integrazioni -- "Integraz. ≤30gg" --> valuta
chiedi_integrazioni -- "No" --> preavvisa
preavvisa -- "Controdeduzioni ≤10gg" --> valuta_contro
valuta_contro -- "No" --> esprimi_contrario
preavvisa -- "No" --> esprimi_contrario
valuta_contro -- "Ok" --> esprimi_favorevole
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