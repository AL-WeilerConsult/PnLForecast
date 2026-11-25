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

## Measure `_Measures[Version Legend]` (vor Umstellung auf version_name)

```dax
VAR _Versions = FILTER ( VALUES ( dim_version[version_report] ), NOT ISBLANK ( dim_version[version_report] ) )
VAR _Top = TOPN ( 3, _Versions, dim_version[version_report], ASC )
VAR _Ranked = ADDCOLUMNS ( _Top, "@Slot", RANKX ( _Top, dim_version[version_report], , ASC ) )
VAR _Legend = CONCATENATEX ( _Ranked, [@Slot] & " = " & dim_version[version_report], "  ·  ", [@Slot], ASC )
VAR _Hint = IF ( COUNTROWS ( _Versions ) > 3, "  (max. 3 versions, further selections ignored)" )
VAR _Unit = "in Tsd. €"
RETURN IF ( _Legend = "", _Unit, _Legend & _Hint & "  ·  " & _Unit )
```

Rückbau: neue Spalten subgroup_display, subgroup_sort, agency_label, profitcenter_label und die Hierarchie
`Organisation` aus dem Modell löschen, Feldparameter-Ausdruck oben wieder einsetzen.
