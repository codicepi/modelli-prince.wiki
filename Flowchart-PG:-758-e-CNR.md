> Vale per: 758 e comunicazione notizia di reato.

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
sop["Sopralluogo\nVerbale_SOP"]:::bianco

archivia["Archivia"]:::verde

cnr_758["CNR\n758-2PG + IDD"]:::giallo
prescrivi["Prescrivi\n758-3PG"]:::giallo
valuta_proroga["[2] Valuta proroga\nfino a 180+180gg\n758-4PG"]:::giallo
sop_verifica["Sopralluogo di verifica\nVerbale_SOP"]:::bianco
comunica_pagamento["Comunica AG pagamento\n758-7aPG"]:::verde
ammetti_pagamento["Ammetti pagamento\n758-6aPG"]:::verde
comunica_non_ottemperato["Comunica AG non ottemperato\n758-8aPG"]:::rosso
comunica_non_ottemperato_enti["Comunica Enti non ottemperato\n758-9aPG"]:::rosso

ammetti_dir_pagamento["Ammetti dir. pagamento\n758-6bPG"]:::verde
comunica_dir_pagamento["Comunica AG pagamento dir.\n758-7bPG"]:::verde

cnr["CNR\nCNR + IDD"]:::giallo

%% links
sop -- "Reato 758" --> cnr_758
sop -- "Reato no 758" --> cnr -------> comunica_non_ottemperato_enti
sop -- "Ok" -------> archivia

cnr_758 -- "Reato concluso" -----> ammetti_dir_pagamento
ammetti_dir_pagamento -- "Pagamento ≤30gg" --> comunica_dir_pagamento
ammetti_dir_pagamento -- "No" --> comunica_dir_pagamento

cnr_758 -- "Reato in corso" --> prescrivi
prescrivi -- "Rich. proroga" --> valuta_proroga --> sop_verifica
prescrivi ---> sop_verifica
sop_verifica -- "Ok o parziale" --> ammetti_pagamento
sop_verifica -- "No" ---> comunica_non_ottemperato --> comunica_non_ottemperato_enti
ammetti_pagamento -- "Pagamento ≤30gg" --> comunica_pagamento
ammetti_pagamento -- "No" --> comunica_pagamento
comunica_pagamento -- "Se parziale" --> comunica_non_ottemperato_enti

```
