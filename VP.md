```mermaid
flowchart TD
    classDef verde fill:#ccffcc;
    classDef giallo fill:#ffffcc;
    classDef rosso fill:#ffcccc;
    
    start(( ))
    stop(( ))

    verifica[OC: Verifica formale]:::verde
    regolare1{ }
    chiedi_reg[OC: Chiedi regolarizzazione formale\nVP10_REG]:::rosso
    regolare2{ }
    archivia[OC: Archivia]:::rosso
    assegna[RC: Assegna AC]:::verde
    avvia[AC/OC: Avvia procedimento\nVP20_AVV]:::verde
    valuta[AC: Valuta progetto]:::verde

    start --> verifica --> regolare1 -- Ok ---> assegna --> avvia --> valuta --> stop
    regolare1 -- Irregolare ---> chiedi_reg --> regolare2 -- Ok < 10gg ---> assegna
    regolare2 --> archivia --> stop

```