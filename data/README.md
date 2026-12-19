# Columns

The JSON files hold the same records, with the sources, notes and these descriptions alongside. Empty CSV cells are `null` in JSON.

## Shipping containers

[`shipping-containers.csv`](shipping-containers.csv) · [`shipping-containers.json`](shipping-containers.json). One row per container type.

| Column | Meaning |
| --- | --- |
| `id` | Short identifier |
| `name` | Plain name |
| `type` | dry, reefer, flat rack or open top |
| `length_ft` | Nominal length in feet: 20, 40 or 45 |
| `high_cube` | yes = high cube (9 ft 6 in outside height); no = standard (8 ft 6 in) |
| `inside_length_mm` | Inside length (flat racks: between the corner posts) |
| `inside_width_mm` | Inside width (flat racks: between the side rails) |
| `inside_height_mm` | Inside height |
| `door_width_mm` | Door opening width; empty for flat racks |
| `door_height_mm` | Door opening height; empty for flat racks |
| `roof_opening_length_mm` | Open tops only: roof opening length |
| `roof_opening_width_mm` | Open tops only: roof opening width |
| `swing_header_opening_mm` | Open tops only: swing header opening, as published |
| `outside_length_mm` | Outside length |
| `outside_width_mm` | Outside width |
| `outside_height_mm` | Outside height |
| `outside_size_basis` | published by ONE, or nominal size of the series where ONE gives no outside size |
| `capacity_m3` | Load capacity as published (flat racks: nominal) |
| `tare_kg` | Empty weight of the container |
| `max_payload_kg` | Most cargo weight allowed |
| `max_gross_kg` | Most total weight allowed, container and cargo together |
| `note` | Versions, and published figures that do not add up |
| `source_url` | Where the figures come from |

## Pallets

[`pallets.csv`](pallets.csv) · [`pallets.json`](pallets.json). One row per pallet.

| Column | Meaning |
| --- | --- |
| `id` | Short identifier |
| `name` | Plain name |
| `long_side_mm` | Long side of the footprint |
| `short_side_mm` | Short side of the footprint |
| `height_mm` | Height (empty when there is no single figure) |
| `weight_kg_approx` | Approximate empty weight |
| `safe_working_load_kg` | Most load the pallet may carry in use, as published |
| `stacked_bottom_max_load_kg` | When laden pallets are stacked on a solid, even surface: the most load the bottom pallet may carry |
| `note` | EPAL's own order of length and width, and conditions |
| `source_url` | Where the figures come from |

## Chargeable weight factors

[`chargeable-weight-factors.csv`](chargeable-weight-factors.csv) · [`chargeable-weight-factors.json`](chargeable-weight-factors.json). One row per mode and convention.

| Column | Meaning |
| --- | --- |
| `mode` | Transport mode |
| `basis` | Which convention |
| `ratio` | Weight-to-volume ratio as forwarders write it (1:6 = 1 kg per 6 cubic decimetres) |
| `cm3_per_kg` | Volume divisor: cubic centimetres counted as 1 kg |
| `in3_per_lb` | Volume divisor in cubic inches per pound (imperial) |
| `kg_per_m3` | Kilograms counted for each cubic metre |
| `applied_to` | Worked out for the whole shipment or for each package |
| `rounding` | How sides and weights are rounded |
| `note` | Good to know |
| `source_urls` | Sources, separated by | in the CSV |

## Incoterms® 2020 rules at a glance

[`incoterms-2020.csv`](incoterms-2020.csv) · [`incoterms-2020.json`](incoterms-2020.json). One row per rule. Short summaries in our own words, not the rules.

| Column | Meaning |
| --- | --- |
| `rule` | Three-letter code |
| `name` | ICC's English name |
| `group` | E, F, C or D |
| `transport_mode` | any mode, or sea and inland waterway only |
| `named_place_is` | What the place named after the rule means |
| `risk_passes_to_buyer` | When the risk of loss or damage passes from the seller to the buyer, in our own words |
| `main_carriage_paid_by` | Who pays for the main transport |
| `insurance_by_seller` | Cargo insurance the seller must buy |
| `export_clearance_by` | Who clears the goods for export |
| `import_clearance_by` | Who clears the goods for import |
| `import_duties_paid_by` | Who pays import duties and taxes |
| `unloading_at_destination_by` | Who pays for unloading at the destination |

## Incoterms® 2020: who pays each step

[`incoterms-2020-costs.csv`](incoterms-2020-costs.csv) · [`incoterms-2020-costs.json`](incoterms-2020-costs.json). One row per rule; each step column says who pays: seller, buyer, "buyer unless in the seller's carriage contract", or no obligation.

| Column | Meaning |
| --- | --- |
| `rule` | Three-letter code |
| `packing_and_marking` | Packing and marking for transport |
| `loading_at_seller` | Loading at the seller's premises |
| `export_clearance` | Export clearance |
| `transport_to_departure_terminal` | Transport to the port, airport or terminal |
| `departure_terminal_handling` | Terminal handling at departure |
| `loading_on_main_transport` | Loading on the main vessel, aircraft or truck |
| `main_transport` | Main transport |
| `cargo_insurance` | Cargo insurance |
| `arrival_unloading_and_terminal_handling` | Unloading and terminal handling at arrival |
| `import_clearance` | Import clearance |
| `import_duties_and_taxes` | Import duties and taxes (such as VAT) |
| `transport_to_destination` | Transport from the arrival port or airport to the destination |
| `unloading_at_destination` | Unloading at the destination |
| `risk_passes_after` | The risk passes to the buyer once this step is done |
