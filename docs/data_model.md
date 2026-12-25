# Data Model: EUDR Rubber Traceability (MongoDB)

Version 1.0

## EUDR Data Rules

| Rule ID | Source | Rule | Field(s) | How it is enforced |
| --- | --- | --- | --- | --- |
| R1 | EUDR Art. 2(13), Recital 46 | Land must not have been deforested after 31 Dec 2020. | plots.deforestation_check: cutoff_date, checked_on, result | Validator: result must be compliant, non_compliant or pending. The release rule blocks shipments with other results. |
| R2 | EUDR Art. 2(28) | Plots over 4 ha need a Polygon. Plots of 4 ha or less may use a Point or a Polygon. Coordinates need at least six decimal digits. | plots.location (GeoJSON), plots.area_ha | Validator: area_ha <= 4 or location.type is Polygon. 2dsphere index. Decimal digits checked before import. |
| R3 | EUDR Art. 9(1)(d), Annex II item 3 | The due diligence statement must include the geolocation of every contributing plot. | due_diligence_statements.plots[]: plot_id, location, deforestation_result, checked_on, legality_verified | Validator: at least one plot. Aggregation compares the list with the plots traced from the shipment. |
| R4 | EUDR Art. 3(b), Art. 9(1)(h) | Rubber must be produced legally, with evidence. | plots.legality_checks[]: document_type, reference_no, status | Validator: allowed status values. Missing evidence is stored as pending, not rejected. The release rule blocks shipments with unverified plots. |
| R5 | EUDR Annex I | Natural rubber is covered under HS heading 4001. Annex I also lists other rubber products, but they are out of scope because the company exports raw natural rubber only. | shipments.hs_code (string) | Validator: pattern ^4001. This is a company scope rule, not the full EUDR scope. Widen the pattern if the product range changes. |
| R6 | PDPA No. 9 of 2022 (key provisions from 1 Jan 2027) | Data that identifies a person must be protected. NIC, phone, address and buyer contact email are hidden from auditors. Supplier names and plot locations stay visible because the trace needs them. | suppliers.personal: nic, phone, address; shipments.buyer.contact_email | Role-based access. Auditor views exclude these fields. |
| R7 | EUDR Art. 4(3), 9(1), 12(5) | Operators must keep statements and due diligence information for five years. The company keeps matching records for six years to support the importer and allow a margin. | due_diligence_statements.submitted_on | No TTL index on traceability collections. The application role cannot delete these records. |

EUDR article numbers checked against the consolidated text of Regulation (EU) 2023/1115 dated 26 December 2025.

## Business Questions

| ID | Who asks | Question | Action taken on the answer | Rules |
| --- | --- | --- | --- | --- |
| Q1 | Compliance manager | Which plots supplied the rubber in shipment SHP-2026-014? | Build the evidence pack for the shipment. | R3 |
| Q2 | Compliance manager | Which plots supplying shipment SHP-2026-014 fail the deforestation check or have no verified legality document? | Hold the shipment until they are resolved or removed. | R1, R4 |
| Q3 | Field officer | Which registered plots overlap a protected area? | Suspend buying and arrange a site visit. | R2, R4 |
| Q4 | Field officer | Which plots are within 5 km of collection centre CC-03? | Plan the week's field visits. | R2 |
| Q5 | Field officer | Which suppliers in Kegalle district have at least one plot with no verified legality document? | Contact the supplier for the missing document. | R4 |
| Q6 | Procurement manager | How much dry rubber (kg) did each district deliver in November 2026? | Adjust buying targets by district. | - |
| Q7 | Export manager | Which plots traced from shipment SHP-2026-014 are missing from its due diligence statement? | Correct the plot list before it goes to the EU importer. | R3 |
| Q8 | Auditor | Which plot checks support shipment SHP-2026-014, with all fields marked Hide excluded? | Verify the evidence without seeing personal data. | R1, R4, R6 |
| Q9 | Compliance manager | Which batches have an output weight greater than the dry rubber delivered into them? | Investigate possible undeclared rubber. | R1, R3 |
| Q10 | Export manager | How much HS 4001 rubber (kg) was shipped to each EU country in 2026? | Prioritise statements for the largest markets. | R5 |

## Entities & Relationships

### Entities

| Entity | What it represents |
| --- | --- |
| suppliers | Smallholder, estate or dealer who delivers rubber |
| plots | A piece of land where rubber is grown |
| collection_centres | A place where latex is received and weighed |
| latex_deliveries | One delivery of latex on one date |
| batches | One processing lot at the factory |
| shipments | One export consignment to an EU buyer |
| due_diligence_statements | The evidence pack for one shipment: a snapshot of its plots and check results, plus the reference number returned by the importer |
| protected_areas | Boundary of a protected area |

### Relationships

| From | To | Cardinality | Reason |
| --- | --- | --- | --- |
| suppliers | plots | 1 : many | A smallholder or estate can hold several plots. A dealer has none. |
| plots | deforestation check | 1 : 1 | Only the current result is kept for each plot. |
| plots | legality checks | 1 : many | A plot can have several documents. |
| suppliers | latex_deliveries | 1 : many | One supplier delivers many times. |
| collection_centres | latex_deliveries | 1 : many | Each delivery is received at one centre. |
| plots | latex_deliveries | many : many | A dealer delivery can mix latex from several plots. The weight from each plot is recorded. |
| latex_deliveries | batches | many : many | A batch mixes deliveries, and a delivery can be split between batches. The weight used is recorded. |
| batches | shipments | many : many | A shipment holds several batches, and a batch can be split between shipments. The weight shipped is recorded. |
| shipments | due_diligence_statements | 1 : 0 or 1 | A new shipment has no statement yet. One statement per shipment is a simplifying assumption. |
| plots | protected_areas | many : many | Not stored. Calculated with $geoIntersects. |

### Traceability path

| Step | From - To | Link field | Cardinality |
| --- | --- | --- | --- |
| 1 | shipment - statement | due_diligence_statements.shipment_id | 1 : 0 or 1 |
| 2 | shipment - batch | shipments.batches[].batch_id | many : many |
| 3 | batch - delivery | batches.inputs[].delivery_id | many : many |
| 4 | delivery - plot | latex_deliveries.sources[].plot_id | many : many |
| 5a | plot - supplier (land holder) | plots.supplier_id | many : 1 |
| 5b | delivery - supplier (who delivered) | latex_deliveries.supplier_id | many : 1 |

For a dealer delivery, 5a and 5b return different suppliers. The EUDR trace uses 5a because it follows the land.

## Embed vs Reference Decisions

### Tests

- T1: Is it read together with its parent? Yes suggests embed.
- T2: Does it stay small? No means reference.
- T3: Is it queried on its own? Yes suggests reference.
- T4: Is it shared, or does it change separately? Yes suggests reference.
- T5: Must it stay frozen as it was on a certain date? Yes means embed a snapshot, and this overrides the other tests.

### Decisions

| ID | Relationship | T1 | T2 | T3 | T4 | T5 | Decision | Where it is stored | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D1 | supplier - personal details | Y | Y | N | N | N | Embed | suppliers.personal | Each supplier has one set, and grouping it makes it easy to hide from auditors. |
| D2 | plot - supplier | N | Y | Y | Y | N | Reference | plots.supplier_id | Plots are searched by location on their own, and supplier details change separately. |
| D3 | plot - deforestation check | Y | Y | N | N | N | Embed | plots.deforestation_check | There is one current result, and it is always read with the plot. |
| D4 | plot - legality checks | Y | Y | N | N | N | Embed | plots.legality_checks[] | The list is short and always read with the plot. |
| D5 | delivery - supplier and centre | N | N | Y | Y | N | Reference | latex_deliveries.supplier_id, latex_deliveries.centre_id | Deliveries grow without limit, so they cannot sit inside a supplier or centre. |
| D6 | delivery - plots | N | Y | Y | Y | N | Reference, in an embedded array | latex_deliveries.sources[]: plot_id, wet_weight_kg | The plot stays separate, while its weight belongs to this delivery. |
| D7 | batch - deliveries | N | Y | Y | Y | N | Reference, in an embedded array | batches.inputs[]: delivery_id, dry_weight_kg | The delivery stays separate, while the weight used belongs to this batch. |
| D8 | shipment - batches | N | Y | Y | Y | N | Reference, in an embedded array | shipments.batches[]: batch_id, weight_kg | The batch stays separate, while the weight shipped belongs to this shipment. |
| D9 | statement - shipment | N | Y | Y | Y | N | Reference | due_diligence_statements.shipment_id | Each has its own life cycle, and a unique index prevents a second statement for the same shipment. |
| D10 | statement - plots | Y | Y | Y | Y | Y | Embed a deliberate snapshot | due_diligence_statements.plots[]: plot_id, location, deforestation_result, checked_on, legality_verified | The statement must keep the geolocations exactly as declared, even if the plot is updated later. |
| D11 | plot - protected area | N | Y | Y | Y | N | Not stored | Calculated with $geoIntersects | A stored link would be out of date if a boundary changed. |

## Collection Fields

Key:
- R = required, O = optional.
- PD = personal data. Hide = removed from the auditor view. Keep = personal, but auditors need it. "-" = not personal.
- _id is a readable string code, so objectId is not used.
- Fields listed as double also accept int in the validator (bsonType "number"), because mongosh stores 120 as an int.

### suppliers

| Field | BSON type | R/O | PD | Notes |
| --- | --- | --- | --- | --- |
| _id | string | R | - | SUP-0001 |
| type | string | R | - | smallholder, estate or dealer |
| name | string | R | Keep | Identifies a person if smallholder |
| district | string | R | - | |
| personal | object | O | Hide | Whole object is hidden (R6) |
| personal.nic | string | O | Hide | Old and new NIC formats |
| personal.phone | string | O | Hide | String keeps the leading zero |
| personal.address | string | O | Hide | |
| registration_no | string | O | - | Estates only |
| certifications | array of string | O | - | Estates only |
| dealer_licence_no | string | O | - | Dealers only |

Intentionally varied: a smallholder may have only the required fields, an estate adds registration_no and certifications, and a dealer adds dealer_licence_no.

### plots

| Field | BSON type | R/O | PD | Notes |
| --- | --- | --- | --- | --- |
| _id | string | R | - | PLT-0001 |
| supplier_id | string | R | - | Reference to suppliers: the land holder |
| district | string | R | - | |
| area_ha | double | R | - | Greater than 0 |
| location | object | R | Keep | GeoJSON Point or Polygon (R2). Can be linked to a smallholder. |
| land_tenure | string | O | - | Often unknown for smallholders |
| planted_year | int | O | - | |
| deforestation_check | object | R | - | R1 |
| deforestation_check.cutoff_date | date | R | - | 2020-12-31 |
| deforestation_check.result | string | R | - | compliant, non_compliant or pending |
| deforestation_check.checked_on | date | O | - | Missing while pending |
| legality_checks | array of object | R | - | May be empty (R4) |
| legality_checks[].document_type | string | R | - | |
| legality_checks[].status | string | R | - | verified, pending or rejected |
| legality_checks[].reference_no | string | O | - | Missing while pending |

### collection_centres

| Field | BSON type | R/O | PD | Notes |
| --- | --- | --- | --- | --- |
| _id | string | R | - | CC-03 |
| name | string | R | - | |
| district | string | R | - | |
| location | object | R | - | GeoJSON Point, start point for Q4 |

### latex_deliveries

| Field | BSON type | R/O | PD | Notes |
| --- | --- | --- | --- | --- |
| _id | string | R | - | DEL-000001 |
| supplier_id | string | R | - | Reference to suppliers: who delivered |
| centre_id | string | R | - | Reference to collection_centres |
| tapped_on | date | R | - | Production date |
| delivered_on | date | R | - | |
| drc_percent | double | R | - | Dry rubber content, 0 to 100 |
| sources | array of object | R | - | At least 1 entry |
| sources[].plot_id | string | R | - | Reference to plots |
| sources[].wet_weight_kg | double | R | - | Greater than 0 |

Dry weight is calculated, not stored: wet_weight_kg x drc_percent / 100.

### batches

| Field | BSON type | R/O | PD | Notes |
| --- | --- | --- | --- | --- |
| _id | string | R | - | BAT-2026-0001 |
| processed_on | date | R | - | |
| grade | string | R | - | For example RSS1 |
| inputs | array of object | R | - | At least 1 entry |
| inputs[].delivery_id | string | R | - | Reference to latex_deliveries |
| inputs[].dry_weight_kg | double | R | - | Dry rubber used from that delivery |
| output_weight_kg | double | R | - | Greater than 0 |

### shipments

| Field | BSON type | R/O | PD | Notes |
| --- | --- | --- | --- | --- |
| _id | string | R | - | SHP-2026-014 |
| status | string | R | - | preparing, held, ready or shipped |
| hs_code | string | R | - | Pattern ^4001 (R5) |
| destination_country | string | R | - | Two-letter code, for example DE |
| buyer | object | R | - | |
| buyer.name | string | R | - | Company name |
| buyer.contact_email | string | O | Hide | May identify a person |
| shipped_on | date | O | - | Missing until shipped |
| batches | array of object | R | - | At least 1 entry |
| batches[].batch_id | string | R | - | Reference to batches |
| batches[].weight_kg | double | R | - | Greater than 0 |

### due_diligence_statements

| Field | BSON type | R/O | PD | Notes |
| --- | --- | --- | --- | --- |
| _id | string | R | - | DDS-2026-014 |
| shipment_id | string | R | - | Reference to shipments, unique index |
| status | string | R | - | draft, sent_to_importer or submitted |
| prepared_on | date | R | - | |
| country_of_production | string | R | - | LK |
| importer_reference_no | string | O | - | Added when the importer returns it |
| submitted_on | date | O | - | Submission date reported by the importer (R7) |
| plots | array of object | R | - | At least 1 entry, snapshot (D10) |
| plots[].plot_id | string | R | - | |
| plots[].location | object | R | Keep | Copied from plots |
| plots[].deforestation_result | string | R | - | Copied from plots |
| plots[].checked_on | date | O | - | Copied from plots |
| plots[].legality_verified | bool | R | - | True if the plot had a verified legality document when copied |

### protected_areas

| Field | BSON type | R/O | PD | Notes |
| --- | --- | --- | --- | --- |
| _id | string | R | - | PA-01 |
| name | string | R | - | Fictional |
| boundary | object | R | - | GeoJSON Polygon or MultiPolygon |

### Conditional and process rules

| Rule | How it is enforced |
| --- | --- |
| A shipped shipment must have shipped_on. | Validator |
| A plot whose result is not pending must have checked_on. | Validator |
| A submitted statement must have importer_reference_no and submitted_on. | Validator |
| Release rule: a shipment becomes ready only if it has a statement and Q2 and Q7 return no plots. | Application check before the status update |
| A statement's plots[] can be edited only while its status is draft. | Application update filter: status is draft |

### Data model diagram

![MongoDB data model for EUDR rubber traceability](data_model.png)

Editable source: data_model.drawio

In the diagram, 1..* means at least one, 0..* means none or many, and 0..1 means none or one.

## Question-to-Design Mapping

"Trace" means shipments - batches - latex_deliveries - plots, joined on _id at each step.

| Question | Collections | Fields filtered on | Other fields used | Index needed |
| --- | --- | --- | --- | --- |
| Q1 | Trace | shipments._id | batches[].batch_id, inputs[].delivery_id, sources[].plot_id | Default _id |
| Q2 | Trace | shipments._id, plots.deforestation_check.result, plots.legality_checks[].status | Same links as Q1 | Default _id |
| Q3 | protected_areas, plots | plots.location, protected_areas.boundary | plots.supplier_id | I1, I2 |
| Q4 | collection_centres, plots | collection_centres._id, plots.location | collection_centres.location | I1 |
| Q5 | suppliers, plots | suppliers.district, plots.supplier_id, plots.legality_checks[].status | suppliers.name | I3, I4 |
| Q6 | latex_deliveries, plots | latex_deliveries.delivered_on | sources[].plot_id, sources[].wet_weight_kg, drc_percent, plots.district | I5 |
| Q7 | Trace, due_diligence_statements | shipments._id, due_diligence_statements.shipment_id | due_diligence_statements.plots[].plot_id | I6 |
| Q8 | Trace, suppliers (auditor views) | shipments._id | plots.deforestation_check, plots.legality_checks, plots.supplier_id, suppliers.name | Default _id |
| Q9 | batches, latex_deliveries | None: checks every batch | output_weight_kg, inputs[].dry_weight_kg, inputs[].delivery_id, sources[].wet_weight_kg, drc_percent | None: full scan is expected |
| Q10 | shipments | status, shipped_on, hs_code, destination_country | batches[].weight_kg | I7 |

### Indexes to create

| ID | Collection | Index | Purpose |
| --- | --- | --- | --- |
| I1 | plots | { location: "2dsphere" } | Q3, Q4 |
| I2 | protected_areas | { boundary: "2dsphere" } | Q3: the 200 m check for Point plots |
| I3 | suppliers | { district: 1 } | Q5 |
| I4 | plots | { supplier_id: 1 } | Q5: join from supplier to plots |
| I5 | latex_deliveries | { delivered_on: 1 } | Q6 |
| I6 | due_diligence_statements | { shipment_id: 1 }, unique | Q7, and prevents a second statement per shipment (D9) |
| I7 | shipments | { status: 1, shipped_on: 1 } | Q10 |

## Open Issues

### Known limitations and how they are handled

- Q3: a plot stored as a Point is tested only at that point. Points within 200 m of a protected area are also flagged for a site visit. This can still miss a long, narrow plot.
- Q9: inputs[].dry_weight_kg is entered at the factory. A second check lists deliveries where the total dry weight used across all batches exceeds the calculated dry weight. A third check lists batches where the total weight shipped exceeds output_weight_kg.
- References are not enforced by MongoDB. A $lookup check lists documents that point to a missing record.
- The release rule and the draft-only rule are enforced by the application, not by MongoDB. A user with direct write access could bypass them.

### Unresolved choices and trade-offs

| ID | Choice | Current position | Trade-off | Revisit when |
| --- | --- | --- | --- | --- |
| C1 | Follow the trace with several $lookup stages, or store plot IDs on each shipment | $lookup | No duplicated data, but every trace needs several joins | A trace becomes slow with realistic data |
| C2 | Keep only the current deforestation result, or a full history | Current result, plus the snapshot in each statement | Simple, but a change between two statements is not recorded | An auditor asks when a result changed |
| C3 | One statement per shipment, or one covering several shipments | One | Easy to trace, but the importer may prefer to combine shipments | An importer asks for combined statements |
| C4 | Run the release check and status update separately, or in one transaction | Separately | Works on a single server, but data could change between the two steps. Transactions need a replica set. | The system runs on a replica set |
| C5 | Readable codes or ObjectId for _id | Readable codes | Easy to trace by eye, but the application must generate unique codes | Several sites create records at the same time |
| C6 | How long to keep NIC, phone and address | Not decided | Six years suits the evidence, but these fields are not needed for the trace and could be removed earlier | The PDPA retention rules have been read |
| C7 | Distance used to flag Point plots near a protected area | 200 m | A project estimate, not a legal value. A larger distance means more site visits. | Field visits show too many or too few flags |
