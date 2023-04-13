```mermaid
erDiagram
    EXEC-UNIT-REC-VALUE }o--|| EXEC-UNIT: describes-property-of
    MEAS-ITEM ||--o{ EXEC-UNIT-REC-VALUE: specifies
    PROC-MEAS-ITEM }o--|| MEAS-ITEM: contextualizes
    PROC-ITEM ||--o{ PROC-MEAS-ITEM: defines
    PROC-ITEM-REL }o--|| PROC-ITEM: connects
    UOM ||--o{ EXEC-UNIT-REC-VALUE: specifies
    SRC-SYST||--o{ EXEC-UNIT-REC-VALUE: specifies
    EXEC-UNIT-REC-VALUE-REL }o--|| EXEC-UNIT-REC-VALUE: connects
    EXEC-UNIT-REL }o--|| EXEC-UNIT: connects
```