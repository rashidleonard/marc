# MB Card & Craft Studio

Website for MB Card & Craft Studio: engraved gifts in wood, felt and slate.

Plain HTML, CSS and JavaScript in one file. No build step.

## Run it

Open `index.html` in a browser, or use the Live Server extension in VS Code.

## Files

- `index.html`: the whole page, with its styles and script
- `img/`: logo, product photos and suncatcher motifs
- `fonts/`: fonts, served from the site itself

## Change products or prices

Products are in the list `P` near the end of `index.html`. Each entry holds the
title, price, photo and the Shopify variant IDs.

Prices and stock are fixed in this file. When something changes in Shopify,
change it here too.

## Checkout

The basket links to the Shopify cart of mb-card-craft-studio.myshopify.com and
passes the products, quantities and engraving text. Payment happens in Shopify.
If the shop address changes, update `SHOP` at the top of the script.

## Put it online

Any static host works, for example Netlify or GitHub Pages. Leave the build
command empty and publish the main folder.
