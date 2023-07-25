> Vale per: esposto, ispezione art. 19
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
assegna["RC: Assegna AC/OC"]:::verde
sop["AC: Sopralluogo\nVerbale SOP"]:::verde
esprimi_ndo["AC: Esprimi non dovuto\n(solo se occorre)\nES60_NDO"]:::bianco
esprimi_nds["AC: Esprimi nulla da segnalare\n(solo se occorre)\nES70_NDS"]:::verde
esprimi_mu["AC: Esprimi misure urgenti\n(anche ad altri enti)\nES90_INE"]:::rosso
p758>"AC: 758/CNR"]:::rosso

%%links
ricevi --> assegna
assegna -- "No competenza/Inutile" ----> esprimi_ndo
assegna --> sop
sop -- "Ok" ---> esprimi_nds
sop -- "Negativo" ---> esprimi_mu
sop -- "Reato" --- p758 --> esprimi_mu