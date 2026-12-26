# FAA aircraft registry source files

This page describes the files in the FAA's **Releasable Aircraft Database** download. It is a guide to the source package, not a promise that every field is populated or every daily release has an identical layout.

## Official sources

- [Releasable Aircraft Database download page](https://www.faa.gov/licenses_certificates/aircraft_certification/aircraft_registry/releasable_aircraft_download)
- [Current database archive](https://registry.faa.gov/database/ReleasableAircraft.zip)
- [FAA file layout documentation (PDF)](https://registry.faa.gov/database/ardata.pdf)

The FAA page says the database is refreshed daily at 11:30 p.m. Central Time and distributed as comma-delimited `.txt` files inside a ZIP archive. The layout figures below come from the FAA PDF dated May 8, 2025. The archive members listed here were checked against the current ZIP; data sizes and record counts are intentionally omitted because they change between releases.

## Files in the archive

| Archive member | What it contains | FAA-documented record length | Documented sequence |
|---|---|---:|---|
| `MASTER.txt` | Master U.S. civil aircraft records: Mode S Code Hex, N-number, serial and make/model codes, engine code, registration/status details, dates, and airworthiness information. | 612 characters | N-number |
| `ACFTREF.txt` | Aircraft manufacturer, model, and series reference records, including aircraft type, engine type, category, seats, weight, and certificate details. | 158 characters | Aircraft manufacturer/model/series code |
| `ENGINE.txt` | Engine manufacturer/model reference records, including engine type, horsepower, and thrust. | 47 characters | Engine manufacturer/model code |
| `DOCINDEX.txt` | FAA-recorded document index entries. Collateral may refer to an aircraft, engine, propeller, spare parts, a document, or an unidentified item. | 168 characters | Collateral type, collateral, receipt date, and party |
| `RESERVED.txt` | N-numbers reserved by people or companies, with reservation and expiration-related details. | 192 characters | N-number |
| `DEALER.txt` | Dealer and aircraft-manufacturer applications for Dealer's Aircraft Registration Certificates. | 1,465 characters | Not specified |
| `DEREG.txt` | U.S. civil aircraft deregistered by the FAA, including Mode S Code Hex, aircraft identifiers, and deregistration status information. | 721 characters | Not specified |

The record-length figures are those printed in the FAA layout PDF; they should not be treated as validated raw-line byte lengths. The same documentation describes the records as comma-delimited.

## Ingestion identity and relationships

The project's canonical aircraft primary key is the FAA field **Mode S Code Hex**. It appears in both `MASTER.txt` (positions 602-611 in the FAA layout) and `DEREG.txt` (positions 711-720). Treat those as FAA layout positions, not raw text offsets: parse the comma-delimited records as CSV. The FAA documents a separate `Mode S Code` field; it is not the `Mode S Code Hex` key.

- Use the hex value as the aircraft identity when assembling the aircraft records. N-number is a registration attribute, not the primary key.
- Use `MASTER.txt` for master registration attributes. Ingest `DEREG.txt` as lifecycle/status information for aircraft, rather than creating a different aircraft identity just because the row comes from another file.
- Enrich aircraft attributes by joining the master record's manufacturer/model/series code to `ACFTREF.txt` and its engine manufacturer/model code to `ENGINE.txt`. These reference codes are not the aircraft primary key.
- Keep the hex value as text, trim surrounding whitespace, compare hexadecimal letters without regard to case, and preserve leading zeroes.
- Validate that the assembled aircraft entities have a nonblank, unique hex key. Make missing or duplicate keys visible as data-quality failures; do not silently substitute an N-number or another field.

## Desired aircraft output

The aircraft record exposed by this project should include:

| Output field | FAA source | Meaning | Example |
|---|---|---|---|
| `hex` | `MASTER.txt` / `DEREG.txt`: Mode S Code Hex | Canonical aircraft identifier and primary key. | `A008C5` |
| `manufacturer` | `ACFTREF.txt`: Aircraft Manufacturer Name | Manufacturer name, joined from the aircraft manufacturer/model/series code in the aircraft record. | `AIRBUS` |
| `model` | `ACFTREF.txt`: Model Name | Aircraft model and series name, joined from the aircraft manufacturer/model/series code. | `A321-211` |
| `registered_owner` | `MASTER.txt` / `DEREG.txt`: Registrant's Name | Registrant name from the FAA record; it is not necessarily the aircraft's operator. Some owner information may be withheld from public dissemination. The FAA file layouts do not include an operator flag code. | `DELTA AIR LINES INC` |

Example values are from a matching aircraft record in the FAA archive checked on December 25, 2026.

## How the files relate

- `MASTER.txt` is the master aircraft-registration records file. Its aircraft manufacturer/model/series code corresponds to the code in `ACFTREF.txt`; its engine manufacturer/model code corresponds to the key in `ENGINE.txt`.
- `DOCINDEX.txt` is a document index, not an aircraft-only table. Its collateral field has different meanings depending on collateral type, so not every row should be joined to an N-number.
- `RESERVED.txt` describes N-number reservations, not aircraft registrations.
- `DEREG.txt` is a separate source of deregistered aircraft records. Keep that lifecycle meaning distinct from the records and status codes in `MASTER.txt`.
- `DEALER.txt` describes dealer-certificate applications; its rows are not aircraft records.

## Parsing and interpretation notes

- Parse the files as CSV, honoring quoted fields; do not split on commas manually or assume the FAA layout's character positions are raw text offsets.
- Do not assume that a blank optional field is malformed. The FAA distinguishes required from permissible data and notes that permissible fields may be blank when the information was not supplied.
- Interpret dates and coded values according to each field's definition in the FAA layout. Date formats are not uniform across the files.
- The FAA notes that some owner information may be withheld from public dissemination. Treat owner names and addresses as potentially incomplete in this public release; do not infer that a missing value means the aircraft or registration record is invalid.
- The FAA download page notes that Aircraft Certificate Expiration Date was added to the master download. It also states that, effective July 30, 2024, `DOCINDEX.txt` gained a `Doc Type` field at the end of the record. Check the current archive and layout PDF when changing an ingestion schema.

For ingestion, retain the original archive and file names alongside any parsed or normalized data, so a loaded record can be traced to its source release.
