# Food Circuit Data Model (Draft)

All identifiers are stable opaque IDs. Timestamps use ISO 8601 UTC. Quantities include units. Every assertion carries provenance and a status.

## Evidence states
`VERIFIED`, `ASSERTED`, `ESTIMATED`, `UNRESOLVED`, `NOT_APPLICABLE`, `SUPERSEDED`.

## Ingredient lot example
```json
{
  "ingredient_lot_id": "LOT-EXAMPLE-0001",
  "ingredient_name": "example ingredient",
  "material_category": "plant|animal|microbial|cultivated|mineral|other",
  "supplier_id": "SUPPLIER-0001",
  "origin": {"country": null, "region": null, "facility_id": null},
  "lot_code": null,
  "quantity": {"value": 1, "unit": "kg"},
  "allergens": [],
  "claims": [],
  "evidence_refs": [],
  "status": "ASSERTED"
}
```

## Transformation record
```json
{
  "transformation_id": "TR-EXAMPLE-0001",
  "operation": "mixing|fermentation|extrusion|printing|cooking|drying|freezing|other",
  "input_lots": [],
  "output_lots": [],
  "facility_id": "FACILITY-0001",
  "equipment_id": null,
  "process_parameters": {},
  "energy_input": {"value": null, "unit": "kWh"},
  "water_input": {"value": null, "unit": "L"},
  "yield": {"input_mass_kg": null, "edible_output_mass_kg": null},
  "hazard_controls": [],
  "timestamp": null,
  "evidence_refs": [],
  "status": "UNRESOLVED"
}
```

## Food batch
Record recipe ID and version, ingredient lot IDs, transformation IDs, serving mass, nutrition method, allergens, safety release state, responsible role, and evidence references.

## Impact record
Every metric specifies definition, functional unit, boundary, allocation method, geography, period, primary versus secondary data, uncertainty, sensitivity, reviewer, and evidence. Do not compare unlike boundaries or functional units without an explicit conversion and caveat.
