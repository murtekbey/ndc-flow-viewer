# NDC Flow Viewer

**Live demo:** https://murtekbey.github.io/ndc-flow-viewer/

![NDC Flow Viewer with the demo flow loaded](docs/screenshot.jpg)

A single-file, offline viewer for IATA NDC 19.2 message flows. Drop a set of request/response XMLs
(or a zip of them) and see, step by step, what was sent, what came back, and how offers and offer items
travel from AirShopping through OfferPrice to OrderCreate.

Everything runs in the browser. There is no server, no build step and no network call: files never leave your computer.

## Usage

1. Open `index.html` in a browser (or serve the folder with any static server).
2. Drop the XML files, or a zip containing them, on the page.
   The number at the start of each file name sets the order (`1_AirShoppingRQ.xml`, `1_AirShoppingRS.xml`, `2_ServiceListRQ.xml`, …).
   Any subset of steps works.

Want to try it without your own files? Download [`demo/demo-flow.zip`](demo/demo-flow.zip) and drop it on the page: a made-up flow
(fictional airline ZZ, fictional agency and passenger) from AirShopping to a ticketed OrderCreate.

## Features

- **Step by step**: each RQ/RS pair with passengers, flights, offers, services, seats, prices and errors/warnings.
- **Offer → Order trace**: follows the selected offer and its items across steps. IDs are renumbered in every
  response, so steps are matched by flight and service keys.
- **Findings**: duplicated services, broken references, price changes between steps and similar issues.
- **AirShopping vs OfferPrice** comparison of the selected offer.
- **Search IDs** and an **XML** tab with links from every value back to its source file.
- **Copy summary**: a plain-text summary of the flow, ready to paste into an issue.
- **Export PDF**: a print-friendly A4 landscape report (uses the browser's print dialog).
- Light/dark theme following the OS setting.

## Supported messages

AirShopping, ServiceList, SeatAvailability, OfferPrice, OrderCreate (OrderViewRS), NDC 19.2.

## License

[MIT](LICENSE)
