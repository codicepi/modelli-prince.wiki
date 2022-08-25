## VP

Questo flowchart vale per: valutazione progetto, nulla osta di fattibilità, verifiche in corso d'opera.

```mermaid
flowchart TD

%% colors
classDef verde fill:#ccffcc;
classDef giallo fill:#ffffcc;
classDef rosso fill:#ffcccc;

%% boxes
ricevi["OC: Ricevi instanza"]:::verde
verifica["OC: Verifica formale"]:::verde 
assegna["RC: Assegna AC"]:::verde
avvia["AC/OC: Avvia procedimento\nVP20_AVV"]:::verde
chiedi_regolariz["OC: [1] Chiedi regolariz.\nVP10_REG"]:::rosso
annulla["OC: Annulla istanza"]:::rosso

valuta["AC: Valuta progetto"]:::verde
esprimi_favorevole["OC: Esprimi parere favorevole ≤60gg\nVP70_FAV"]:::verde
chiedi_integrazioni["OC: [1] Chiedi integrazioni ≤30gg\nVP30_INT"]:::giallo
preavvisa["OC: Invia preavviso\nVP80_PRE"]:::giallo
valuta_contro["AC: Valuta controdeduzioni"]:::giallo
esprimi_contrario["OC: Esprimi parere contrario ≤60gg\nVP90_CON"]:::rosso

%% links
subgraph formale[ ]
ricevi --> verifica
verifica -- "Regolare" ---> assegna
assegna --> avvia
verifica -- "Irregolare" --> chiedi_regolariz
chiedi_regolariz -- "Regolariz. ≤10gg" --> assegna
chiedi_regolariz -- "Non regolarizzata" --> annulla
end

subgraph valutazione[ ]
avvia --> valuta
valuta -- "Ok" --> esprimi_favorevole
valuta -- "Incompleta" --> chiedi_integrazioni
valuta -- "No" --> preavvisa
chiedi_integrazioni -- "Integrata ≤30gg" --> valuta
chiedi_integrazioni -- "Non integrata" --> preavvisa
preavvisa -- "Controdeduzioni ≤10gg" --> valuta_contro
valuta_contro -- "No" --> esprimi_contrario
preavvisa -- "No controdeduzioni" --> esprimi_contrario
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