> Vale per: valutazione progetto in deroga

```mermaid
flowchart TD

%% colors
classDef verde fill:#ccffcc   %% positivo
classDef giallo fill:#ffffcc  %% dubbio
classDef rosso fill:#ffcccc   %% negativo
classDef bianco fill:#ffffff  %% neutro
classDef viola fill:#e6e6ff   %% altra organizzazione
classDef grigio fill:#e6e6e6  %% neutro

%% boxes Comando (valutaz formale)
ricevi["OC: Ricevi"]:::verde
verifica["OC: Verifica formale"]:::verde
ricevuta["Avvia procedimento\nRIC_VP_DC [auto]"]:::verde
assegna["RC: Assegna AC"]:::verde
chiedi_regolariz["OC: Chiedi regolariz.\nDC10_REG"]:::giallo
annulla["OC: Annulla istanza"]:::rosso

%% links
subgraph formale[ ]
ricevi --> verifica
verifica -- "Ok" ---> ricevuta
ricevuta --> assegna
verifica -- "Irregolare" --> chiedi_regolariz
chiedi_regolariz -- "Regolariz. ≤10gg" --> ricevuta
chiedi_regolariz -- "Non regolariz." --> annulla
end

%%boxes Comando (pre valutazione deroga)
valuta_deroga["AC: Valuta deroga"]:::verde
esprimi_fav_deroga["AC: Parere fav. deroga ≤30gg\nDC40_PFAV"]:::verde
chiedi_integrazioni["AC: [1] Chiedi integrazioni ≤30gg\nDC30_INT"]:::giallo
esprimi_contr_deroga["AC: Parere contr. deroga ≤30gg\nDC50_PCON"]:::rosso

%%links
subgraph valutazione_deroga_comando[ ]
assegna --> valuta_deroga
valuta_deroga -- "Ok" ---> esprimi_fav_deroga
valuta_deroga -- "Incompleta" --> chiedi_integrazioni
valuta_deroga -- "Negativo\no non dovuta" --> esprimi_contr_deroga
chiedi_integrazioni -- "Integrata ≤30gg" --> valuta_deroga
chiedi_integrazioni -- "Non integrata" --> esprimi_contr_deroga
end

%% boxes direzione regionale
r_ricevi["OR: Ricevi parere deroga"]:::verde
r_assegna["RR: Assegna AR"]:::verde
r_valuta["AR: Valuta deroga"]:::verde
r_ctr_valuta["CTR: Valuta deroga"]:::verde
r_esprimi_fav_deroga["AR: Parere fav. deroga ≤60gg\nDR70_FAV"]:::verde
r_chiedi_integrazioni["AR: [1] Chiedi integrazioni ≤30gg\nDR30_INT"]:::giallo
r_preavvisa["AR: Invia preavviso\nDR80_PRE"]:::giallo
r_valuta_contro["AR/CTR: Valuta controdeduzioni"]:::giallo
r_esprimi_contr_deroga["AR: Parere contr. deroga ≤60gg\nDR90_CON"]:::rosso

subgraph valutazione_deroga_dr[ ]
esprimi_fav_deroga --> r_ricevi
esprimi_contr_deroga --> r_ricevi
r_ricevi --> r_assegna
r_assegna --> r_valuta
r_valuta -- "Ok" ---> r_ctr_valuta
r_valuta -- "Incompleta" --> r_chiedi_integrazioni
r_chiedi_integrazioni -- "Integrata ≤30gg" --> r_valuta
r_chiedi_integrazioni -- "Non integrata" --> r_ctr_valuta
r_ctr_valuta -- "Ok" --> r_esprimi_fav_deroga
r_ctr_valuta -- "Approfondire" ---> r_valuta
r_ctr_valuta -- "Negativo\no non dovuta" --> r_preavvisa
r_preavvisa -- "Controdeduzioni ≤10gg" --> r_valuta_contro
r_valuta_contro -- "Negativo" --> r_esprimi_contr_deroga
r_preavvisa -- "Non controd." --> r_esprimi_contr_deroga
r_valuta_contro -- "Ok" --> r_esprimi_fav_deroga
end

class valutazione_deroga_dr viola

%% boxes Comando
c_ricevi["OC: Ricevi parere deroga"]:::verde
valuta["AC: Valuta progetto"]:::verde
esprimi_favorevole["AC: Esprimi parere fav. progetto\nDC70_FAV"]:::verde
preavvisa["AC: Invia preavviso\nDC80_PRE"]:::giallo
valuta_contro["AC: Valuta controdeduzioni"]:::giallo
esprimi_ndo["AC: Esprimi parere non dovuto progetto\nDC60_NDO"]:::giallo
esprimi_contrario["AC: Esprimi parere contr. progetto\nDC90_CON"]:::rosso

subgraph valutazione[ ]
r_esprimi_fav_deroga --> c_ricevi
r_esprimi_contr_deroga --> c_ricevi
c_ricevi --> valuta
valuta -- "Non dovuta\n(cat. A o non soggetta)" ----> esprimi_ndo
valuta -- "Ok" --> esprimi_favorevole
valuta -- "Negativo" --> preavvisa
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