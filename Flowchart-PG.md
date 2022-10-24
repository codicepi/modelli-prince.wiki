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
sop["Sopralluogo\nVerbale_SOP (1PG)"]:::bianco

archivia["Archivia"]:::verde

indagine_758["Indagine e id indagato\n1PG10 + 1PG20"]:::giallo
cnr_758["CNR\n2PG"]:::giallo
prescrivi["Prescrivi\n3PG"]:::giallo
valuta_proroga["[2] Valuta proroga\nfino a 180+180gg\n4PG"]:::giallo
sop_verifica["Sopralluogo di verifica\nVerbale_SOP (5PG)"]:::bianco
comunica_pagamento["Comunica AG pagamento\n7aPG"]:::verde
ammetti_pagamento["Ammetti pagamento\n6aPG"]:::verde
comunica_non_ottemperato["Comunica AG non ottemperato\n8PG"]:::rosso
comunica_non_ottemperato_enti["Comunica Enti non ottemperato\n8PG10"]:::rosso

ammetti_dir_pagamento["Ammetti dir. pagamento\n6bPG"]:::verde
comunica_dir_pagamento["Comunica AG pagamento dir.\n7bPG"]:::verde

indagine["Indagine e id indagato\nrich documenti + id indagato"]:::giallo
cnr["CNR\nCNR"]:::giallo

%% links
sop -- "Reato 758" --> indagine_758 --> cnr_758
sop -- "Reato no 758 (no Prince)" --> indagine --> cnr -------> comunica_non_ottemperato_enti
sop -- "Ok" --------> archivia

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
