# FTX restricted jurisdictions: where creditors cannot receive distributions

Open data on the jurisdictions whose residents currently cannot receive FTX creditor distributions, in both FTX proceedings:

- **US case** (FTX Recovery Trust, Chapter 11, claims agent Kroll): list on the FTX Support page, **43 jurisdictions as of 30 October 2026**.
- **Bahamas case** (FTX Digital Markets Ltd., joint official liquidators at PwC): list of potentially restricted foreign jurisdictions, **43 jurisdictions as of 1 December 2026**.

**Last verified:** 4 December 2026. As of that date, the two lists contain the same 43 jurisdictions.

## The list

Afghanistan, Algeria, Bangladesh, Belarus, Burundi, Cambodia, Cameroon, Central African Republic, Chad, China, Colombia, Congo (Democratic Republic of the), Congo (Republic of the), Cuba, Egypt, Equatorial Guinea, Ethiopia, Fiji, Gabon, Honduras, Iran, Iraq, Kuwait, Lebanon, Lesotho, Libya, Macau, Malawi, Maldives, Moldova, Morocco, Myanmar (Burma), Nepal, North Korea, Qatar, Russia, Saudi Arabia, Somalia, Sudan, Syria, Tunisia, Ukraine (sanctioned regions: Crimea, Donetsk, Luhansk, Zaporizhzhia and Kherson), Western Sahara.

## Recent changes

| Date | List | Change |
|---|---|---|
| 2026-12-01 | PwC (Bahamas) | Updated to 43 jurisdictions, now identical to the US list. Pakistan, Rwanda and Zimbabwe were removed, and Ukraine was narrowed from the whole country to the five sanctioned regions. The previous version had 46 entries (recorded by Reclaim Capital on 2026-11-19). |
| 2026-10-30 | FTX Support (US) | List of 43 jurisdictions not eligible for distributions. |

## Files

- `data/jurisdictions.json` — the list, metadata (sources, dates, counts) and change history.
- `data/jurisdictions.csv` — the list as CSV.

| Field | Meaning |
|---|---|
| `jurisdiction` | Name as used on the FTX Support list |
| `iso2` | ISO 3166-1 alpha-2 code (for Ukraine the entry covers only the sanctioned regions) |
| `on_ftx_us_list` | Listed by FTX Support (US case) |
| `on_pwc_bahamas_list` | Listed by PwC (Bahamas case) |
| `note` | Scope details |
| `reclaim_capital_page` | Our country page with dates and options, where one exists |

## Why these jurisdictions are restricted

FTX pays creditors through distribution service providers (BitGo, Kraken, Payoneer). When no provider can serve residents of a jurisdiction, it is listed as restricted and distributions there are deferred. Residence is determined by the documents confirmed in KYC, not by citizenship alone.

## Sources

- FTX Support, "General Information on Distribution Service Providers": https://support.ftx.com/hc/en-us/articles/33190623459092-General-Information-on-Distribution-Service-Providers
- PwC, FTX Digital Markets, "Potentially Restricted Foreign Jurisdictions": https://www.pwc.com/bs/en/services/business-restructuring-ftx-digital-markets/potentially-restricted-foreign-jurisdictions.html

## Updates

We re-check both lists regularly and record every change in the history. Found a difference? Open an issue with a link to the source.

## Disclaimer

This dataset is provided for information only. It is not legal, tax or investment advice. Your eligibility is shown in the FTX Customer Portal (US case) or the PwC claims portal (Bahamas case).

## Maintainer

Maintained by [Reclaim Capital](https://reclaim-capital.com/) (ReclaimCapital LLC, Wyoming, USA). Country-by-country pages: [FTX restricted countries](https://reclaim-capital.com/ftx-restricted-countries/).

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse it with attribution to Reclaim Capital and a link to this repository.
