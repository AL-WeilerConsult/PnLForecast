# Backup SM_PnL vor KPI-Anpassung (2026-11-25)

Änderungen: „Staff Costs indirect“ aus `KPI_Selection` und `Parameter_KPIs` entfernt (Measures bleiben),
12 neue Measures `NB % / NB w/o Farming % / NB Opportunity / Contribution Margin Version 1-3` angelegt und
in `Parameter_KPIs` ergänzt. Rückbau: die beiden Partition-Ausdrücke unten wieder einsetzen, neue Measures löschen.

## `KPI_Selection` (berechnete Tabelle)
```dax
// KPI selection table driving the generic [KPI Value] measure.
// Columns: Value1 = KPI, Value2 = KPI Order, Value3 = Bereich, Value4 = Unit
{
    ( "PnL Value",                           0, "PnL", "Money" ),
    ( "Total Gross Income",                  1, "PnL", "Money" ),
    ( "Profit",                              2, "PnL", "Money" ),
    ( "Profit Margin",                       3, "PnL", "Percent" ),
    ( "New Business",                        4, "PnL", "Money" ),
    ( "Staff Cost",                          5, "PnL", "Money" ),
    ( "Staff Costs incl. Freelancer Costs",  6, "PnL", "Money" ),
    ( "Staff Costs indirect",                7, "PnL", "Money" ),
    ( "Total Freelancer Costs",              8, "PnL", "Money" ),
    ( "Personnel Cost Quota",                9, "PnL", "Percent" ),
    ( "Workforce Cost Elasticity",          10, "PnL", "Percent" ),
    ( "NB %",                               11, "PnL", "Percent" ),
    ( "NB w/o Farming %",                   12, "PnL", "Percent" ),
    ( "NB Opportunity",                     13, "PnL", "Money" ),
    ( "Contribution Margin",                14, "PnL", "Money" )
}
```

## `Parameter_KPIs` (Feldparameter)
```dax
{
    ("PnL Value 1", NAMEOF('_Measures'[PnL Value Version 1]), 0, "PnL Value"),
    ("PnL Value 2", NAMEOF('_Measures'[PnL Value Version 2]), 1, "PnL Value"),
    ("PnL Value 3", NAMEOF('_Measures'[PnL Value Version 3]), 2, "PnL Value"),
    ("Income 1", NAMEOF('_Measures'[Total Gross Income Version 1]), 3, "Total Gross Income"),
    ("Income 2", NAMEOF('_Measures'[Total Gross Income Version 2]), 4, "Total Gross Income"),
    ("Income 3", NAMEOF('_Measures'[Total Gross Income Version 3]), 5, "Total Gross Income"),
    ("Profit 1", NAMEOF('_Measures'[Profit Version 1]), 6, "Profit"),
    ("Profit 2", NAMEOF('_Measures'[Profit Version 2]), 7, "Profit"),
    ("Profit 3", NAMEOF('_Measures'[Profit Version 3]), 8, "Profit"),
    ("Margin 1", NAMEOF('_Measures'[Profit Margin Version 1]), 9, "Profit Margin"),
    ("Margin 2", NAMEOF('_Measures'[Profit Margin Version 2]), 10, "Profit Margin"),
    ("Margin 3", NAMEOF('_Measures'[Profit Margin Version 3]), 11, "Profit Margin"),
    ("New Business 1", NAMEOF('_Measures'[New Business Version 1]), 12, "New Business"),
    ("New Business 2", NAMEOF('_Measures'[New Business Version 2]), 13, "New Business"),
    ("New Business 3", NAMEOF('_Measures'[New Business Version 3]), 14, "New Business"),
    ("Staff Cost 1", NAMEOF('_Measures'[Staff Cost Version 1]), 15, "Staff Cost"),
    ("Staff Cost 2", NAMEOF('_Measures'[Staff Cost Version 2]), 16, "Staff Cost"),
    ("Staff Cost 3", NAMEOF('_Measures'[Staff Cost Version 3]), 17, "Staff Cost"),
    ("Staff Costs incl. Freelancer Costs 1", NAMEOF('_Measures'[Staff Costs incl. Freelancer Costs Version 1]), 18, "Staff Costs incl. Freelancer Costs"),
    ("Staff Costs incl. Freelancer Costs 2", NAMEOF('_Measures'[Staff Costs incl. Freelancer Costs Version 2]), 19, "Staff Costs incl. Freelancer Costs"),
    ("Staff Costs incl. Freelancer Costs 3", NAMEOF('_Measures'[Staff Costs incl. Freelancer Costs Version 3]), 20, "Staff Costs incl. Freelancer Costs"),
    ("Staff Costs indirect 1", NAMEOF('_Measures'[Staff Costs indirect Version 1]), 21, "Staff Costs indirect"),
    ("Staff Costs indirect 2", NAMEOF('_Measures'[Staff Costs indirect Version 2]), 22, "Staff Costs indirect"),
    ("Staff Costs indirect 3", NAMEOF('_Measures'[Staff Costs indirect Version 3]), 23, "Staff Costs indirect"),
    ("Total Freelancer Costs 1", NAMEOF('_Measures'[Total Freelancer Costs Version 1]), 24, "Total Freelancer Costs"),
    ("Total Freelancer Costs 2", NAMEOF('_Measures'[Total Freelancer Costs Version 2]), 25, "Total Freelancer Costs"),
    ("Total Freelancer Costs 3", NAMEOF('_Measures'[Total Freelancer Costs Version 3]), 26, "Total Freelancer Costs"),
    ("Personnel Cost Quota 1", NAMEOF('_Measures'[Personnel Cost Quota Version 1]), 27, "Personnel Cost Quota"),
    ("Personnel Cost Quota 2", NAMEOF('_Measures'[Personnel Cost Quota Version 2]), 28, "Personnel Cost Quota"),
    ("Personnel Cost Quota 3", NAMEOF('_Measures'[Personnel Cost Quota Version 3]), 29, "Personnel Cost Quota"),
    ("Workforce Cost Elasticity 1", NAMEOF('_Measures'[Workforce Cost Elasticity Version 1]), 30, "Workforce Cost Elasticity"),
    ("Workforce Cost Elasticity 2", NAMEOF('_Measures'[Workforce Cost Elasticity Version 2]), 31, "Workforce Cost Elasticity"),
    ("Workforce Cost Elasticity 3", NAMEOF('_Measures'[Workforce Cost Elasticity Version 3]), 32, "Workforce Cost Elasticity")
}
```
