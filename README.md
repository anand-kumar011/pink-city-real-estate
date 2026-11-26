# Pink City Real Estate

A property platform for Jaipur, built and run by me. Live at **[pinkcityrealestate.in](https://pinkcityrealestate.in)**.

The idea behind it is narrow and deliberate: most property portals in India fail buyers in the same two ways — listings that were sold months ago are still up, and the moment you show interest your phone number is handed to a dozen brokers. Pink City is built so neither happens.

> **Source code is private.** This is a running product with real listings, real owners and real user data, so the repository is closed. This page is a walkthrough of what was built, with screenshots.

---

![Home page](docs/01-home.png)

---

## The problem it addresses

| What goes wrong elsewhere | What Pink City does |
| --- | --- |
| Sold homes stay listed for months | Every 30 days the owner has to confirm "still available", or the home comes off |
| Photos copied from other sites | At least 3 photos must be taken at the home, through our own app |
| Fake owners and ghost brokers | Owner's phone and email verified; our team sees the ID and property paper |
| Your number gets sold to brokers | Your first message goes through our chat — no number needed, and you choose if you ever share it |
| Prices with nothing to compare against | Each home shows a price-per-sq-ft against the local range, marked fair or not |

Every check is listed in plain words on the site, with the reason it matters next to it — not buried in a trust badge.

![How we check](docs/02-checks.png)

A home only earns the **Pakka** stamp when the owner's number, real photos, papers *and* a team visit are all cleared, and the owner has confirmed availability in the last 30 days.

---

## A listing

![Listing page](docs/03-listing.png)

Each listing carries its check status openly: how many of the five checks passed, whether the price is fair for the area, who posted it, and when it was last confirmed. Alongside: EMI calculator, location map, amenities, a direct chat with the owner that keeps your number hidden, and a "report this home" path for anything wrong.

---

## Ask about this home

This is the part I care most about. Every listing has an AI that answers questions using that home's own data — price, area rates, check status, who listed it.

![Ask about this home](docs/04-ask-ai.png)

What it answers is deliberately not salesmanship. In the screenshot above it confirms the price is fair for the area, then says the rate card is built on few listings and should be treated as a guide only, then notes that although the builder's mobile is verified, **their ID papers are not yet checked** — and suggests confirming the papers before booking a visit.

An AI that points out the weakness in its own listing is more useful than one that doesn't, and it is the only kind that fits a product whose whole promise is trust.

---

## Services and free tools

![Services](docs/05-services.png)

The site runs no ads and does not sell user numbers. It earns from things people actually need at the risky moments — a properly drafted rent agreement, tenant verification, home loan offers (free to the user; the banks pay).

Free for everyone, no account needed: home value estimate, stamp duty calculator, loan eligibility, gaj/bigha converter, rent receipt generator.

---

## Built for Jaipur, in both languages

![Hindi interface](docs/06-hindi.png)

The entire interface runs in Hindi or English, and search accepts either — typed or spoken. A buyer can say "मानसरोवर में 2BHK किराए पर 15000 तक" and get results. Areas use *gaj* and *bigha* alongside square feet, because that is how property is actually discussed here.

Dark mode throughout. Installable as an app from the browser (PWA) — no Play Store needed.

---

## Where it stands

28 homes listed, 23 sold through the platform so far, across Jaipur.

That is a small number next to the national portals, and the honest reason is supply: acquiring listings is the hard part of this business, not the software. What is here is built to hold up when there are more.

---

## Author

Anand Kumar — [GitHub](https://github.com/anand-kumar011) · [LinkedIn](https://linkedin.com/in/anandk0040)
