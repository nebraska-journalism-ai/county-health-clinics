# County surgery centers, dialysis and health clinics

What surgery centers, dialysis and licensed clinics does your county have? A single-page app for local newsrooms, built on the monthly Nebraska DHHS Health Clinic, Ambulatory Surgical Center and ESRD license roster.

**Use it:** https://nebraska-journalism-ai.github.io/county-health-clinics/

## What it shows

- Licensed clinics and the change since the last roster for every county, including the counties with none
- How many are surgery centers, dialysis centers and public health clinics
- Each county's clinics with their kind, licensee and other locations
- Clinics that opened or left the roster
- Statewide counts by kind of clinic

Everything you see can be downloaded as a CSV.

## How it works

Plain HTML, CSS and JavaScript with no build step. The app reads `data/latest.csv` and `data/previous.csv`, the two newest rosters. A workflow (`.github/workflows/refresh-data.yml`) runs on the 17th of each month, a day after [dhhs-health-clinics](https://github.com/nebraska-journalism-ai/dhhs-health-clinics) collects the new roster, copies the two newest snapshots here, checks them and commits them. You can also run it by hand from the Actions tab.

`app.js` starts with a `CONFIG` block that says how to read this roster (field names, kinds, what to count). The rest is the same engine the Workshop's other county apps use.

## Data

Source: Nebraska Department of Health and Human Services, [Health Clinic, Ambulatory Surgical Center and ESRD license roster](https://dhhs.ne.gov/licensure/Documents/HC_ASC_ESRD%20Lic%20Roster.pdf). Parsed monthly by [dhhs-health-clinics](https://github.com/nebraska-journalism-ai/dhhs-health-clinics). Check a surprising number against the state's roster before you publish it.

## License

Code is MIT licensed. Credit: Nebraska Journalism AI Workshop.
