> Vale per: nuova SCIA, rinnovo SCIA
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
ricevuta["Invia ricevuta RIC_SC oppure RIC_RINN [se non SUAP, auto]"]:::verde
assegna["RC: Assegna AC/OC"]:::verde
chiedi_regolariz["OC: Chiedi regolariz. SC10_REG"]:::giallo
annulla["OC: Annulla istanza"]:::rosso

%% links
subgraph formale[ ]
ricevi --> verifica
verifica -- "Ok" --> ricevuta
ricevuta --> assegna
verifica -- "Irregolare" --> chiedi_regolariz
chiedi_regolariz -- "Regolariz. ≤10gg" --> ricevuta
chiedi_regolariz -- "Non regolariz." --> annulla
end

%%boxes
sop["AC: Sopralluogo ≤60gg Verbale SOP"]:::verde
esprimi_vvt["AC: Esprimi VVT/CPI ≤15gg SC70_VVT"]:::verde
chiedi_adeguamento["AC: Richiedi adeguamento SC80_ADE"]:::giallo
valuta_adeguamento["AC: Valuta adeguamento"]:::giallo
esprimi_mu["AC: Esprimi misure urgenti SC90_INE"]:::rosso
procedura_758>"AC: 758/CNR"]:::rosso
esprimi_cessata["AC: Comunica cessata SC95_CES"]:::rosso
chiudi["OC: Chiudi"]:::verde



%% links
subgraph valutazione[ ]
assegna -- "A ufficio, senza sopralluogo" -----> chiudi
assegna --> sop
sop -- "Ok" ----> esprimi_vvt
sop -- "Adeguabile" --> chiedi_adeguamento
chiedi_adeguamento -- "Adeguata ≤45gg" --> valuta_adeguamento
chiedi_adeguamento -- "Non adeg." --> esprimi_mu
valuta_adeguamento -- "Ok" --> esprimi_vvt
valuta_adeguamento -- "Negativo" --> esprimi_mu
sop -- "Negativo" ----> esprimi_mu
sop -- "Reato" --- procedura_758 --> esprimi_mu
sop -- "Cessata" ----> esprimi_cessata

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