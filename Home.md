```mermaid
erDiagram
    EXEC-UNIT-REC-VALUE }o--|| EXEC-UNIT: describes
    MEAS-ITEM ||--o{ EXEC-UNIT-REC-VALUE: specifies
    PROC-MEAS-ITEM }o--|| MEAS-ITEM: contextualizes
    PROC-ITEM ||--o{ PROC-MEAS-ITEM: defines
    PROC-ITEM-REL }o--|| PROC-ITEM: connects
```