# Backup SM_PnL vor Data-Type-Gruppierung (2026-11-25)

Neu angelegt (Rückbau = löschen): Tabelle `Data Type Grouping` (berechnet), Beziehung
`Data Type Grouping[data_type]` → `fact_pnl[data_type]` (viele-zu-viele), Hierarchie `Data Type`.

Geändert: die vier Waterfall-Measures unten (Ergänzung `REMOVEFILTERS ( 'Data Type Grouping' )`).

## `_Measures[Adj Non-adjusted]`
```dax
VAR _Item = IF ( SELECTEDVALUE ( 'Waterfall Anchor'[Anchor] ) = "Comparison", "Comparison Version", "Current Version" )
RETURN
    CALCULATE (
        [Adj KPI Base],
        fact_pnl[data_type] = "As Reported",
        'Time/Version Intelligence'[Time/Version Intelligence] = _Item
    )
```

## `_Measures[Adj 1]`
```dax
VAR _Item = IF ( SELECTEDVALUE ( 'Waterfall Anchor'[Anchor] ) = "Comparison", "Comparison Version", "Current Version" )
RETURN
    CALCULATE (
        [Adj KPI Base],
        fact_pnl[data_type] = "Adjustments",
        FILTER ( ALL ( fact_pnl[project] ), LEFT ( fact_pnl[project], 6 ) = "ADJ_1." ),
        'Time/Version Intelligence'[Time/Version Intelligence] = _Item
    )
```

## `_Measures[Adj 2]`
```dax
VAR _Item = IF ( SELECTEDVALUE ( 'Waterfall Anchor'[Anchor] ) = "Comparison", "Comparison Version", "Current Version" )
RETURN
    CALCULATE (
        [Adj KPI Base],
        fact_pnl[data_type] = "Adjustments",
        FILTER ( ALL ( fact_pnl[project] ), LEFT ( fact_pnl[project], 6 ) = "ADJ_2." ),
        'Time/Version Intelligence'[Time/Version Intelligence] = _Item
    )
```

## `_Measures[Adj G]`
```dax
VAR _Item = IF ( SELECTEDVALUE ( 'Waterfall Anchor'[Anchor] ) = "Comparison", "Comparison Version", "Current Version" )
RETURN
    CALCULATE (
        [Adj KPI Base],
        fact_pnl[data_type] = "Adjustments",
        FILTER ( ALL ( fact_pnl[project] ), NOT ( LEFT ( fact_pnl[project], 6 ) IN { "ADJ_1.", "ADJ_2." } ) ),
        'Time/Version Intelligence'[Time/Version Intelligence] = _Item
    )
```
