# Michael for Council

**Website: [michaelburnett.ca](https://michaelburnett.ca)**

The campaign website for Michael Burnett, a candidate for council in the Resort Municipality of Whistler, British Columbia, in the 2026 general local election. Advance voting was on 7 and 10 October 2026, and general voting day was Saturday, 17 October 2026.

This repository describes the project. The site itself runs on WordPress, and its content lives there.

## What the site covers

- **About Michael**: who he is and why he ran.
- **The Priorities**: a landing page for his five priorities, each with its own page:
  1. Deep Democracy
  2. Affordability, Housing & Community Services
  3. Transportation & Regional Transit
  4. Environment & Development
  5. Municipal Finance
- **Town Halls & Get Involved**: his plan for regular in-person and online town halls, and ways to get in touch.
- **In the News**: the all-candidates meetings and press coverage, with a summary of the views Michael gave at each.
- **How to Vote**: advance, general and mail-in voting dates, hours and locations. It was taken out of the navigation after the election.
- **Financial Disclosure**: the campaign accepted no donations.
- **Contact** and **Alternative Formats**.

## How it was built

- **Hosting**: WordPress on a Google Cloud Compute Engine VM, deployed from Google Cloud Marketplace, served by Apache with a Let's Encrypt certificate.
- **Theme**: Twenty Seventeen, with custom CSS and a few small additions to the theme:
  - A sitewide "voting is open" bar that appeared only during poll hours (8 a.m. to 8 p.m. Pacific) on the three voting days.
  - Browser-tab titles that carried the voting date, which switched themselves off after election day.
  - Open Graph and Twitter card tags, so shared links show a proper preview.
- **Accessibility**: body text contrast that exceeds WCAG AAA, secondary text raised to 7:1, animations that respect the "reduce motion" setting, and an Alternative Formats page.
- **Compliance**: the authorization statement required by BC's *Local Elections Campaign Financing Act* appears in the footer of every page and on the Financial Disclosure page.
- **Search**: registered with Google Search Console and Bing Webmaster Tools, with an XML sitemap.

## Status

The campaign ended with general voting day on 17 October 2026. The home page now opens with Michael's thank-you message to the community, and the rest of the site stays up as a record of what he stood for.
