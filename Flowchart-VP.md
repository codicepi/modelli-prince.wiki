> Vale per: valutazione progetto, nulla osta di fattibilità, verifiche in corso d'opera, parere art. 33 legge 1974 (parere ferrovia), valutazione compatibilità elettrodotti (circolare DCPST n. 3300 del 6.3.19) FIXME.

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
ricevuta["Avvia procedimento\nRIC_VP_DC [auto]"]:::verde
assegna["RC: Assegna AC"]:::verde
chiedi_regolariz["OC: [1] Chiedi regolariz.\nVP10_REG"]:::giallo
annulla["OC: Annulla"]:::rosso

%% links
subgraph formale[ ]
ricevi --> verifica
verifica -- "Ok" ---> ricevuta
ricevuta --> assegna
verifica -- "Irregolare" --> chiedi_regolariz
chiedi_regolariz -- "Regolariz. ≤10gg" --> ricevuta
chiedi_regolariz -- "Non regolariz." --> annulla
end

%%boxes
valuta["AC: Valuta"]:::verde
esprimi_favorevole["AC: Esprimi parere fav. ≤60gg\nVP70_FAV"]:::verde
chiedi_integrazioni["AC: [1] Chiedi integrazioni ≤30gg\nVP30_INT"]:::giallo
preavvisa["AC: Invia preavviso\nVP80_PRE"]:::giallo
valuta_contro["AC: Valuta controdeduzioni"]:::giallo
esprimi_contrario["AC: Esprimi parere contr. ≤60gg\nVP90_CON"]:::rosso

%%links
subgraph valutazione[ ]
assegna --> valuta
valuta -- "Ok" --> esprimi_favorevole
valuta -- "Incompleto" --> chiedi_integrazioni
valuta -- "Negativo\no non dovuta" --> preavvisa
chiedi_integrazioni -- "Integrata ≤30gg" --> valuta
chiedi_integrazioni -- "Non integrata" --> preavvisa
preavvisa -- "Controdeduzioni ≤10gg" --> valuta_contro
valuta_contro -- "Negativo" --> esprimi_contrario
preavvisa -- "Non controd." --> esprimi_contrario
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
| [auto] | Modello automatico |