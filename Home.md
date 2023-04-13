```mermaid
erDiagram
    EXEC-UNIT-REC-VALUE }o--|| EXEC-UNIT: describes-property-of
    MEAS-ITEM ||--o{ EXEC-UNIT-MEAS-REL: is-connected-to
    MEAS-ITEM ||--o{ EXEC-UNIT-REC-VALUE: specifies
    MEAS-ITEM-CRITERIA-VAL }o--|| MEAS-ITEM: defines-limits-for
    CRITERIA ||--o{ MEAS-ITEM-CRITERIA-VAL: classifies
    PROC-MEAS-ITEM }o--|| MEAS-ITEM: contextualizes
    PROC-ITEM ||--o{ PROC-MEAS-ITEM: defines
    PROC-ITEM-REL }o--|| PROC-ITEM: connects
    UOM ||..o{ EXEC-UNIT-REC-VALUE: specifies
    SRC-SYST||..o{ EXEC-UNIT-REC-VALUE: specifies
    EXEC-UNIT-REC-VALUE-REL }o--|| EXEC-UNIT-REC-VALUE: connects
    EXEC-UNIT-REL }o--|| EXEC-UNIT: connects
    EXEC-UNIT-EVENT-REL }o--|| EXEC-UNIT: connects
    EVENT ||--o{ EXEC-UNIT-EVENT-REL: is-connected-to
    EXEC-UNIT-USAGE }o--|| EXEC-UNIT: specifies-how-to-use
    EXEC-UNIT-NOTIFICATION }o--|| EXEC-UNIT: documents-issue-with
    EXEC-UNIT-NOTIFICATION-LINE }|--|| EXEC-UNIT-NOTIFICATION : is-part-of
    EXEC-UNIT-NOTIFICATION-REL }o--|| EXEC-UNIT-NOTIFICATION: connects
    EXEC-UNIT-PARTY-REL }o--|| EXEC-UNIT: connects
    LOCATION ||..o{ EXEC-UNIT: localizes
    LOCATION ||..o{ VENDOR: localizes
    EXEC-UNIT-MEAS-REL }o--|| EXEC-UNIT: connects
    PRODUCT ||--o{ EXEC-UNIT: is-connected-to
    EXEC-UNIT ||--o| BATCH: is-supertype-of
    EXEC-UNIT ||--o| SAMPLE: is-supertype-of
    EXEC-UNIT ||--o| EXPERIMENT: is-supertype-of
    EXEC-UNIT ||--o| CAMPAIGN: is-supertype-of
    EXEC-UNIT ||--o| PROD-LOT: is-supertype-of
    PRODUCT ||--o{ PROD-LOT: is-instanced-by
    PARTY ||--o{ EXEC-UNIT-PARTY-REL: is-connected-to
    VENDOR |o--|| PARTY: is-subtype-of
    INDIVIDUAL |o--|| PARTY: is-subtype-of
    VENDOR ||..o{ PRODUCT: is-providing
    PRODUCT }o--|| PRODUCT-GROUP: is-classified-by
    PRODUCT-GROUP }o--|| PRODUCT-GROUP-TYPE: is-classified-by
    EXPERIMENT }o..|| STANDARD: is-following
    EXPERIMENT }o--|| DOC-STATUS: has
```