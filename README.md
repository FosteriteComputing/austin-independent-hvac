# [austin-independent-hvac]
**Live site: [fosteritecomputing.github.io/austin-independent-hvac](https://fosteritecomputing.github.io/austin-independent-hvac/)**

Search Austin-area HVAC companies and see whether each is independent, a franchise, or backed by a private equity firm, with sources.
An open, community-maintained dataset that shows who owns local service businesses, starting with HVAC companies in Austin, Texas.

Many private equity–backed companies keep the original local name after buying a shop. Customers often can't tell whether they're hiring a local owner or a national chain. This project makes ownership easy to look up, with a source for every claim.

## What this is

- A public spreadsheet of businesses, their ownership status, and the evidence behind it
- A simple search page so anyone can check a company by name
- An open project: anyone can review the data, fix mistakes, and add businesses

## What this is not

- It is not a rating or review site. We don't say whether a company is good or bad.
- It is not a claim that private equity ownership is wrong. We report who owns what and let people decide.

## Current coverage

| Trade | City | Businesses | Last updated |
|-------|------|-----------|--------------|
| HVAC  | Austin, TX | [number] | [date] |

## How we label ownership

Every business gets one of these labels:

| Label | Meaning |
|-------|---------|
| **Appears independent** | We found no evidence of a parent company or outside ownership. This is not proof. |
| **Appears owned by [parent]** | We found a source showing a parent company, with a link. |
| **Unknown** | We couldn't find enough to tell. |
| **Verified independent** | A human confirmed independence directly with the owner or through official records, and the date is recorded. |

"Appears independent" is never the same as "Verified independent."

## What we mean by "independent"

A business is independent if it is owned and managed locally and isn't controlled by a private equity firm, a publicly traded company, or a large consolidator. If local owners keep a minority stake in a company that is controlled by one of these, we don't count it as independent.


## How we verify

For each business we check:

1. **It exists.** Website, Google Maps listing, and phone number match.
2. **It is licensed.** License number confirmed through the Texas Department of Licensing and Regulation (TDLR) public search.
3. **Ownership is sourced.** Sources can include state business filings, company websites, press releases and news, and acquisition announcements from known platforms.

Early drafts of entries may be researched with the help of AI tools. Every entry is reviewed by a human before it is published, and every ownership claim needs a source link.

## Data format

The data lives in `data/businesses.csv` with these columns:

| Column | Description |
|--------|-------------|
| `name` | Business name |
| `address` | Street address |
| `phone` | Phone number |
| `website` | Website URL |
| `trade` | HVAC, plumbing, electrical, etc. |
| `license_number` | State license number |
| `ownership_status` | One of the labels above |
| `parent_company` | Parent company, if any |
| `source_links` | Links supporting the ownership status |
| `verified_by` | Who checked the entry |
| `last_verified` | Date of last check (YYYY-MM-DD) |

## How to contribute

**Fix or add an entry**
1. Open an issue or pull request.
2. Include at least one source link for any ownership claim.
3. Entries without a source will not be merged.
## Contributing

Spotted a mistake or know a company that's missing? See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report corrections and what sources we accept. The quickest way is the "Report a correction" link on any company's card on the [live site](https://fosteritecomputing.github.io/austin-independent-hvac/).
**Business owners**
If your company is listed incorrectly, open an issue or email [fosteritecomputing@gmail.com] with your license number and a link or document supporting the correction. We aim to respond within [number] days.

**Volunteers**
We're looking for people to help verify businesses in their own city or trade. See `CONTRIBUTING.md` for how to start.

## Disclaimer

Ownership changes often and isn't always public. This dataset reflects the best information we could find on the date shown for each entry. It is provided for informational purposes only and is not legal or financial advice. If you see something wrong, tell us and we'll fix it.

## License

- **Data:** [ODbL 1.0](https://opendatacommons.org/licenses/odbl/) or [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Use it freely, credit the project, and share improvements under the same terms.
- **Code:** MIT License.
## License

- Data and written content: [CC BY-SA 4.0](LICENSE)
- Website code (index.html): [MIT](LICENSE-CODE)


## Contact

[Constantine B Kutchka] · [fosteritecomputing@gmail.com] · **Live site: [fosteritecomputing.github.io/austin-independent-hvac](https://fosteritecomputing.github.io/austin-independent-hvac/)**

Search Austin-area HVAC companies and see whether each is independent, a franchise, or backed by a private equity firm, with sources.
