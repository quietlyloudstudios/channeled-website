# Channeled: band website

One page (`index.html`) plus a `media/` folder. No build step. Hosted on Netlify from this GitHub repo: commit a change and the live site updates in about a minute.

## Updating gigs and blog posts
Both come from the band's Google Sheet, so there is no need to touch the code:
- **Tour dates** tab: one row per gig. Past dates move to "Where we've been" by themselves.
- **Blog** tab: one row per post. Set "Show on site?" to Yes to publish, No to keep it as a draft.

The sheet must stay shared as "Anyone with the link can view".

## Changing everything else
Open `index.html` and find `const CONFIG`. The bio, members, releases, press quotes, "As seen at" logos, photos and social links are all set there. New photos and logos go in `media/`.

## Forms
The contact and newsletter forms use Netlify Forms. Submissions appear under **Forms** in Netlify, and email notifications are set in Netlify's site settings.
