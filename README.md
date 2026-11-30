# SWK Residence

Landing page (French) and Wi-Fi captive portal for SWK Residence, Burkina Faso.

Live: https://swkresidence.letsgo-app.com

## Structure

- `index.html`: one-page website (static HTML, no build step, no database)
- `img/`: website photos
- `wifi/`: MikroTik hotspot login page (`login.html`, `alogin.html`, `md5.js`, `img/bg.jpg`)
  - On the website, `/wifi/` shows a preview only.
  - To use it on the router, see `wifi/INSTALLATION.txt` (do not copy `wifi/index.html` to the router).

## Deploy

Serve the repository root as the document root of the subdomain.
