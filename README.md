# Logistics reference data

Reference data for shipping and trade, as CSV and JSON: shipping container sizes and weights, pallet sizes, chargeable weight factors and the Incoterms® 2020 rules at a glance. Plus blank templates for commercial invoice and packing list lines, product lists and carton lists.

Every figure links to its source, and the sums are checked: where a published figure does not add up, the data says so instead of hiding it. Corrections are welcome: [open an issue](../../issues) with a link to your source.

## Contents

| File | What it holds |
| --- | --- |
| [`data/shipping-containers.csv`](data/shipping-containers.csv) · [`.json`](data/shipping-containers.json) | 12 container types (dry, high cube, reefer, flat rack, open top): inside and outside sizes, door and roof openings, capacity, tare, payload and maximum gross weight |
| [`data/pallets.csv`](data/pallets.csv) · [`.json`](data/pallets.json) | EPAL 1, 2, 3, 6 and 7 pallets and the North American 48 x 40 in footprint |
| [`data/chargeable-weight-factors.csv`](data/chargeable-weight-factors.csv) · [`.json`](data/chargeable-weight-factors.json) | How air, express courier, sea LCL and rail freight turn volume into chargeable weight |
| [`data/incoterms-2020.csv`](data/incoterms-2020.csv) · [`.json`](data/incoterms-2020.json) | The 11 Incoterms® 2020 rules: transport mode, named place, where the risk passes, who pays the main carriage, insurance and clearance |
| [`data/incoterms-2020-costs.csv`](data/incoterms-2020-costs.csv) · [`.json`](data/incoterms-2020-costs.json) | Who pays each of 13 steps, from packing at the seller's door to unloading at the destination, under each rule |
| [`templates/`](templates/) | Blank CSV templates: commercial invoice and packing list lines, a product list, a carton list |
| [`examples/`](examples/) | The same templates filled in for one example shipment |

Column descriptions are in [`data/README.md`](data/README.md). All files are UTF-8, comma-separated, with one header row, a dot as the decimal sign and no thousands separators. Sizes are in millimetres, weights in kilograms and volumes in cubic metres, unless a column name says otherwise.

## Shipping containers

| Container | Inside L x W x H (mm) | Door W x H (mm) | Capacity (m³) | Tare (kg) | Max payload (kg) | Max gross (kg) |
| --- | --- | --- | --- | --- | --- | --- |
| 20 ft dry | 5,898 x 2,350 x 2,390 | 2,340 x 2,280 | 33.1 | 2,150 | 28,330 | 30,480 |
| 40 ft dry | 12,032 x 2,350 x 2,390 | 2,340 x 2,280 | 67.6 | 3,640 | 26,840 | 30,480 |
| 40 ft high cube dry | 12,032 x 2,350 x 2,695 | 2,340 x 2,585 | 76.2 | 3,700 | 28,800 | 32,500 |
| 45 ft high cube dry | 13,556 x 2,352 x 2,697 | 2,340 x 2,585 | 86.0 | 4,650 | 27,850 | 32,500 |
| 20 ft reefer | 5,456 x 2,288 x 2,263 | 2,290 x 2,221 | 28.2 | 2,810 | 27,670 | 30,480 |
| 40 ft high cube reefer | 11,590 x 2,284 x 2,544 | 2,290 x 2,502 | 67.5 | 4,490 | 30,510 | 34,000 \* |
| 20 ft flat rack | 5,568 x 2,194 x 2,213 | no door | 28.4 | 3,100 | 35,000 | 38,100 |
| 40 ft flat rack | 11,652 x 2,208 x 1,955 | no door | 53.2 | 6,200 | 38,800 | 45,000 |
| 40 ft high cube flat rack | 11,658 x 2,374 x 2,264 | no door | 64.3 | 6,250 | 52,500 | 58,600 \* |
| 20 ft open top | 5,898 x 2,350 x 2,348 | 2,340 x 2,280 | 32.5 | 2,240 | 28,240 | 30,480 |
| 40 ft open top | 12,022 x 2,350 x 2,348 | 2,340 x 2,280 | 66.3 | 3,880 | 26,600 | 30,480 |
| 40 ft high cube open top | 12,032 x 2,352 x 2,653 | 2,340 x 2,585 | 75.1 | 3,890 | 28,610 | 32,500 |

Figures as published by Ocean Network Express (ONE), read on 19 December 2026. Containers of the same type differ between owners and builds, so confirm the figures that matter with your carrier.

\* As published these do not add up: for the 40 ft high cube reefer, tare + payload = 35,000 kg against a maximum gross of 34,000 kg; for the 40 ft high cube flat rack, tare + payload = 58,750 kg against a maximum gross of 58,600 kg. Both are flagged in the `note` column: check with the carrier before you rely on them.

ONE gives outside sizes for its reefers and flat racks. For the dry and open top containers the data gives the nominal outside size of the series (20, 40 or 45 ft long, 8 ft wide, 8 ft 6 in or 9 ft 6 in high), marked as such in `outside_size_basis`.

Plan a load in your browser with the [Container Loading Calculator](https://qorenthera.com/logistics/container-loading-calculator/): how many cartons or pallets fit in a 20 ft, 40 ft or 40 ft high cube, and whether space, weight or the door runs out first.

## Pallets

| Pallet | Size (mm) | Height (mm) | Weight (kg, approx.) | Safe working load (kg) | Bottom pallet when stacked (kg) |
| --- | --- | --- | --- | --- | --- |
| EPAL 1 Euro pallet | 1,200 x 800 | 144 | 25 | 1,500 | 5,500 |
| EPAL 2 pallet | 1,200 x 1,000 | 162 | 35 | 1,250 | 4,250 |
| EPAL 3 pallet | 1,200 x 1,000 | 144 | 30 | 1,500 | 4,500 |
| EPAL 6 half pallet | 800 x 600 | 144 | 9.5 | 750 | 1,500 |
| EPAL 7 half pallet | 800 x 600 | 163 | 9.5 | 500 (in racks or by forklift) | 1,500 |
| 48 x 40 in pallet (North America) | 1,219 x 1,016 | varies | varies | varies | varies |

From EPAL's product sheets, read on 19 December 2026. EPAL writes some sizes in its own order (the Euro pallet as 800 x 1,200 mm); the data gives the long side first and keeps EPAL's order in the `note` column. The 48 x 40 in pallet has no single specification, so only its footprint is given.

Work out how many cartons fit on a pallet with the [Pallet Loading Calculator](https://qorenthera.com/logistics/pallet-loading-calculator/).

## Chargeable weight

Freight is charged on the actual weight or on a weight worked out from the volume, whichever is higher.

| Mode | 1 m³ counts as | Divisor | Worked out for |
| --- | --- | --- | --- |
| Air (IATA) | 166.67 kg | 6,000 cm³ per kg (1:6) | the whole shipment |
| Express courier | 200 kg | 5,000 cm³ per kg (1:5) | each package |
| Express courier, inches and pounds | about 199 kg | 139 in³ per lb | each package |
| Sea LCL (weight or measurement) | 1,000 kg | 1 m³ = 1 tonne (1:1) | the whole shipment |
| Rail | 333.33 kg | 3,000 cm³ per kg (1:3) | the whole shipment |

Road groupage has no single factor: each carrier sets its own, so use the one in your quote.

**Worked example.** The example carton list ([`examples/cartons-cbm-example.csv`](examples/cartons-cbm-example.csv)) has 190 cartons: 11.16 m³ and 3,300 kg gross.

| Mode | Volume weight | Actual weight | Charged on |
| --- | --- | --- | --- |
| Sea LCL | 11.16 m³ = 11.16 t | 3.30 t | 11.16 W/M (the volume) |
| Air (IATA) | 11,160,000 cm³ ÷ 6,000 = 1,860 kg | 3,300 kg | 3,300 kg (the weight) |
| Rail | 11.16 m³ x 333.33 = 3,720 kg | 3,300 kg | 3,720 kg (the volume) |

Same goods, different answers: by sea and rail the volume decides, by air the weight does. Express couriers check each package on its own: one carton of vacuum bottles (52 x 36 x 30 cm, 12.6 kg) has a volumetric weight of 11.23 kg, so the carrier charges the actual 12.6 kg, rounded by its own steps.

Try your own figures with the [CBM Calculator](https://qorenthera.com/logistics/cbm-calculator/) and the [Chargeable Weight Calculator](https://qorenthera.com/logistics/chargeable-weight-calculator/), then compare forwarder quotes in one currency with the [Freight Cost Calculator](https://qorenthera.com/logistics/freight-cost-calculator/).

## Incoterms® 2020

| Rule | Name | Transport | Risk passes to the buyer | Main carriage paid by | Seller must insure |
| --- | --- | --- | --- | --- | --- |
| EXW | Ex Works | any mode | When the goods are placed at the buyer's disposal at the named place, not loaded on any collecting vehicle. | buyer | no |
| FCA | Free Carrier | any mode | When the goods are delivered to the carrier or other person named by the buyer at the named place: loaded on the buyer's vehicle if that place is the seller's premises, otherwise on the seller's vehicle, ready for unloading. | buyer | no |
| CPT | Carriage Paid To | any mode | When the goods are handed to the carrier the seller has contracted (the first carrier, unless agreed otherwise), although the seller pays the carriage to the named destination. | seller | no |
| CIP | Carriage and Insurance Paid To | any mode | When the goods are handed to the carrier the seller has contracted (the first carrier, unless agreed otherwise), although the seller pays the carriage to the named destination. | seller | Institute Cargo Clauses (A), 110% of the price |
| DAP | Delivered at Place | any mode | When the goods are placed at the buyer's disposal at the named destination, on the arriving means of transport, ready for unloading. | seller | no |
| DPU | Delivered at Place Unloaded | any mode | When the goods have been unloaded and placed at the buyer's disposal at the named destination. | seller | no |
| DDP | Delivered Duty Paid | any mode | When the goods, cleared for import, are placed at the buyer's disposal at the named destination, on the arriving means of transport, ready for unloading. | seller | no |
| FAS | Free Alongside Ship | sea and inland waterway | When the goods are placed alongside the ship (for example on the quay or a barge) at the named port of shipment. | buyer | no |
| FOB | Free on Board | sea and inland waterway | When the goods are on board the ship at the named port of shipment. | buyer | no |
| CFR | Cost and Freight | sea and inland waterway | When the goods are on board the ship at the port of shipment, although the seller pays the freight to the named port of destination. | seller | no |
| CIF | Cost Insurance and Freight | sea and inland waterway | When the goods are on board the ship at the port of shipment, although the seller pays the freight to the named port of destination. | seller | at least Institute Cargo Clauses (C), 110% of the price |

These are short summaries in our own words, not the rules themselves: the official text is published by [ICC](https://iccwbo.org/business-solutions/incoterms-rules/). Three things worth knowing:

- FAS, FOB, CFR and CIF are for sea and inland waterway transport. When the goods are handed to the carrier before they are loaded, as with containers delivered to a terminal, FCA, CPT or CIP usually fit better.
- Always write the rule with its named place and the edition, for example *FCA Ningbo, Incoterms® 2020*.
- [`incoterms-2020-costs.csv`](data/incoterms-2020-costs.csv) shows each rule with its usual named place: FCA at the departure terminal, CPT, CIP and the D rules at the final destination, CFR and CIF at the port of arrival. A different named place moves the split.

Find the rule that fits your shipment, and compare the price under each rule, with the [Incoterms® 2020 selector](https://qorenthera.com/logistics/incoterms-2020-guide-and-selector/).

> The Incoterms® Rules are protected by copyright owned by ICC. Further information on the Incoterm® Rules may be obtained from the ICC website [iccwbo.org](https://iccwbo.org/business-solutions/incoterms-rules/). Incoterms® and the Incoterms® 2020 logo are trademarks of ICC. Use of these trademarks does not imply association with, approval of or sponsorship by ICC unless specifically stated above.

## Templates

| Template | One row per | Paste into |
| --- | --- | --- |
| [`commercial-invoice-packing-list.csv`](templates/commercial-invoice-packing-list.csv) | item: weights are totals for the row, sizes are per package | [Commercial Invoice Generator](https://qorenthera.com/logistics/commercial-invoice-generator/) or [Packing List Generator](https://qorenthera.com/logistics/packing-list-generator/): **Paste rows from Excel or Google Sheets**, then **Add these rows** |
| [`product-list.csv`](templates/product-list.csv) | product: weights and sizes per package | the same pages, under **Your saved work**: **Paste products from Excel or Google Sheets**, then **Add these products** |
| [`cartons-cbm.csv`](templates/cartons-cbm.csv) | carton size: weight per carton | [CBM Calculator](https://qorenthera.com/logistics/cbm-calculator/): **Paste from Excel**, then **Add these rows** |

Open a template in Excel or Google Sheets, fill it in, then copy the rows together with the header row and paste them in. The headers are also recognised in Spanish, French, Portuguese and Arabic. The invoice and the packing list share their items, so one paste fills both. To try it first, use the filled-in copies in [`examples/`](examples/): one shipment of 190 cartons of vacuum bottles, bamboo chopping boards and cotton kitchen towels.

## Use with credit

Licensed under [CC BY 4.0](LICENSE): you may copy, share and adapt the data, commercially too, as long as you give credit. Suggested credit line:

> Source: Logistics reference data by Qorenthera (https://qorenthera.com), CC BY 4.0

Citation details are in [`CITATION.cff`](CITATION.cff). When you republish figures, please name the original sources below as well.

This is reference data, not a guarantee: carriers' containers and pallets vary, and practices change. Check the figures that matter with your carrier or forwarder before you book. Nothing here is legal or customs advice.

## Sources

- Ocean Network Express (ONE): [Container information](https://www.one-line.com/en/standard-page/dry-containers) (dry, reefer, flat rack and open top containers), read 19 December 2026.
- EPAL: [EPAL 1 Euro pallet](https://www.epal-pallets.org/eu-en/load-carriers/epal-euro-pallet), [EPAL 2 pallet](https://www.epal-pallets.org/eu-en/load-carriers/epal-2-pallet), [EPAL 3 pallet](https://www.epal-pallets.org/eu-en/load-carriers/epal-3-pallet), [EPAL 6 half pallet](https://www.epal-pallets.org/eu-en/load-carriers/epal-6-half-pallet), [EPAL 7 half pallet](https://www.epal-pallets.org/eu-en/load-carriers/epal-7-half-pallet), read 19 December 2026.
- DHL Global Forwarding: [Calculating chargeable weights](https://www.dhl.com/gb-en/home/global-forwarding/freight-forwarding-education-center/calculating-chargeable-weights.html) and [The cost drivers of LCL rates](https://www.dhl.com/gb-en/home/global-forwarding/freight-forwarding-education-center/the-cost-drivers-of-lcl-rates.html), read 4 December 2026.
- ASEAN air freight course, chapter 5: [Calculation of air freight](https://asean.org/wp-content/uploads/2023/02/Air-Freight-C5.-Calculation-of-Air-Freight-PPT-Trainer-V2.pdf) (IATA TACT Rules 3.4 and 3.9.4), read 4 December 2026.
- DHL Express: [volumetric weight](https://dct.dhl.com/help), read 4 December 2026.
- ICC: [Incoterms® rules](https://iccwbo.org/business-solutions/incoterms-rules/).

## About

Maintained by [Qorenthera](https://qorenthera.com), free browser tools for importers and exporters: commercial invoices, packing lists, container planning, landed cost and freight quotes. The tools run in your browser, and what you type stays on your device.

Guides: [LCL vs FCL: when a full container pays off](https://qorenthera.com/guides/lcl-vs-fcl/) · [Shipping from China to Europe: a step-by-step guide for importers](https://qorenthera.com/guides/shipping-from-china-to-europe/)

Pricing a shipment? [Request freight quotes](https://qorenthera.com/logistics/freight-quotes/) from up to 3 forwarders who work your route.

## Changelog

- 1.0.0 (19 December 2026): first release.
