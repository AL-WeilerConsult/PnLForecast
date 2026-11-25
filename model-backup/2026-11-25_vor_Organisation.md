# Backup SM_PnL vor Organisations-Änderungen (2026-11-25)

Nur die Objekte, die für die Organisations-Punkte geändert werden. Alles andere bleibt unangetastet.

## Feldparameter `Parameter Brand &. Subgroup` (berechnete Tabelle, Partition-Ausdruck)

```dax
{
    ("brand", NAMEOF('dim_organisation'[brand]), 0),
    ("subgroup", NAMEOF('dim_organisation'[subgroup]), 1)
}
```

## `dim_organisation` (Direct Lake, gold.dim_organisation)

Spalten vorher (11): agency_id, agency_long_name, agency_short_name, base_element_org_structure, brand, hoc,
profitcenter_id, profitcenter_long_name, profitcenter_short_name, subgroup, top_level_element_org_structure.
Keine Sortierspalten, keine Hierarchien.

Rückbau: neue Spalten subgroup_display, subgroup_sort, agency_label, profitcenter_label und die Hierarchie
`Organisation` aus dem Modell löschen, Feldparameter-Ausdruck oben wieder einsetzen.
