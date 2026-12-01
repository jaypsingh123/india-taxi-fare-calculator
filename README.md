# India Taxi Fare Calculator

A lightweight, responsive, open-source taxi fare estimator for India. It runs entirely in the browser and requires no API key, backend, database or build step.

## Features
- Estimate fares from a manually entered road distance.
- Vehicle presets with editable per-kilometre rates.
- One-way and round-trip calculations.
- Optional extra charges.
- Responsive layout and accessible form labels.
- No external JavaScript dependencies or tracking scripts.

## Calculation assumptions
- The distance entered is the one-way road distance.
- Round trip multiplies the entered distance by two.
- Distance fare = billable distance × rate per kilometre.
- Total estimate = distance fare + extra charges.
- The calculator does not determine map distance, minimum billing distance, waiting charges, taxes, driver allowance or operator-specific rules automatically.

Preset rates are illustrative defaults, not official or universal Indian tariffs. Update them before commercial use and confirm final quotes with the operator.

## Run locally
1. Clone or download this repository.
2. Open `index.html` in a modern browser.

## Customize rates
Edit the `rates` object at the top of `app.js`. The values are sample defaults: sedan 13, Ertiga 20, Rumion 20, Carens 22, Crysta 25 and Hycross 30 (₹/km).

## Deploy with GitHub Pages
1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/(root)` folder, then save.
4. Wait for the Pages URL to become available.

## Attribution
Created and maintained by [Journeyio Cabs](https://cabs.journeyio.in/). This independent educational project is not affiliated with a government transport authority or any third-party travel platform.

## Contributing
Bug reports and practical improvements are welcome. Keep calculations transparent and document new assumptions.

## License
MIT. See [LICENSE](LICENSE).