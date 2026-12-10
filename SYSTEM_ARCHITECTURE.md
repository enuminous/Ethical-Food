# System Architecture

## Material circuit
`Inputs → Primary production → Ingredient processing → Formulation → Preparation / printing → Packaging → Distribution → Consumption → Surplus recovery → Biological / material recovery`

Information and accountability records accompany every transition.

## Layers
- Physical: land, water, seed, feed, energy, equipment, ingredients, packaging, transport, food, by-products, waste.
- Transformation: harvest, milling, fermentation, blending, extrusion, printing, cooking, freezing, portioning.
- Safety: hazard analysis, supplier controls, allergen management, sanitation, time-temperature controls, validation, recall readiness.
- Provenance: stable IDs, custody events, source evidence, transformation lineage, timestamps, uncertainty.
- Access and economics: cost per serving, producer and worker compensation, affordability, reach, delivery reliability.
- Governance: standards, evidence review, conflict disclosure, appeals, corrective action, versioning, independent assurance.

## Core records
`IngredientLot`, `Transformation`, `FoodBatch`, `DistributionEvent`, `RecoveryEvent`, `ImpactRecord`.

## Constraints
A QR code is only a pointer, not proof. Do not infer certification from marketing. Support offline workflows. Minimize personal data. Keep food-safety release independent from ethical and impact scoring.
