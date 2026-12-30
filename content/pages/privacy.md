---
title: Privacy
date: 2026-10-23
description: What Med Mapped collects (very little).
---
Med Mapped doesn't ask for your name or email, and you don't need an account to download anything.

The site is hosted on GitHub Pages, which keeps standard server logs (like IP addresses) for security. Links from Pinterest carry a tag in the web address so I can see which pin a visit came from; that tag doesn't identify you.

## Visit counts

I count page views so I know which guides are actually helping people. When a page loads, it sends one small note to my database (hosted by Supabase) with:

- which page you opened, like /cost-of-applying-to-med-school/
- the website that linked you here, by domain only (like pinterest.com), not the full address
- any tracking tags on the link (the utm_ ones), which is how I tell which pin you came from
- whether the screen is phone, tablet or desktop sized
- the time

That's it! No cookies, no stored IP address, no browser fingerprint, and nothing that could tell me who you are or connect one visit to another. Nobody can read the individual entries through the website; I only look at totals. Blocking JavaScript or using a content blocker stops the count entirely, and the site works exactly the same.

Like any web server, Supabase sees your IP address at the moment the note arrives. I don't store it, and it isn't part of the count.

## Other companies involved

- **GitHub Pages** hosts the site and keeps the server logs mentioned above.
- **Supabase** stores the visit counts.
- **Google Fonts** serves the typefaces. Your browser asks Google for the font files, so Google sees your IP address and browser type when a page loads. No cookies are set.

Links to Etsy, MD Atlas, Instagram and Pinterest take you to sites with their own privacy policies.

## Cookies

Med Mapped sets no cookies and stores nothing in your browser, so there is no cookie banner to click through.

## Changes and contact

If I ever add ads or an email list, this page will be updated first and will explain what's collected and how to opt out.

Questions, or want something removed? Email [mdatlas.help@gmail.com](mailto:mdatlas.help@gmail.com).

Last updated: December 30, 2026.
