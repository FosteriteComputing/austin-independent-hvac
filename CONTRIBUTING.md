# Contributing

Thanks for helping keep this directory accurate. Ownership of HVAC companies changes often, and corrections from people who know the local market are the most valuable thing you can send.

## The quickest way to help

1. **Report a mistake.** Use the "Report a correction" link on any company's card on the site, or [open an issue](https://github.com/FosteriteComputing/austin-independent-hvac/issues/new).
2. **Suggest a company.** Use the "Suggest a company" link on the site, or open an issue with the company name, city, and anything you know about who owns it.
3. **Always include a source link** if you can: a press release, the company's own About page, a news article, a state filing. Claims without a source can't be added.

You don't need a GitHub account to help if the project lists an email address for reports.

## What counts as a good source

| Strong | Weak (use only with a label) |
|---|---|
| Press releases from the buyer or the investment firm | Review-site or directory descriptions (Yelp, Angi, MapQuest) |
| News articles about a sale | AI-generated business profiles |
| Official filings and deal databases | Social posts with no link to a record |
| The company's own statement of ownership | "A friend who works there says…" |

A company saying it is "family owned" on its own website is **self-reported**. We record it, but label it as the company's own claim, not as verified.

## How companies are labeled

- **Says locally owned:** the company describes itself as local or family owned, and we found no sign of investor backing.
- **Investor-backed:** part of a group owned or backed by an investment firm, with a source.
- **Franchise of an investor-backed brand:** the individual location may still be run by a local franchisee.
- **Was investor-backed? / Reported, unconfirmed:** a past or unsourced claim. We keep these separate until a source confirms them.
- **Not sure yet:** no sign of investor ownership, but nothing confirming who owns it. This is not a warning about the company.

If the evidence is weak or ambiguous, the entry stays "Not sure yet" with a note. We would rather be honest about uncertainty than guess.

## Ground rules

- **Be fair.** This directory records ownership, not quality. Don't add opinions about a company's work, prices, or reviews.
- **Stick to businesses.** Don't submit personal information about individuals, such as home addresses or private contact details. Business names, business addresses, and public business phone numbers are fine.
- **Don't add claims you can't source.** An unsourced "I heard they were bought" is welcome as a suggestion in an issue, but it won't be listed as fact until it can be checked.
- **Be kind.** Disagreements about a company's ownership should stay about the evidence.

## Making changes to the data directly

If you're comfortable with GitHub, you can edit `data/businesses.csv` and open a pull request. Each row has 13 columns:

`#, Business Name, Address, Phone, Website, TDLR License #, Parent Company, PE-Backed? (verdict), PE Firm / Investor, Ownership Notes, Source Links, Last Researched, Notes / Data Gaps`

When you edit a row:

- Keep every field filled. Use "Not verified" where a value isn't known.
- Put every source link in **Source Links**, separated by ` | `.
- Update **Last Researched** to the date you checked.
- Keep the verdict wording exactly as it appears in other rows, because the website reads those phrases to pick each company's label.
- Explain your change in the pull request, and include the source.

## License

By contributing, you agree that your contributions to the data are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), the same as the rest of the directory.
