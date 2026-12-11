# finance.codin.gg 📈
An open-source cryptocurrency data service, with daily-updated data in multiple formats. Accessible, developer-friendly, and Google Sheets and RSS reader-friendly.

[![GitHub Status](https://img.shields.io/github/actions/workflow/status/codin-gg/finance.codin.gg/ci.yml?style=for-the-badge&colorB=44CC11)](https://github.com/codin-gg/finance.codin.gg/actions/workflows/ci.yml) [![Dependencies](https://img.shields.io/badge/dependencies-1-blue.svg?style=for-the-badge&colorB=44CC11)](https://github.com/codin-gg/finance.codin.gg/blob/main/package.json) [![Coverage Status](https://img.shields.io/coveralls/codin-gg/finance.codin.gg.svg?style=for-the-badge)](https://coveralls.io/github/codin-gg/finance.codin.gg?branch=main) [![Linter](https://img.shields.io/badge/coding%20style-neostandard-brightgreen.svg?style=for-the-badge)](https://github.com/neostandard/neostandard)

[![node](https://img.shields.io/badge/node-22%2B-blue.svg?style=for-the-badge)](https://nodejs.org/docs) [![npm](https://img.shields.io/badge/npm-10%2B-blue.svg?style=for-the-badge)](https://docs.npmjs.com) [![license](https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge&colorB=007EC6)](https://spdx.org/licenses/MIT)

## Currently supported formats 📋
- [x] CSV
- [x] JSON
- [x] JSONL @deprecated

## Currently supported routes
- [x] `/api/{id}/{year?}/{month?}/{day?}/{interval:1d,1m,1y}.{format:json,csv} → [[{date},{open},{high},{low},{close},{volume}], ...]`
- [x] `/api/{interval:1d,1m,1y}.{format:json,csv} → [[{ticker},{date},{open},{high},{low},{close},{volume}], ...]`
- [x] `/api/{id}/{interval:1d,1m,1y}.{format:json,csv} → [[{date},{open},{high},{low},{close},{volume}], ...]`

Note: Ticker, format, and timeframe deprecations are due to [Github Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages#limits-on-use-of-github-pages) disk space limitations. For now, we'd rather focus on having a good dataset. btw `csv` is the least disk hungry google sheets compatible format 🚀

## Donations 🙏
- **BTC:** bc1qp8v7qleltzas46h3zmsw0epflmkks5v3c3f0cq <!-- codin.x -->
- **ETH:** 0x0Ce2dE22C755Ea3828f0c845769781a49557c834 <!-- codin.x -->
