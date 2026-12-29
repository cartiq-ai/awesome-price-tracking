# Awesome Price Tracking

A curated list of open source tools, open data and research for recording, comparing and studying the prices of goods sold online.

The price shown on a product page today says little on its own. Is it a real discount or a price that went up last week so that it could come down? Is another shop cheaper once delivery is added? Did grocery prices rise faster than the official inflation figure? Answering these questions needs a record of prices over time: something that visits product pages on a schedule, reads the price, stock and seller, stores each reading with its date, and lets you compare and chart them. This list collects open source price trackers you can run yourself, trackers for specific shops and countries, page monitors that can watch prices, libraries for reading prices from text, open price datasets, and research that uses online prices to measure inflation and price behaviour.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list; see [Disclosure](#disclosure).

Automated visits to shops may be restricted by their terms of service. Check the terms of each site you track, keep request rates low and prefer official APIs where they exist.

## Contents

- [Self-hosted price trackers](#self-hosted-price-trackers)
- [Shop and country price trackers](#shop-and-country-price-trackers)
- [Page monitors](#page-monitors)
- [Libraries](#libraries)
- [Price APIs and clients](#price-apis-and-clients)
- [Open price data](#open-price-data)
- [Research](#research)
- [Related lists](#related-lists)

## Self-hosted price trackers

- [Flight Finder](https://github.com/affromero/flight-finder) - Self-hosted app that tracks flight, hotel and car rental prices, with alerts and price history.
- [Price Buddy for Home Assistant](https://github.com/jjprz/home-assistant-price-buddy) - Home Assistant integration that creates one sensor per PriceBuddy product and fires price-change events.
- [PriceBuddy](https://github.com/jez500/pricebuddy) - Self-hosted web app that checks product pages on a schedule, keeps price history across stores and sends notifications.
- [Pricecious](https://github.com/ds-sebastian/pricecious) - Self-hosted price and stock tracker that reads structured data first and falls back to browser rendering and a vision model.
- [PriceLens](https://github.com/wuliao00/PriceLens) - Local-first price comparison tool that shows cross-store price history for JD, Taobao and Pinduoduo products, with an Android app, a Windows app and a browser extension.
- [pricetrack](https://github.com/duyet/pricetrack) - Firebase web app that collects, charts and alerts on product prices from Vietnamese online shops such as Tiki and Shopee.

## Shop and country price trackers

- [GasBuddy for Home Assistant](https://github.com/firstof9/ha-gasbuddy) - Home Assistant integration that reads fuel prices for nearby stations from GasBuddy.
- [Heisse Preise](https://github.com/badlogic/heissepreise) - Daily price fetcher and search site for Austrian grocery chains, the code behind heisse-preise.io.
- [Heisse Preise (Denmark)](https://github.com/Herover/heissepreise) - Danish adaptation of Heisse Preise that also tracks changes in pack size.
- [Hot Prices AU](https://github.com/Javex/hotprices-au) - Daily price history for the two largest Australian grocery chains, based on Heisse Preise.
- [MarketplacesGoodsTracker](https://github.com/TimNekk/MarketplacesGoodsTracker) - Tracker for price and stock of products on the Ozon and Wildberries marketplaces.
- [Ozon & Wildberries Price Watch](https://github.com/mpdata-dev/ozon-wb-price-watch) - Telegram bot run on a GitHub Actions schedule that reports price drops and restocks of products on Ozon and Wildberries, using data from the MPData API (needs an API key).
- [price-tracker-bot](https://github.com/chen-tf/price-tracker-bot) - Telegram bot that sends price-drop and back-in-stock alerts for products on the Taiwanese shop momo.
- [PriceDive](https://github.com/DAILtech/PriceDive) - Python price tracker for Taobao, JD and Pinduoduo that flags prices raised before a promotion.
- [Trader Joe's price tracking](https://github.com/cmoog/traderjoes) - Daily price tracker for one Trader Joe's store, with a public site and a downloadable price history.

## Page monitors

General tools that watch web pages for changes, often used to follow prices and stock.

- [changedetection.io](https://github.com/dgtlmoon/changedetection.io) - Self-hosted website change monitor with price and restock detection and many notification channels.
- [Huginn](https://github.com/huginn/huginn) - Self-hosted system for building agents that watch websites and act on what they find, including price changes.
- [urlwatch](https://github.com/thp/urlwatch) - Command-line tool that monitors web pages, or parts of them, and reports changes by email and other channels.

## Libraries

- [price-parser](https://github.com/scrapinghub/price-parser) - Python library that extracts the amount and currency from raw price text such as "1.299,00 EUR".

## Price APIs and clients

- [cartiq](https://github.com/cartiq-ai/cartiq-sdk-python) - Python client for the CartIQ market API, with offers and dated price history per product; needs an API key (maintained by the list authors).
- [cartiq-cli](https://github.com/cartiq-ai/cartiq-cli) - Command-line client for the CartIQ market API that prints offers and price history in tables or JSON; needs an API key (maintained by the list authors).
- [CartIQ UI](https://github.com/cartiq-ai/cartiq-ui) - Reference shopping front end in Astro that shows offers and a 30-day price history per product, with a mock mode that runs without a key (maintained by the list authors).

## Open price data

- [Open Prices](https://github.com/openfoodfacts/open-prices) - Open Food Facts project and API for a crowdsourced, open database of product prices recorded from receipts and price tags.
- [Open Prices dataset](https://huggingface.co/datasets/openfoodfacts/open-prices) - Regular export of the Open Prices database on Hugging Face.
- [Open Prices web app](https://prices.openfoodfacts.org/) - Web app for adding prices from receipts and shelf labels and browsing the open price database.
- [The Billion Prices Project](https://www.thebillionpricesproject.com/) - Academic project at MIT and Harvard that collected online prices to build daily inflation indexes, with published datasets.

## Research

- [Are Online and Offline Prices Similar?](https://www.nber.org/papers/w22142) - Working paper comparing online and in-store prices of the same products at large multi-channel retailers in ten countries.
- [The Billion Prices Project: Using Online Prices for Measurement and Research](https://www.aeaweb.org/articles?id=10.1257/jep.30.2.151) - Journal of Economic Perspectives article (2016) on collecting online prices and using them for inflation measurement.

## Related lists

- [Awesome Web Scraping](https://github.com/lorien/awesome-web-scraping) - Libraries, tools and APIs for web scraping and data processing.
- [Awesome Product Data](https://github.com/cartiq-ai/awesome-product-data) - Tools, standards and data for extracting and matching product data (maintained by the list authors).

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by cartiq-ai, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
