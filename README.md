# US Landfills, Transfer Stations & Drop-off Sites (free Missouri file + national sample)

Free files from the **Landfill Near Me** national dataset: landfills, transfer stations, recycling and compost drop-offs, and household hazardous waste sites across the United States.

- **Full dataset:** 20376 active and unknown-status facilities, plus closed sites, in CSV + GeoJSON, updated quarterly → https://landfill-near-me.com/data/
- **API:** nearest facility by ZIP or lat/lng, facility lookup, filter by accepted material → https://landfill-near-me.com/data/api/
- **Find a dump near you:** https://landfill-near-me.com

## Files

- `missouri-facilities.csv`: every open or unknown-status Missouri site we list (217 rows, all columns, with the source of each record)
- `sample-facilities.csv`: 25 rows from across the country

## Columns

See the header of each file. Blank means the source doesn't publish it. Hours, fees and accepted materials are included where we verified them on the facility's official website.

## Sources

Built from public government data: state environmental agency permit lists (48 states), U.S. EPA (LMOP, GHGRP, FRS), HIFLD, plus OpenStreetMap (© OpenStreetMap contributors, ODbL). Records are de-duplicated and checked against current regulatory status; closed, proposed and unpermitted sites are marked.

## License

The files here are under the [Open Database License 1.0](LICENSE) because some rows come from OpenStreetMap. Credit landfill-near-me.com and © OpenStreetMap contributors. Hours and fees change: call the site before a trip.

Maintained by the owner of landfill-near-me.com. The full national files and higher API limits are paid; the API has a free tier (1,000 calls a month).
