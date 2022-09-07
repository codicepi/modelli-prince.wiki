> Vale per: valutazione atti.

Classificare come valutazione atti
tutte le richieste o gli invii di documentazione
non giustificati da disposizioni e che non sia
possibile regolarizzare in altre richieste.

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
assegna["RC: Assegna AC"]:::verde
valuta["AC: Valuta"]:::verde
esprimi_ndo["OC/AC: Esprimi non dovuto\n(solo se occorre)\nVA60_NDO"]:::bianco
procedura_corretta>"OC: Inserisci richiesta corretta"]:::giallo

%% links
ricevi --> assegna
assegna -- "Non competenti" ---> esprimi_ndo
assegna --> valuta
valuta -- "Non competenti" --> esprimi_ndo
valuta -- "Altra richiesta" --> procedura_corretta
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