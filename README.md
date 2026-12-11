# Swasthya se Samruddhi

Static event website for the Health and Wellness Expo, scheduled for 17–19 December 2026 at Mahesh Bhavan.

The site is the self-contained `index.html` file. GitHub Actions deploys the repository root to GitHub Pages whenever changes are pushed to `main`.

The header links to the downloadable three-day itinerary PDF at `assets/swasthya-se-samruddhi-itinerary.pdf`. Its printable source is `assets/itinerary.html`; update both when the event schedule changes.

The Health Passport stores only collected station IDs in the visitor's browser. For booth QR codes, append `?passport=<station-id>` to the deployed site URL. Supported IDs are `wellness`, `ayurveda`, `physio`, `cpr`, `challenge`, and the optional `yoga` bonus stop. Quiz answers stay in the page and are not submitted.

Live site: https://hedaprateek.github.io/mnm-ichalkaranji/
