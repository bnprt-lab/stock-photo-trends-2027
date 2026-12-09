# Stock Photo Trends 2026 — Holiday Demand vs Supply (CyberStock Research)

**Stock photo trends 2026 measured, not guessed: 100 Shutterstock trend terms, their library sizes, 1,060 Adobe Stock top files and a tested breakout model.** Open data, a Colab notebook and two PDFs (report + working paper) from [CyberStock Discover](https://cyberstock.lol/adobe-stock-trends?utm_source=github&utm_medium=repo&utm_campaign=research-stock-photo-trends-2026).

> **At a glance (week ending 2026-11-29):** 52 of 100 trending terms were seasonal · median library behind a trending term 3,824,801 files · median stay of a photo in Adobe Stock's top 1,000: 146 days · breakout model AUC 0.799, top-10 hit rate 26.9% vs 7.2% base rate.

[Open the notebook in Google Colab](https://colab.research.google.com/github/bnprt-lab/stock-photo-trends-2026/blob/main/stock_photo_trends_2026.ipynb) · [Report PDF](stock-photo-trends-2026-report.pdf) · [Working paper PDF](stock-photo-trends-2026-paper.pdf) · [Live weekly trends](https://cyberstock.lol/adobe-stock-trends?utm_source=github&utm_medium=repo&utm_campaign=research-stock-photo-trends-2026)

## What this repository contains

| File | What it is |
|---|---|
| `data/shutterstock_trends_2026-11-29.csv` | 100 Shutterstock trend terms: rank, volume vs usual, library size, opportunity index |
| `data/breakout_forecast_2026-11-29.csv` | CyberStock Discover breakout model output for the same week |
| `data/adobe_top1000_survival.csv` | Kaplan–Meier curve: share of Adobe Stock top-1,000 photos still ranked after t days |
| `stock_photo_trends_2026.ipynb` | Reproduces every table and chart below |
| `stock-photo-trends-2026-report.pdf` | 8-page industry report |
| `stock-photo-trends-2026-paper.pdf` | 3-page working paper (method, results, limitations, references) |

## Stock photo trends 2026: the biggest demand spikes

| Term | Volume vs usual | Files in library |
|---|---|---|
| happy thanksgiving | 35.0× | 302,455 |
| happy holidays | 23.1× | 20,421,106 |
| thanksgiving | 21.4× | 1,503,328 |
| winter background | 20.9× | 16,312,502 |
| christmas lights | 19.8× | 6,582,829 |
| turkey | 19.4× | 3,659,789 |
| nvidia | 18.7× | 16,017 |
| candy cane | 17.1× | 401,225 |
| uae national day | 16.9× | 30,754 |
| 크리스마스 | 16.0× | 20,494,694 |

## Where demand outruns supply (opportunity index)

Opportunity index = Shutterstock "volume vs usual" ÷ library size in millions (floor 50,000 files; terms under 3× excluded).

| Term | Volume vs usual | Files | Index |
|---|---|---|---|
| nvidia | 18.7× | 16,017 | **373.8** |
| uae national day | 16.9× | 30,754 | **337.2** |
| grinch | 13.1× | 5,447 | **262.0** |
| sinterklaas | 10.5× | 10,643 | **209.6** |
| jensen huang | 12.2× | 58,515 | **209.3** |
| happy new year 2027 | 12.0× | 61,566 | **195.2** |
| advent calendar | 8.7× | 42,162 | **173.4** |
| guru nanak jayanti | 7.8× | 3,116 | **155.3** |
| new year 2027 | 12.8× | 101,157 | **126.3** |
| world aids day | 9.4× | 76,083 | **123.5** |

NVIDIA, Jensen Huang and the Grinch are a brand, a person and a character: **editorial only**. Commercial opportunities: advent calendar, happy new year 2027, Sinterklaas, regional holidays.

## How long a top Adobe Stock photo stays on top

1,060 photos followed through 32 snapshots of Adobe Stock's 1,000 most popular photos (560 exits, 500 censored). Median stay: **146 days**. 96.9% are still ranked after 30 days, 93.4% after 90.

## What to do with it

1. Shoot the specific scene, not the season: "christmas backgrounds" scores 0.29, "advent calendar" 173.
2. Upload before the peak: popular files keep their place for months.
3. Filter out brands, people and characters before you plan commercial work.
4. Turn the chosen trend into a ranked keyword list with the [free microstock keyword tool](https://cyberstock.lol/free-microstock-keyword-tool?utm_source=github&utm_medium=repo&utm_campaign=research-stock-photo-trends-2026).

## Method and limitations

One week of Shutterstock demand; "volume vs usual" is Shutterstock's relative index, not an absolute count; library sizes include all media types; Adobe re-orders results between visits, so ranking snapshots are samples; no sales data. Full detail in the working paper.

## About

CyberStock Research is the data team of [CyberStock](https://cyberstock.lol/?utm_source=github&utm_medium=repo&utm_campaign=research-stock-photo-trends-2026), an AI keywording and upload tool for stock contributors. Author: Alex Bonapart, internationally published fashion photographer and CyberStock founder. Data source: CyberStock Discover (561,966 files tracked across 661 ranking lists and 5 agencies).

License: data CC BY 4.0 — cite "CyberStock Research (2026), Stock Photo Trends 2026".
